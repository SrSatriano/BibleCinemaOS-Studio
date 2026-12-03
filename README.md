# BibleCinemaOS Studio Pro

**Software de escritorio nativo para Windows (10/11) orientado a la producción de series y episodios de cine bíblico — del guion estructurado a la entrega en 16:9, 9:16 y DaVinci Resolve.**

- **Página oficial (ES / EN / PT):** https://srsatriano.github.io/BibleCinemaOS-Studio/
- **Descarga directa del Instalador Windows (`.exe` · v1.3.0):** https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/download/v1.3.0/BibleCinemaOS-Studio-Setup-1.3.0.exe
- **Notas de la versión y SHA-256:** https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/tag/v1.3.0
- **Idiomas de la interfaz:** Español de España (`es-ES`, nativo) · English (`en-US`) · Português do Brasil (`pt-BR`)

---

![Pantalla de Carga Cinema Instantánea — BibleCinemaOS Studio Pro v1.3.0](docs/assets/splash-v130.png)

> **Novedades v1.3.0:** Pantalla de carga nativa instantánea (`< 100 ms`, Win32 GDI a 60 fps con visor anamórfico `2.39:1` y barra dorada en vivo), aviso proactivo automático cuando hay una nueva versión disponible y autoatualización silenciosa en 1 clic con descarga en tiempo real (MB/%), validación `SHA-256` y preservación total de tus datos.

![Estudio de Producción — BibleCinemaOS Studio Pro](docs/assets/studio-es.png)

![Inspector Lateral Deslizante — BibleCinemaOS Studio Pro v1.2.0](docs/assets/inspector-drawer.png)

## 1. Enfoque del Estudio

BibleCinemaOS Studio Pro está diseñado para resolver los cuatro problemas habituales al producir episodios narrativos largos con herramientas de vídeo y voz:

1. **Consistencia de personajes y voces:** la *Biblia de la Serie* (`bible/series_bible.json`) fija descripciones físicas, imágenes de referencia, localizaciones, voces y bandas sonoras para todos los capítulos.
2. **Control real del gasto antes de renderizar:** antes de ejecutar un episodio, el estimador calcula duración, enrutamiento plano a plano y coste en USD; la ejecución en **dos fases** permite generar primero audio y fotogramas clave (etapa económica) y solo después activar vídeo, con tope automático `max_budget_usd` y pausa segura con caché.
3. **Tres formas de operar según el momento:**
   - **Manual:** edición inline de diálogos, prompts, cámara y subtítulos, con aprobación y regeneración individual por plano.
   - **Pipeline del sistema:** guionista Multi-IA por actos (OpenAI + auditoría histórica/teológica con Claude), mezcla a `-14 LUFS`, quemado de subtítulos `.ass` y auditoría con Whisper.
   - **Control por chat vía MCP:** servidor oficial JSON-RPC 2.0 (`STDIO` integrado en `BibleCinemaOS.exe --mcp-stdio` y `Streamable HTTP /mcp`) con 20 herramientas para dirigir el estudio desde **Claude**, **Gemini** o **ChatGPT**.
4. **Entrega profesional:** cortes verticales `9:16` con reencuadre facial por plano, cortes `16:9` con subtítulos sin colisión y paquetes completos para **DaVinci Resolve** (`FCP7 xmeml v5`, `CMX 3600 .edl`, `.srt` y 4 pistas separadas `V1 / A1 / A2 / A3`).

---

## 2. Comparativa de Motores Soportados

| Modo / Preset | Imagen (Keyframes) | Vídeo / Animación | Voces | Coste Operativo |
|---|---|---|---|---|
| **Modo Gratuito Local** | Carpeta local / Clips propios / Pollinations | Motor Cinema 2.5D (OpenCV + paralaje) o clips nativos | Edge-TTS (`es-ES`) | **$0.00 / episodio** |
| **Nube Cinema Pro** | Higgsfield Soul (`higgsfield-ai/soul/standard`) | Híbrido: Higgsfield Speak v2 (Lipsync) + Seedance/Kling (I2V) + 2.5D en detalles | ElevenLabs `eleven_v3` | Por uso (con límite `max_budget_usd`) |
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

1. Descarga directamente el instalador oficial **[`BibleCinemaOS-Studio-Setup-1.3.0.exe`](https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/download/v1.3.0/BibleCinemaOS-Studio-Setup-1.3.0.exe)** (137,9 MB).
2. *(Opcional)* Verifica el hash en PowerShell comparándolo con el archivo `SHA256SUMS.txt` de la [Release v1.3.0](https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/tag/v1.3.0):
   ```powershell
   Get-FileHash .\BibleCinemaOS-Studio-Setup-1.3.0.exe -Algorithm SHA256
   # Esperado v1.3.0:
   # 0cece318bd6a14af7b7ae8fb4025fefd19360b68dfe7bab6ab6e844b60e648a1
   ```
3. Ejecuta **`BibleCinemaOS-Studio-Setup-1.3.0.exe`**, elige tu idioma (**Español**, **English** o **Português**), acepta los **Términos de Uso (EULA)** y sigue el asistente (crea accesos directos, desinstalador de Windows y opción para instalar FFmpeg vía `winget` automáticamente). A partir de la v1.3.0, futuras actualizaciones se detectan y se instalan automáticamente en 1 clic desde la propia aplicación.

---

*Software comercial con código fuente privado. Este repositorio público aloja exclusivamente la documentación oficial, la página de presentación y los binarios compilados verificados.*
