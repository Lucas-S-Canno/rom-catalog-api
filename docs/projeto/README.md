# ROM Catalog API — Documento do projeto

> Visão geral, arquitetura, operação e roadmap do backend do ecossistema **ROM Catalog**.
> Para o contrato completo dos endpoints veja [`../API.md`](../API.md); para o runbook de deploy,
> [`../../k8s/README.md`](../../k8s/README.md).
>
> Última revisão: 2026-10-13.

---

## 1. O que é

A **ROM Catalog API** é o coração do ecossistema ROM Catalog: um backend em **Kotlin + Ktor** que
roda no meu homelab (K3s) e guarda, cataloga e entrega as minhas ROMs autorais.

Ela é consumida por dois clientes:

| Cliente | Repositório | Papel |
|---|---|---|
| **App Android** | `rom-catalog-app` | Navegar no catálogo, favoritar, baixar a ROM no celular e abrir o emulador. |
| **Painel admin** (Angular) | `rom-catalog-admin` | Upload/edição/remoção de ROMs, gestão de usuários e dashboard de observabilidade. |

A API **não emula nada**: ela gerencia metadata, usuários, favoritos e o armazenamento/entrega dos
arquivos. Os bytes das ROMs vivem no **MinIO** e trafegam via **URLs pré-assinadas**, nunca pelo
processo da API (exceto no upload multipart, usado para arquivos pequenos).

> Uso estritamente pessoal, apenas com conteúdo autoral / de que tenho direito de uso.

### Objetivos

1. **Problema real** — jogar minhas ROMs no celular sem manter tudo baixado o tempo todo.
2. **Estudo** — Ktor como alternativa ao Spring, object storage self-hosted com presigned URLs,
   GitOps em K3s com Rancher Fleet.

---

## 2. O que faz (funcionalidades)

### 2.1 Catálogo
- `GET /roms` paginado (`page`, `size` ≤ 200) com filtro `system=GBA|NDS|3DS`.
- `GET /roms/{id}` — detalhe.
- Capas: `coverUrl` externa **ou** capa própria enviada pelo painel (`covers/{id}.jpg` no bucket),
  servida por `GET /roms/{id}/cover`.

### 2.2 Download para o app Android
- `GET /roms/{id}/download` → `{ url, expiresAt, hash, sizeBytes }`.
- A `url` é uma **presigned GET** do MinIO assinada com o host público
  (`rom-catalog-storage.lucascanno.com.br`), TTL `DOWNLOAD_URL_TTL_SECONDS` (900 s).
- O app verifica `sha256` + tamanho depois de baixar e faz retomada por `Range`.

### 2.3 Upload / ingestão (admin)
Três caminhos, todos passando pelo mesmo `IngestionService` (dedup por **sha256** → `409`):

| Caminho | Quando usar |
|---|---|
| `POST /admin/roms` **multipart** | ROMs pequenas (GBA, NDS leves). Os bytes passam pela API, que calcula hash/tamanho em streaming. |
| `POST /admin/roms/presign-upload` → `PUT` direto no MinIO → `POST /admin/roms` **JSON** | ROMs grandes (NDS/3DS). Escapa do limite de 100 MB por request da Cloudflare. |
| Task `./gradlew ingest --args="--dir ..."` | Carga em massa a partir de uma pasta local, direto no Postgres + MinIO. |

Edição (`PATCH /admin/roms/{id}`: `name`, `coverUrl`) e remoção (`DELETE /admin/roms/{id}`: objeto
no bucket + registro, favoritos em cascata).

### 2.4 Usuários e autenticação
- Login/senha (`POST /auth/login`) → **JWT HS256** (7 dias), senhas em **BCrypt**.
- Papéis `admin` e `user`; rotas `/admin/**` exigem `admin`.
- Primeiro acesso: contas criadas pelo admin nascem com `mustChangeCredentials=true` e o cliente
  força `POST /auth/change-credentials`.
- Guardas: não é possível remover o **último admin** (`LAST_ADMIN`) nem **a própria conta**
  (`CANNOT_DELETE_SELF`).
- Bootstrap do primeiro admin por env (`ADMIN_USERNAME` / `ADMIN_BOOTSTRAP_PASSWORD`).
- *Break-glass*: `./gradlew -q issueToken --args="--scope admin --ttl-days 365"`.

### 2.5 Favoritos
`GET/POST/DELETE /favorites` — idempotentes. **Atenção:** hoje os favoritos são **globais**
(a tabela não tem `user_id`; `rom_id` é `UNIQUE`). Veja o roadmap (§9).

### 2.6 Observabilidade (consumida pelo dashboard do painel)
- `GET /health` — liveness, nunca toca em dependências.
- `GET /health/ready` — checa Postgres (`SELECT 1`) e MinIO (probe do bucket) em paralelo, timeout
  ~2 s cada; `503` com detalhe por check se algo cair.
- Logs JSON (Logback) com `requestId` no MDC; header `X-Request-Id` lido/gerado e devolvido.
- Envelope de erro único: `{ "error": { "code", "message" } }`; `500` nunca vaza stacktrace.

---

## 3. Arquitetura

### 3.1 Visão do ecossistema

```mermaid
flowchart LR
    subgraph Internet
        Phone["📱 App Android<br/>(rom-catalog-app)"]
        Browser["🖥️ Navegador<br/>(painel admin)"]
    end

    subgraph CF["Cloudflare"]
        Tunnel["Cloudflare Tunnel<br/>(sem portas abertas)"]
    end

    subgraph K3s["Homelab — K3s (Rancher + Fleet)"]
        subgraph nsAdmin["ns: rom-catalog-admin"]
            Nginx["nginx<br/>SPA Angular + proxy /api"]
        end
        subgraph nsApi["ns: rom-catalog"]
            API["Ktor API<br/>:8080"]
            PG[("PostgreSQL 16<br/>metadata, usuários, favoritos")]
            MinIO[("MinIO<br/>bucket roms/")]
            CFD["cloudflared"]
        end
    end

    Phone -- "HTTPS rom-catalog-api.*" --> Tunnel
    Phone -- "HTTPS presigned GET<br/>rom-catalog-storage.*" --> Tunnel
    Browser -- "HTTPS rom-catalog-admin.*" --> Tunnel
    Tunnel --> CFD
    CFD --> API
    CFD --> MinIO
    Tunnel --> Nginx
    Nginx -- "/api/* (mesma origem)" --> API
    Browser -. "PUT presigned (ROM grande)<br/>via LAN, TLS cert-manager" .-> MinIO
    API --> PG
    API --> MinIO
```

### 3.2 Camadas internas

```mermaid
flowchart TB
    Routes["web/routes<br/>Auth · Rom · Favorite · Admin · Health"]
    Plugins["web/Plugins<br/>ContentNegotiation · CallId · StatusPages · CORS · JWT"]
    Services["service/<br/>AuthService · RomService · DownloadService<br/>IngestionService · FavoriteService · UserService · HealthService"]
    Repos["repository/ (Exposed)<br/>RomRepository · UserRepository · FavoriteRepository"]
    Storage["storage/StorageClient<br/>(MinIO SDK: presign, put, stat, remove)"]
    DB[("PostgreSQL<br/>Flyway V1..V3")]
    S3[("MinIO")]

    Plugins --> Routes --> Services
    Services --> Repos --> DB
    Services --> Storage --> S3
```

| Pacote | Responsabilidade |
|---|---|
| `config` | `AppConfig` lê env; em `APP_ENV=production` **recusa subir** com segredos de dev. |
| `auth` | `JwtService`, `PasswordHasher` (BCrypt), `CredentialRules`, `AdminBootstrap`, `TokenIssuerCli`. |
| `db` | `DatabaseFactory` (HikariCP + Flyway), tabelas Exposed, row mappers. |
| `domain` | `Rom`, `User`, `Favorite`, `GameSystem` (`GBA`, `NDS`, `3DS`), `Role`. |
| `ingest` | `Hashing` (sha256 streaming), `SystemDetector` (extensão → sistema), `IngestionScanner`, `IngestCli`. |
| `service` | Regras de negócio. |
| `storage` | Cliente MinIO; dois endpoints: interno (controle) e público (assinatura). |
| `web` | Rotas, DTOs, autenticação, tratamento de erros. |

### 3.3 Fluxos principais

**Download (app)**

```mermaid
sequenceDiagram
    participant App
    participant API
    participant PG as Postgres
    participant M as MinIO
    App->>API: GET /roms/{id}/download (Bearer JWT)
    API->>PG: busca ROM (storage_key, hash, size)
    API->>API: presign GET (host público, TTL 15 min)
    API-->>App: { url, expiresAt, hash, sizeBytes }
    App->>M: GET url (Range p/ retomar) — não passa pela API
    App->>App: confere sha256 + tamanho
```

**Upload grande (painel)**

```mermaid
sequenceDiagram
    participant P as Painel
    participant API
    participant M as MinIO
    P->>P: calcula sha256 no navegador
    P->>API: POST /admin/roms/presign-upload {system, filename}
    API-->>P: { uploadUrl, storageKey, expiresAt }
    P->>M: PUT uploadUrl (bytes crus, sem Authorization)
    P->>API: POST /admin/roms (JSON: name, system, hash, sizeBytes, storageKey)
    API->>M: lê objeto e confere hash/tamanho
    API-->>P: 201 RomDto  (409 se hash já existe, 422 se não confere)
```

### 3.4 Modelo de dados

```mermaid
erDiagram
    ROMS {
        uuid id PK
        text name
        varchar system "GBA | NDS | 3DS"
        bigint size_bytes
        text hash UK "sha256"
        text storage_key "{system}/{hash}.{ext}"
        text cover_url "nullable"
        timestamptz created_at
    }
    FAVORITES {
        uuid id PK
        uuid rom_id FK,UK
        timestamptz created_at
    }
    USERS {
        uuid id PK
        text username UK
        text password_hash "BCrypt"
        varchar role "admin | user"
        boolean must_change_credentials
        timestamptz created_at
        timestamptz updated_at
    }
    ROMS ||--o| FAVORITES : "favoritada (global)"
```

Layout do bucket `roms`: `{GBA|NDS|3DS}/{sha256}.{ext}` para as ROMs e `covers/{romId}.jpg` para capas.

### 3.5 Decisões de arquitetura relevantes

| Decisão | Motivo |
|---|---|
| Presigned URLs em vez de proxy de bytes | ROMs de 3DS passam de 1 GB; a API fica leve e o túnel da API não carrega o tráfego pesado. |
| Cloudflare Tunnel (sem portas abertas) | Exposição segura do homelab sem NAT/port-forward. |
| Endpoint público separado para o storage | A assinatura da URL inclui o host; o app precisa de um host alcançável da internet. |
| Dedup por sha256 | Idempotência da ingestão e verificação de integridade no cliente. |
| Flyway no boot + `replicas: 1` + `Recreate` | Simplicidade; para escalar, mover migrations para `initContainer`/Job. |
| `APP_ENV=production` falha rápido | Impede subir com `JWT_SECRET`/credenciais de dev. |

---

## 4. Stack

| Camada | Tecnologia |
|---|---|
| Linguagem / runtime | Kotlin, JDK 21 |
| Web | Ktor (Netty), kotlinx.serialization |
| Persistência | PostgreSQL 16, Exposed, HikariCP, Flyway |
| Storage | MinIO (S3-compatible), MinIO Java SDK |
| Auth | JWT HS256 (`ktor-server-auth-jwt`), BCrypt (`at.favre.lib:bcrypt`) |
| Testes | JUnit 5, Testcontainers (Postgres + MinIO), testes de rota com `testApplication` |
| Container | Dockerfile multi-stage, JRE 21, não-root, `readOnlyRootFilesystem` |
| Deploy | K3s + Rancher Fleet (GitOps), Cloudflare Tunnel, cert-manager (TLS do storage na LAN) |
| CI | GitHub Actions: build+test → validação de manifests → imagem + smoke → publish GHCR → atualiza tag no `k8s/` |

---

## 5. Como rodar

### 5.1 Pré-requisitos
- JDK 21
- Docker + Docker Compose
- (opcional) IntelliJ IDEA

### 5.2 Local

```bash
docker compose up -d            # Postgres :5432 e MinIO :9000 (console :9001, minioadmin/minioadmin)
./gradlew run                   # API em http://localhost:8080
curl http://localhost:8080/health
```

Sem `.env` os defaults batem com o `docker-compose.yml`. Para customizar, copie `.env.example` → `.env`.
Porta 5432 ocupada? `POSTGRES_HOST_PORT=5433 docker compose up -d` e ajuste `DB_URL`.

Para usar com o painel em dev, não precisa de CORS (o `ng serve` usa proxy). Para apontar o
`ng serve` direto pro homelab, defina `CORS_ALLOWED_ORIGINS=http://localhost:4200`.

### 5.3 Primeiro acesso local

```bash
# defina ADMIN_USERNAME / ADMIN_BOOTSTRAP_PASSWORD no .env antes do primeiro boot, ou:
./gradlew -q issueToken --args="--scope admin --ttl-days 1"
```

### 5.4 Testes

```bash
./gradlew test        # suíte completa (precisa de Docker — Testcontainers)
./gradlew testUnit    # só unitários rápidos
```

### 5.5 Popular o catálogo

```bash
./gradlew -q ingest --args="--dir /caminho/para/roms --dry-run"
./gradlew -q ingest --args="--dir /caminho/para/roms"
```

### 5.6 Container e smoke test

```bash
docker build -t rom-catalog-api:local .
bash scripts/smoke.sh rom-catalog-api:local
```

### 5.7 Produção (K3s)
Resumo — detalhes em [`k8s/README.md`](../../k8s/README.md):

1. Criar os Secrets (`rom-catalog-data-secret`, `rom-catalog-api-secret`, `ghcr-pull`) — nunca no git.
2. Rancher → Continuous Delivery → Git Repos: este repo, paths `k8s/infra` e `k8s`.
3. Push na `main` → CI publica `ghcr.io/lucas-s-canno/rom-catalog-api:<sha>` e commita a tag → Fleet aplica.
4. Rollback: `kubectl -n rom-catalog rollout undo deploy/rom-catalog-api`.

---

## 6. Configuração

| Variável | Default (dev) | Onde (prod) | Descrição |
|---|---|---|---|
| `DB_URL` / `DB_USER` / `DB_PASSWORD` | `jdbc:postgresql://localhost:5432/romcatalog` / `romcatalog` | Secret | Postgres |
| `MINIO_ENDPOINT` | `http://localhost:9000` | ConfigMap | Endpoint interno (controle) |
| `MINIO_PUBLIC_ENDPOINT` | `http://localhost:9000` | ConfigMap | Host usado para **assinar** URLs |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | `minioadmin` | Secret | Credenciais MinIO |
| `MINIO_BUCKET` / `MINIO_REGION` | `roms` / `us-east-1` | ConfigMap | |
| `DOWNLOAD_URL_TTL_SECONDS` | `900` | ConfigMap | TTL da presigned GET |
| `UPLOAD_URL_TTL_SECONDS` | `3600` | ConfigMap | TTL da presigned PUT |
| `JWT_SECRET` | inseguro | **Secret (obrigatório)** | |
| `JWT_ISSUER` / `JWT_AUDIENCE` / `JWT_REALM` / `JWT_TTL_HOURS` | `rom-catalog-api` / `rom-catalog-app` / `rom-catalog` / `168` | ConfigMap | |
| `BCRYPT_COST` | `12` | ConfigMap | Custo do BCrypt |
| `ADMIN_USERNAME` / `ADMIN_BOOTSTRAP_PASSWORD` | — | Secret | Bootstrap do primeiro admin |
| `CORS_ALLOWED_ORIGINS` | vazio (sem CORS) | ConfigMap | CSV de origens; `*` só em dev |
| `DB_CONNECTION_TIMEOUT_MS` / `STORAGE_TIMEOUT_MS` | `10000` | ConfigMap | Timeouts explícitos |
| `APP_ENV` | — | `production` na imagem | Ativa validação de segredos |

---

## 7. Estado atual

- Fase 1 (backend) **concluída**: etapas 0–9 (bootstrap, persistência, catálogo, download,
  favoritos, auth, ingestão, observabilidade, containerização, contas & login).
- Extras entregues depois: `PATCH`/`DELETE` de ROM, CORS para dev, capas próprias, upload por
  presigned PUT + TLS do storage na LAN via cert-manager (DNS-01 Cloudflare).
- Rodando em produção em `https://rom-catalog-api.lucascanno.com.br`.

---

## 8. Riscos e limitações conhecidas

| Item | Impacto | Mitigação / plano |
|---|---|---|
| Favoritos globais | Com vários usuários, um vê os favoritos do outro. | Migration adicionando `user_id` (§9). |
| Sem refresh token | App volta pro login a cada 7 dias. | Refresh token rotativo (§9). |
| Apenas GBA / NDS / 3DS | `GameSystem` + `CHECK` no banco limitam novos consoles. | Generalizar sistemas (§9). |
| Upload direto só na LAN | Fora de casa, ROM grande esbarra nos 100 MB da Cloudflare. | Acesso via VPN (Tailscale) ou multipart S3 em partes < 100 MB. |
| 1 réplica, migrations no boot | Sem HA. | Aceitável para homelab; documentado no runbook. |
| Sem backup automatizado documentado | Perda de Postgres/MinIO. | `pg_dump` + `mc mirror` agendados (CronJob) para outro disco/nuvem. |

---

## 9. Planos para o futuro

### 9.1 Curto prazo (dívida e qualidade)
- [ ] **Favoritos por usuário** — `V4__favorites_per_user.sql` (`user_id` FK, `UNIQUE (user_id, rom_id)`).
- [ ] **Refresh token** + revogação (tabela de sessões), para o app não deslogar a cada 7 dias.
- [ ] **Métricas Prometheus** (`/metrics` via Micrometer): latência por rota, downloads emitidos,
  uploads, erros por código — alimentar Grafana e enriquecer o dashboard do painel.
- [ ] **Endpoint de estatísticas** (`GET /admin/stats`) agregado no servidor, em vez de o painel
  derivar tudo de `GET /roms` paginado.
- [ ] **Auditoria**: quem baixou/subiu/removeu o quê e quando (`audit_log`).
- [ ] **Backups** de Postgres e MinIO como CronJob no cluster.

### 9.2 Mais consoles
Hoje `GameSystem` = `GBA`, `NDS`, `3DS`. Para suportar GB, GBC, NES, SNES, PS1, PS2, etc.:
- Trocar o `CHECK` por uma tabela `systems` (código, nome, extensões aceitas, emulador local
  sugerido, se é "jogável por streaming").
- `SystemDetector` dirigido pela tabela; extensões ambíguas (`.bin`, `.iso`, `.chd`) exigem `system`
  explícito no upload.
- Suporte a jogos **multi-arquivo** (PS1 `.cue` + `.bin`): normalizar para `.chd` na ingestão ou
  armazenar como pacote.

### 9.3 Sincronização de saves (pré-requisito para PKHeX e streaming)
Hoje os saves vivem só no celular (pasta do RetroArch). Para que **o mesmo jogo** possa ser jogado
localmente e por streaming — e editado por um PKHeX no servidor — a API precisa virar a fonte da
verdade dos saves:

- `GET/PUT /roms/{id}/saves` (por usuário), bytes em `saves/{userId}/{romId}/{timestamp}.sav` no
  MinIO, com **versionamento** (manter os N últimos) e `sha256` para detectar conflito.
- Política de conflito: "última escrita vence" com histórico para restaurar, ou bloqueio enquanto
  existe uma sessão de streaming ativa.

### 9.4 PKHeX no ecossistema
A ideia é editar saves de Pokémon sem depender de apps de terceiros sideloaded. O PKHeX é escrito em
**C#/.NET** (`PKHeX.Core`, licença GPLv3), então não roda nativamente no app Kotlin. Opções:

| Opção | Como | Prós | Contras |
|---|---|---|---|
| **A. Atual** | App copia o `.srm` para `/sdcard/PKHeX/` e abre o `PKHeX.Mobile` (sideload) | Já funciona (round-trip verificado no S25). | Depende de app antigo (2023, sem Play Store); UX fora do app. |
| **B. Microserviço `pkhex-service`** (recomendado) | ASP.NET minimal API usando `PKHeX.Core` como lib, rodando no K3s. Endpoints tipo `POST /saves/parse` → JSON (time, caixas, itens, treinador) e `POST /saves/apply` (edições) → save novo. O app desenha a UI em Compose. | UI nativa e integrada; reaproveita a lógica oficial de legalidade; funciona igual para saves de streaming. | Precisa da sincronização de saves (§9.3); um serviço .NET a mais; escopo de UI de edição é grande — começar pequeno (ver/editar time, caixas, itens). |
| **C. PKHeX web self-hosted** | Hospedar uma build web (Blazor WASM) de PKHeX no homelab e abrir em Custom Tab/WebView, passando o save | Pouco código no app. | Depende de projeto web de terceiros mantido; passagem de arquivo para WebView é chata. |
| **D. .NET embarcado no Android** | .NET for Android / NativeAOT gerando `.so` chamado via JNI | Offline. | Complexidade alta de build, APK grande; pouca vantagem sobre B num homelab sempre ligado. |

Plano sugerido: manter **A** como está → implementar **§9.3 (saves)** → prova de conceito de **B**
só com leitura (mostrar time/caixas no app) → edição incremental.

> Observação de licença: usar `PKHeX.Core` (GPLv3) num serviço próprio e privado não é distribuição;
> se algum dia o serviço/código for publicado, ele precisa ser GPL-compatível.

### 9.5 Cloud gaming no homelab (streaming de emulador com a GPU)
Com a placa de vídeo nova, a ideia é **rodar o emulador no homelab e transmitir o vídeo para o
celular**, enviando os comandos (touch ou controle) pela internet. Assim:

- consoles pesados (**NDS, 3DS, PS1, PS2**, e no futuro GameCube/Wii/PSP) rodam na GPU de casa;
- consoles leves (**GB, GBC, GBA**) podem ser jogados por streaming **sem baixar**, ou baixados e
  jogados offline como hoje — as duas opções convivem.

**Ferramentas candidatas**

| Ferramenta | Papel | Observações |
|---|---|---|
| **Sunshine** (host) + **Moonlight** (cliente Android) | Par mais usado: Sunshine captura a tela e codifica na GPU (NVENC/AMF/QSV); Moonlight decodifica no celular, com controles touch na tela e suporte a controle Bluetooth/USB. | Open source, latência muito baixa; protocolo GameStream. Sunshine tem lista de "apps" (comandos) que o Moonlight lista para iniciar. |
| **Apollo** (fork do Sunshine) + **Artemis** (fork do Moonlight Android) | Mesma ideia, com tela virtual por sessão que se ajusta à resolução/taxa do celular. | Bom quando não há monitor físico ligado ao host. |
| **Wolf** (projeto *Games on Whales*) | Servidor compatível com Moonlight feito para **containers**: cria um compositor virtual por sessão, headless, multiusuário. | Encaixa bem no K3s/Docker; cada emulador vira uma imagem. Mais novo, configuração mais artesanal. |
| **Selkies-GStreamer** | Streaming por **WebRTC** no navegador. | Permitiria embutir o player no app/painel; latência um pouco maior que Moonlight. |
| Parsec / Steam Remote Play | Alternativas prontas. | Proprietários; menos controle de integração. |

Emuladores no host: RetroArch (vários cores), **DuckStation** (PS1), **PCSX2** (PS2),
**melonDS** (NDS), **Azahar** (3DS), Dolphin (GC/Wii), PPSSPP (PSP). Um frontend como **ES-DE**
pode servir de menu navegável com controle.

**Rede** — ponto crítico: o Moonlight usa **UDP** (vídeo/áudio/input), e o Cloudflare Tunnel atual
só faz HTTP/TCP. Para jogar fora de casa:
- **Tailscale / Headscale (WireGuard)** — recomendado: conexão direta P2P cifrada, sem abrir portas
  (cai para relay DERP se não houver caminho direto). O celular entra na tailnet e o Moonlight
  aponta para o IP Tailscale do host.
- Alternativa: port-forward das portas do Sunshine no roteador (pior para segurança).

**Integração com a API (evolução em etapas)**

```mermaid
flowchart LR
    App["App Android"] -- "1. POST /stream/sessions {romId}" --> API
    API -- "2. comando" --> Agent["stream-agent<br/>(host com GPU)"]
    Agent -- "3. baixa ROM + save" --> MinIO[("MinIO")]
    Agent -- "4. inicia emulador<br/>com a ROM" --> Emu["Emulador<br/>(PCSX2, Azahar, RetroArch…)"]
    Emu --- Host["Sunshine / Wolf"]
    App -- "5. abre Moonlight (Intent)" --> ML["Moonlight"]
    ML <-- "6. vídeo/áudio ⇄ input (UDP via Tailscale)" --> Host
    Agent -- "7. ao encerrar: sobe save" --> MinIO
```

1. **Etapa 0 — sem código:** Sunshine + emuladores + ES-DE no host; Moonlight no celular via
   Tailscale. Escolho o jogo no menu do ES-DE. Valida latência, codec e controles.
2. **Etapa 1 — orquestrado pela API:** novo serviço `stream-agent` no host da GPU (pode ser um pod
   com GPU no K3s via NVIDIA device plugin, ou um serviço no próprio host). A API ganha
   `POST /stream/sessions` (`romId`) / `DELETE /stream/sessions/{id}` / `GET /stream/hosts`
   (disponibilidade, GPU ocupada). O agente baixa a ROM do MinIO para um cache local, restaura o save
   (§9.3), sobe o emulador certo com a ROM e, ao fim da sessão, envia o save de volta.
3. **Etapa 2 — catálogo com "modo de jogo":** cada sistema declara se é `local`, `stream` ou ambos;
   o app mostra **"Baixar e jogar"** e/ou **"Jogar no servidor"**.
4. **Etapa 3 (opcional) — player embutido:** WebRTC (Selkies) dentro do app, sem depender do
   Moonlight.

Pontos de atenção: uma GPU = provavelmente **uma sessão por vez** (fila/lock na API); BIOS de PS1/PS2
fica só no host, nunca no bucket público; perfil de bitrate para dados móveis vs. wifi.

---

## 10. Referências
- Contrato completo: [`docs/API.md`](../API.md) · Coleção Insomnia: [`docs/insomnia_rom-catalog-api.json`](../insomnia_rom-catalog-api.json)
- Runbook de deploy: [`k8s/README.md`](../../k8s/README.md)
- Projetos irmãos: `rom-catalog-app/docs/projeto/README.md`, `rom-catalog-admin/docs/projeto/README.md`
- Planejamento interno (não versionado): `.spec/`
