# BibleCinemaOS Studio Pro

<p align="center">
  <img src="docs/assets/logo.svg" alt="BibleCinemaOS Studio Pro" width="110" />
</p>

<h3 align="center">Estudio Autónomo de Cine Bíblico para Windows · 16:9 y 9:16 · Manual, Automático o Dirigido por IA (MCP)</h3>

<p align="center">
  <a href="https://srsatriano.github.io/BibleCinemaOS-Studio/"><strong>Ver Página Oficial (ES / EN / PT)</strong></a> ·
  <a href="https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/latest"><strong>Descargar para Windows (.exe)</strong></a>
</p>

---

![BibleCinemaOS Studio Pro — Estudio de Producción](docs/assets/studio-es.png)

## ¿Qué es BibleCinemaOS Studio Pro?

**BibleCinemaOS Studio Pro** es una aplicación de escritorio nativa para Windows diseñada para producir episodios y series cinematográficas bíblicas (en formato **16:9 1080p** para YouTube/TV y **9:16 Vertical** para Shorts/Reels/TikTok), combinando rigor narrativo, consistencia de personajes y control financiero total.

Funciona como un **Estudio 3 en 1**:
1. **Modo Manual:** edita planos, diálogos, cámara, fotogramas clave y subtítulos desde una interfaz visual premium.
2. **Modo Automático Interno:** genera escaletas por Actos con **OpenAI**, audita el rigor bíblico y arqueológico con **Claude**, renderiza en 2 fases (primero Audio + Keyframes económicos, luego Vídeo + MP4) y verifica las voces con **Whisper**.
3. **Dirigido por IA vía MCP:** vincula **Claude Desktop / Code**, **Gemini CLI / Antigravity** o **ChatGPT** con 1 clic para que tu asistente de IA controle las **20 herramientas del estudio** directamente por chat.

---

## Características Principales

| Área | Capacidades incluidas |
|---|---|
| **Idiomas Nativos** | **Español de España (`es-ES`)** nativo + cambio instantáneo a **English (`en-US`)** y **Português do Brasil (`pt-BR`)** |
| **Motores Flexibles** | **Modo Gratuito Local ($0):** Edge-TTS + Motor 2.5D OpenCV · **Nube Pro:** Higgsfield (Soul, Seedance/Kling I2V, Speak v2 Lipsync) + ElevenLabs v3 · **GPU Local / RunPod:** ComfyUI (Flux, Wan 2.2, LTX-2.5) + Chatterbox |
| **Central MCP & IAs** | Servidor MCP STDIO integrado en `BibleCinemaOS.exe --mcp-stdio` + Endpoint Streamable HTTP (`/mcp`) con autenticación Bearer Token opcional + Instalador 1 clic |
| **Control Financiero** | Estimación previa en USD por fase (`dry-run`), límite máximo `max_budget_usd` y botón de cancelación segura preservando caché |
| **QA Automático** | Análisis técnico `ffprobe`, sonoridad (`-14 LUFS`), Hoja de Contacto 3×3 y auditoría de diálogos con **Whisper** |
| **Exportación Pro** | Cortes **9:16** con reencuadre facial inteligente por plano, cortes **16:9** con subtítulos `.ass` sin colisiones y exportación completa para **DaVinci Resolve** (`XML` FCP7, `EDL`, `SRT` y 4 pistas separadas V1/A1/A2/A3) |

---

## Capturas de la Interfaz

### Central de IAs y MCP (Claude, Gemini, ChatGPT y Presets Higgsfield / GPU Local)
![Central de IAs y MCP](docs/assets/mcp-hub.png)

### Configuración Organizada en 6 Sub-pestañas con Explicaciones (ES / EN / PT)
![Configuración del Estudio](docs/assets/settings-es.png)

---

## Instalación Rápida en Windows

1. Descarga **`BibleCinemaOS-Studio-v1.0.0-Windows.zip`** en la sección [Releases](https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/latest).
2. Descomprime la carpeta en tu PC (por ejemplo, `C:\BibleCinemaOS-Studio\`).
3. Haz doble clic en **`BibleCinemaOS.exe`** (ventana nativa sin consola negra).
4. *(Opcional)* Para exportar vídeos MP4 asegúrate de tener `FFmpeg` en tu PC (si usas `winget install Gyan.FFmpeg` o colocas `ffmpeg.exe` dentro de la carpeta `bin/` junto al ejecutable, se detecta automáticamente).
5. Ve a **IAs y MCP** para vincular Claude, Gemini o ChatGPT con 1 clic, o a **Configuración → Claves API (.env)** para activar Higgsfield / ElevenLabs / OpenAI / Claude.

---

## English & Português (Resumo)

- **English:** BibleCinemaOS Studio Pro is a native Windows desktop studio for biblical cinema production (`16:9` & `9:16`), featuring Castilian Spanish (`es-ES`), English (`en-US`), and Brazilian Portuguese (`pt-BR`) UI, 2-stage cost-controlled rendering, Whisper QA, DaVinci Resolve export, Higgsfield/ElevenLabs/ComfyUI support, and a built-in 20-tool MCP server for Claude, Gemini, and ChatGPT. Visit the [Official Showcase Page](https://srsatriano.github.io/BibleCinemaOS-Studio/) or download the [Latest Windows Release](https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/latest).
- **Português (BR):** O BibleCinemaOS Studio Pro é um estúdio desktop nativo para Windows focado em produção de cinema bíblico (`16:9` e `9:16`), com interface em Espanhol (`es-ES`), Inglês (`en-US`) e Português (`pt-BR`), presets 1-clique (Gratuito Local, Higgsfield + ElevenLabs e GPU Local ComfyUI + Chatterbox), servidor MCP integrado para Claude/Gemini/ChatGPT, QA Whisper e exportação DaVinci Resolve. Acesse a [Página Oficial](https://srsatriano.github.io/BibleCinemaOS-Studio/) ou baixe o executável em [Releases](https://github.com/SrSatriano/BibleCinemaOS-Studio/releases/latest).

---

*© 2026 BibleCinemaOS Studio Pro · Software comercial con código fuente privado. Este repositorio público aloja la documentación oficial, la página de presentación y los binarios compilados.*
