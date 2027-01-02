# BibleCinemaOS Studio Pro

**Software de escritorio nativo para Windows (10/11) orientado a la producción de series y episodios de cine bíblico — del guion estructurado a la entrega en 16:9, 9:16 y DaVinci Resolve.**

- **Página oficial (ES / EN / PT):** https://srsatriano.github.io/BibleCinemaOS-Studio/
- **Descarga directa del Instalador Windows (`.exe` · v1.14.0):** https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/download/v1.14.0/BibleCinemaOS-Studio-Setup-1.14.0.exe
- **Paquete Portátil Windows (`.zip` · v1.14.0):** https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/download/v1.14.0/BibleCinemaOS-Studio-v1.14.0-Windows.zip
- **Manual Oficial Paso a Paso (PDF · Español, 22 págs.):** https://srsatriano.github.io/BibleCinemaOS-Studio/manual/Manual-Oficial-BibleCinemaOS-ES.pdf
- **Manual Oficial Passo a Passo (PDF · Português, 22 págs.):** https://srsatriano.github.io/BibleCinemaOS-Studio/manual/Manual-Oficial-BibleCinemaOS-PT.pdf
- **Notas de la versión y SHA-256:** https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/tag/v1.14.0
- **Idiomas de la interfaz:** Español de España (`es-ES`, nativo) · English (`en-US`) · Português do Brasil (`pt-BR`)

---

![Hub de herramientas — BibleCinemaOS Studio Pro 1.10](docs/assets/v110_01_tools_hub.webp)

> **Novedades v1.14.0 — Director Realista (`Still + Motion`), Linter Anti-IA (`0–100`), Economía `480p → 1080p` y 38 herramientas MCP:** nuevo módulo **Director Realista (`Still + Motion`)** integrado en Storyboard → *Dirección* y como opción en el Guionista Multi-IA, con **6 perfiles ópticos/película** (Eastmancolor 5247 Daylight/Tungsten, Kodak Double-X 5222, Kodak 500T Night, Ilford HP5 16mm y *Cine Digital 35mm Limpio*), **6 arquetipos estructurales**, **Linter Anti-IA (`0–100 · A–D`)** con auto-revisión offline, bloqueo de identidad (*Identity Lock*) con ficha de personaje, audio diegético seguro para `-14 LUFS`, Modo Puente (*Primer + Último Fotograma*), controles de economía de créditos (**Still QA** + **Draft `480p` → Final `1080p`**) y **38 herramientas MCP**.
>
> **Novedades v1.13.0 — Monid API multi-modelo, ADN Visual / Anti-Cliché, 12 Paquetes de Estilo y Demucs (MIT):** nuevo proveedor unificado **Monid API** (`seedance-2.5` por defecto, `kling-4.0`, `wan-3.0`, `minimax-h3`, `seedance-1.5-pro`; anti-SSRF, clave `MONID_API_KEY` cifrada por Windows DPAPI, tope de gasto obligatorio `US$ 0` y coste de referencia **estimado** `~US$ 0,04/s`), motor **ADN Visual JSON + Guardia Anti-Cliché** en la pestaña *Dirección* del Storyboard (separa fotograma clave de *Motion-Only* con bloqueo facial), **4 nuevos Paquetes de Estilo** (*Mapa Histórico Animado*, *Grabado Clásico y Silueta*, *Película Analógica 35mm* y *Retro 8-Bit / 16-Bit Educativo*, 12 en total en ES/EN/PT) y **aislamiento vocal opcional con Demucs (MIT)** más respaldo automático FFmpeg `afftdn` en Voice Studio.
>
> **Novedades v1.12.0 — Rediseño de escritorio en 6 pasos, Seedance API directa y backlog BC-01..BC-44:** nueva estación NLE nativa (**Inicio** + **Proyecto · Guion · Storyboard · Montaje · Producción · Entrega**), selector de episodio siempre visible, base unificada SQLite/JSON/MCP con motor único compartido, **35 herramientas MCP** y tokens con alcance/caducidad, importador **Fountain** con vista previa, **Storyboard** con aprobación en lote, **Seedance API directa** (BytePlus), **Google Flow** en `flow.google.com`, **Pollinations** corregido con logs, **Autopilot** nivel 1 vía SSE, actualizador en 1 clic y datos/claves protegidos en `%APPDATA%\BibleCinemaOS` (`asInvoker`).
>
> **Novedades v1.11.0 — Modo Simple y cine sin clave:** estudio universal con 8 mundos y Modo Simple (historia → propuesta → película, aprobando el costo una vez); sin clave de IA vía tu asistente por MCP, copiar y pegar en cualquier IA, Ollama o la clave gratis de Google; imágenes gratis (Google Flow con consentimiento o servicio sin cuenta); Flow sin `PROFILE_LOCKED`, claves cifradas por Windows, interfaz 100 % es/en/pt, Guía rápida (F1) y banda sonora compuesta en el PC.
>
> **Novedades v1.10.2 — Segunda auditoría:** la herramienta MCP de configuración pasa por la misma validación que la pantalla de Configuración (URLs solo http/https, proveedores de la lista, tope de gasto acotado, Google Flow solo en `labs.google`) y la clave de Gemini va en la cabecera `x-goog-api-key`, no en la URL.
>
> **Novedades v1.10.1 — Auditoría:** ids de proyecto y de plano validados (un proyecto importado ya no escribe ni borra fuera de `work/`), vista previa del plano cerrada a `../`, subida de medios solo imagen/vídeo/audio con `nosniff` y sandbox para HTML/SVG, arranque del backend ~4x más rápido (~13,8 s → ~3,6 s) y accesibilidad (contraste 4,5:1 y nombres accesibles en 35 campos).
>
> **Novedades v1.10.0 — Estudio completo:** las herramientas libres viven **dentro del estudio** (Krita, Pencil2D, OpenToonz, Natron, FreeMoCap y Blender se instalan, actualizan y quitan con **un clic**, desde la descarga oficial verificada por **SHA-256**; MoonRay opcional vía Docker), **10 páginas** del guion a la entrega con las nuevas **Arte 2D**, **Movimiento (MoCap)**, **VFX por nodos** y **Render 3D**, **Autopilot con IA** (Mission Control `Ctrl+Espacio`, topes de gasto US$ 5/20, aprobaciones y Parada total), **automatizaciones** (horario, nueva grabación, episodio listo), menú principal, paleta `Ctrl+K`, Configuración, Inspector `F4` y **25 herramientas MCP**.

![VFX por nodos con vista previa antes/después — BibleCinemaOS Studio Pro 1.10](docs/assets/v110_03_vfx.webp)

![Inspector Lateral Deslizante — BibleCinemaOS Studio Pro v1.2.0](docs/assets/inspector-drawer.png)

## 1. Enfoque del Estudio

BibleCinemaOS Studio Pro está diseñado para resolver los cuatro problemas habituales al producir episodios narrativos largos con herramientas de vídeo y voz:

1. **Consistencia de personajes y voces:** la *Biblia de la Serie* (`bible/series_bible.json`) fija descripciones físicas, imágenes de referencia, localizaciones, voces y bandas sonoras para todos los capítulos.
2. **Control real del gasto antes de renderizar:** antes de ejecutar un episodio, el estimador calcula duración, enrutamiento plano a plano y coste en USD; la ejecución en **dos fases** permite generar primero audio y fotogramas clave (etapa económica) y solo después activar vídeo, con tope automático `max_budget_usd` y pausa segura con caché.
3. **Tres formas de operar según el momento:**
   - **Manual:** edición inline de diálogos, prompts, cámara y subtítulos, con aprobación y regeneración individual por plano.
   - **Pipeline del sistema:** guionista Multi-IA por actos (OpenAI + auditoría histórica/teológica con Claude), mezcla a `-14 LUFS`, quemado de subtítulos `.ass` y auditoría con Whisper.
   - **Control por chat vía MCP:** servidor oficial JSON-RPC 2.0 (`STDIO` integrado en `BibleCinemaOS.exe --mcp-stdio` y `Streamable HTTP /mcp`) con **38 herramientas** y tokens Bearer con alcance (`read_only` / `production` / `admin`) para dirigir el estudio desde **Claude**, **Gemini** o **ChatGPT**.
4. **Entrega profesional:** cortes verticales `9:16` con reencuadre facial por plano, cortes `16:9` con subtítulos sin colisión y paquetes completos para **DaVinci Resolve** (`FCP7 xmeml v5`, `CMX 3600 .edl`, `.srt` y 4 pistas separadas `V1 / A1 / A2 / A3`).

---

## 2. Comparativa de Motores Soportados

| Modo / Preset | Imagen (Keyframes) | Vídeo / Animación | Voces | Coste Operativo |
|---|---|---|---|---|
| **Modo Gratuito Local** | Carpeta local / Clips propios / Pollinations | Motor Cinema 2.5D (OpenCV + paralaje) o clips nativos | Edge-TTS (`es-ES`) | **$0.00 / episodio** |
| **Nube Cinema Pro** | Higgsfield Soul (`higgsfield-ai/soul/standard`) / Google Flow | Híbrido: **Monid API** (Seedance 2.5 / Kling 4.0 / Wan 3.0 / MiniMax · `~US$ 0,04/s est.`), Seedance API directa (BytePlus), Higgsfield Speak v2 (Lipsync) + 2.5D | ElevenLabs `eleven_v3` | Por uso (con límite `max_budget_usd`) |
| **GPU Local / RunPod** | ComfyUI (`flux_keyframe.json`) | ComfyUI (`wan22_i2v.json` / `ltx25_i2v.json`) | Chatterbox Multilingual TTS | Coste fijo en RTX local o alquiler por hora |

---

## 3. Integración MCP (Claude, Gemini y ChatGPT)

Desde la pestaña **IAs y MCP** puedes vincular el estudio en 1 clic (con copia de seguridad `.bak` automática que respeta tus demás servidores MCP):

| Cliente | Transporte | Archivo / Endpoint |
|---|---|---|
| **Claude Desktop** | STDIO | `%APPDATA%\Claude\claude_desktop_config.json` |
| **Claude Code (CLI)** | STDIO | `%USERPROFILE%\.claude.json` |
| **Gemini CLI** | STDIO | `%USERPROFILE%\.gemini\settings.json` |
| **Antigravity (Gemini)** | STDIO | `%USERPROFILE%\.gemini\antigravity\mcp_config.json` |
| **ChatGPT Codex CLI** | STDIO | `%USERPROFILE%\.codex\config.toml` |
| **ChatGPT App / Web** | Streamable HTTP | `http://127.0.0.1:8765/mcp` (soporte `MCP_AUTH_TOKEN` + túnel HTTPS) |

![Central de IAs y MCP](docs/assets/mcp-hub.png)

---

## 4. Configuración Organizada (6 Sub-pestañas)

La pestaña **Configuración** organiza cada parámetro en seis apartados con explicaciones directas debajo de cada campo: *General e Idioma*, *Motores y Presupuesto*, *Higgsfield y ElevenLabs*, *GPU Local (ComfyUI)*, *Claves API (`.env`)* y *Sistema y Actualizaciones*.

![Configuración del Estudio](docs/assets/settings-es.png)

---

## 5. Instalación en Windows y Verificación SHA-256

1. Descarga directamente el instalador oficial **[`BibleCinemaOS-Studio-Setup-1.14.0.exe`](https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/download/v1.14.0/BibleCinemaOS-Studio-Setup-1.14.0.exe)** (226,7 MB).
2. *(Opcional)* Verifica el hash en PowerShell comparándolo con el archivo `SHA256SUMS.txt` de la [Release v1.14.0](https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/tag/v1.14.0):
   ```powershell
   Get-FileHash .\BibleCinemaOS-Studio-Setup-1.14.0.exe -Algorithm SHA256
   # Esperado v1.14.0:
   # d547ff9d195dd888e11be881ab4ac09d2374cf65793713fd9c8313c076ef0af3
   ```
3. Ejecuta **`BibleCinemaOS-Studio-Setup-1.14.0.exe`**, elige tu idioma (**Español**, **English** o **Português**), acepta los **Términos de Uso (EULA)** y sigue el asistente (crea accesos directos al programa y al Manual Oficial PDF en el Menú Inicio, conserva proyectos y claves en `%APPDATA%\BibleCinemaOS` y trae FFmpeg/FFprobe integrados sin requerir `winget`).

---

*Software comercial con código fuente privado. Este repositorio público aloja exclusivamente la documentación oficial, la página de presentación y los binarios compilados verificados.*
