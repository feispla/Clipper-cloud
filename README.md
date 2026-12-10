# VANTS Clipper Cloud

Almacenamiento oficial de los clips de **VANTS Clipper** y **VANTS PC** en Cloudflare: **https://clips.vants.cc**.

- Worker `vants-clipper-cloud` (`src/index.js`), sin `workers.dev`, solo en el dominio oficial.
- Vídeos en Cloudflare KV en trozos de 20 MB (máx. 95 MB por clip) y ficha en D1 (`integ_clips`), **el mismo almacén** que usa `int.vants.cc`: los clips aparecen en «Mis clips» de vants.cc y se pueden publicar en YouTube sin volver a subirlos.
- Identidad: el token de VANTS se valida contra `vants-integraciones` por *service binding* (ruta interna sin acceso público).
- Reproducción con `Range` (vídeo con avance/retroceso) y miniaturas JPEG/PNG/WebP.

| Método | Ruta | Uso |
| --- | --- | --- |
| `GET` | `/salud` | Estado del servicio |
| `PUT`/`POST` | `/v1/clips?titulo=…&juego=…` | Subir un clip (cuerpo = vídeo MP4/WebM/MOV/MKV). También acepta cabeceras `x-clip-titulo`, `x-clip-juego` |
| `PUT` | `/v1/clips/:id/mini` | Subir la miniatura |
| `GET` | `/v1/clips` | Tus clips |
| `DELETE` | `/v1/clips/:id` | Borrar un clip tuyo |
| `GET`/`HEAD` | `/v1/archivo/:id` | Vídeo (enlace no listado: id aleatorio de 128 bits) |
| `GET` | `/v1/mini/:id` | Miniatura |

Límite: 30 subidas al día por cuenta. Todas las rutas `/v1/clips` requieren `Authorization: Bearer <token VANTS>`.

```bash
npm test          # pruebas (node:test)
npx wrangler deploy
```

El despliegue automático (`.github/workflows/deploy.yml`) se ejecuta al cambiar `src/` en `main` y necesita los secrets `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID` en este repositorio.

<!-- ecosistema-vants:inicio -->
## Ecosistema VANTS

Estás en **`feispla/VANTScloud`** (en rojo en el diagrama). Todos los productos se llaman **VANTS** o **VANTS GAMES**.

```mermaid
flowchart LR
  jug(["Jugadores"])
  subgraph PC["En el PC o el móvil"]
    desktop["VANTS PC · Windows<br/>VANTS-desktop"]
    clipper["VANTS Clipper<br/>VANTS-Clipper"]
    mobile["VANTS Android<br/>VANTSmobile"]
  end
  subgraph NUBE["Cloudflare"]
    web["vants.cc + int.vants.cc<br/>VANTSGames-web"]
    core["ai.vants.cc · gateway<br/>vantscore"]
    bot["Bot Discord · bot.vants.cc<br/>VANTS-Bus"]
    cloud["clips.vants.cc<br/>VANTScloud"]
    faceit["Webhook FACEIT<br/>VANTS-faceit-webhook"]
    bus[("vants-bus<br/>bus de eventos")]
    d1[("D1 vants-db")]
  end
  subgraph APARTE["Proyectos aparte"]
    studio["servicios.vants.cc<br/>VANTSstudio"]
    track["VANTS Track<br/>VANTStrack"]
  end
  releases["Descargas<br/>Vants-Releases"]
  store["Microsoft Store"]
  discord["Discord"]
  fit["FACEIT"]

  jug --> desktop & web & mobile & discord
  clipper -.->|va dentro del instalador| desktop
  desktop -->|tag vX.Y.Z| releases
  clipper -->|tag clipper-vX.Y.Z| releases
  releases -->|descarga y auto-actualización| desktop
  desktop -.->|paquete MSIX| store
  desktop -->|login, Shield, perfiles| web
  desktop & clipper -->|subir clips| cloud
  cloud --> web
  mobile --> web
  web --> d1
  web -->|consola IA| core
  core <--> bus
  bot <--> bus
  bot <--> discord
  fit --> faceit --> bus
  faceit --> d1

  classDef actual fill:#dc2626,stroke:#fff,color:#fff,stroke-width:2px
  class cloud actual
```

| Repositorio | Qué es | Dónde corre | Cómo se publica |
| --- | --- | --- | --- |
| [`VANTSGAMES/VANTSGames-web`](https://github.com/VANTSGAMES/VANTSGames-web) | Web oficial y API: torneos, perfiles, clips, VANTS Control | vants.cc · int.vants.cc (Workers `vants` y `vants-integraciones`) | Push a `main` → despliega vants.cc |
| [`VANTSGAMES/VANTS-desktop`](https://github.com/VANTSGAMES/VANTS-desktop) | VANTS PC: app de escritorio para Windows (Electron), incluye VANTS Clipper y VANTS Shield | PC del jugador (`VANTS.exe`) | Tag `vX.Y.Z` → instalador en Vants-Releases · MSIX a mano en Partner Center |
| [`VANTSGAMES/VANTS-Clipper`](https://github.com/VANTSGAMES/VANTS-Clipper) | VANTS Clipper: Instant Replay F8, clips y Shorts (Python) | PC del jugador, dentro de VANTS PC | Tag `vX.Y.Z` → `clipper-vX.Y.Z` en Vants-Releases |
| [`feispla/Vants-Releases`](https://github.com/feispla/Vants-Releases) | Descargas públicas: instaladores, `latest.yml` y checksums | GitHub Releases | Lo rellenan los workflows de VANTS-desktop y VANTS-Clipper |
| [`feispla/vantscore`](https://github.com/feispla/vantscore) | VANTS AI: consola multiagente y AI Gateway | ai.vants.cc · gateway.vants.cc | Push a `main` → despliega ai.vants.cc |
| [`VANTSGAMES/VANTS-Bus`](https://github.com/VANTSGAMES/VANTS-Bus) | Bot de Discord `vantsbot` conectado al bus de eventos | bot.vants.cc | Push a `main` → Cloudflare Workers Builds |
| **[`feispla/VANTScloud`](https://github.com/feispla/VANTScloud)** | Almacén de clips de VANTS PC y Clipper | clips.vants.cc (`vants-clipper-cloud`) | Push a `main` que toque `src/` → despliega |
| [`VANTSGAMES/VANTS-faceit-webhook`](https://github.com/VANTSGAMES/VANTS-faceit-webhook) | Recibe los webhooks de FACEIT y los pasa al bus | vants.cc/api/webhooks/faceit | Push a `main` → despliega |
| [`feispla/VANTSmobile`](https://github.com/feispla/VANTSmobile) | VANTS Android nativa (Kotlin + Compose) | Móvil Android (`com.vants.app`) | CI de GitHub genera el APK |
| [`feispla/VANTSstudio`](https://github.com/feispla/VANTSstudio) | Web de servicios (creación web, soporte, asistente 24/7) | servicios.vants.cc (`vants-servicios`) | `npm run deploy` a mano |
| [`feispla/VANTStrack`](https://github.com/feispla/VANTStrack) | VANTS Track: prototipo de tracker y perfil del jugador | Local (`node server.js`) | Sin despliegue automático |

**Nombres antiguos.** GitHub redirige los nombres viejos, pero usa siempre el actual:

| Antes | Ahora |
| --- | --- |
| `VANTSGAMES/banter`, «Banter» | `VANTSGAMES/VANTS-desktop` · **VANTS PC** |
| `VANTSGAMES/VANTSbot-cf`, `VANTSGAMES/vants-bus` | `VANTSGAMES/VANTS-Bus` (Worker `vantsbot`) |
| `feispla/App-Android` | `feispla/VANTSmobile` |
| `feispla/Clipper-Releases` | `feispla/VANTScloud` (los instaladores de Clipper están en `feispla/Vants-Releases`) |
| `feispla/VANTS-servicios` | `feispla/VANTSstudio` |
| WinGet `VANTSGAMES.Banter` | WinGet `VANTSGAMES.VANTS` |
<!-- ecosistema-vants:fin -->

---

## Historial: instalador antiguo de VANTS Clipper

> Este repo se llamaba `feispla/Clipper-Releases`. El script `install.ps1` y lo que sigue se conservan para los enlaces antiguos. **Los instaladores actuales de VANTS Clipper están en [`feispla/Vants-Releases`](https://github.com/feispla/Vants-Releases)** (tags `clipper-v*`).

### VANTS Clipper — Official Windows Releases (legacy)

Official public distribution repository for **VANTS Clipper** Windows installers (`VANTS-Clipper-Setup-*.exe`), `SHA256SUMS.txt` checksums, and **Windows Package Manager (WinGet)** manifests by [VANTS GAMES](https://vants.cc).

> Source code is maintained in a private repository under the `VANTSGAMES` organization. This public repository distributes only verified compiled Windows installers and checksums.

---

### Quick Install (Windows PowerShell)

```powershell
irm https://raw.githubusercontent.com/feispla/Clipper-Releases/main/install.ps1 | iex
```

Or download **`VANTS-Clipper-Setup-*.exe`** (Inno Setup installer) directly from [Releases](https://github.com/feispla/Clipper-Releases/releases/latest).

### WinGet (Windows Package Manager)

```powershell
winget install VANTSGAMES.VANTSClipper
```

Optional dependency (FFmpeg for 9:16 vertical export, Instant Replay, and VALORANT montage editor):

```powershell
winget install Gyan.FFmpeg
```

### Key Features

- **Instant Replay (F8):** anti-cheat-safe circular video buffer for competitive gaming.
- **Medal Auto-Clipping:** local Medal API integration (`localhost:12665`).
- **VALORANT Beat-Sync Montage Editor:** automated highlight compilation and 9:16 YouTube Shorts / TikTok export.
- **SoundCloud Audio Mixing:** background track integration for montages.
- **SHA-256 Verification:** every release includes `SHA256SUMS.txt` verified automatically by `install.ps1`.

### Support, License & Privacy

- **Publisher:** VANTS GAMES ([https://vants.cc](https://vants.cc))
- **Support / Bug Reports:** [GitHub Issues](https://github.com/feispla/Clipper-Releases/issues)
- **Privacy Policy:** [https://vants.cc/privacidad](https://vants.cc/privacidad)
- **License:** MIT
