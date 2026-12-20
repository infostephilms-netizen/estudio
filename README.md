# Estudio

Un programa para Windows donde pides tus videos de YouTube y un equipo de agentes los investiga, los revisa y los monta en Rodaje.

## Descargar

Ve a **[Releases](../../releases/latest)** y baja `Estudio-Instalador-….exe`.

Al abrirlo, Windows puede avisar porque el programa no está firmado: pulsa **Más información** y después **Ejecutar de todos modos**.

## Qué necesitas

1. **Windows 10 u 11.**
2. **Claude Code**, con tu propia cuenta de Claude (son los agentes). En PowerShell:
   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```
   Después escribe `claude` y entra con tu cuenta.
3. **Rodaje**, el programa que convierte el guion en video: [descargar](https://github.com/infostephilms-netizen/rodaje-actualizaciones/releases/latest).
4. **ffmpeg**, para cortar clips. En PowerShell:
   ```powershell
   winget install Gyan.FFmpeg
   ```

Node no hace falta: el programa trae el suyo.

## Primera vez

1. Abre el Estudio, escribe tu nombre y pulsa **Crear mi estudio**.
2. Crea tus canales en Rodaje: aparecen solos en el Estudio.
3. Enciende el canal y completa su perfil (de qué trata, para quién, qué voz).

## Tendencias

El investigador mira las últimas noticias y lo más visto del nicho de cada canal, con fuentes gratis.

## Lo que no incluye

- La voz local gratis y la generación de imágenes en tu PC: usa las voces de Rodaje.
- El «Podcast en motion».
- Las actualizaciones no llegan solas: baja el instalador nuevo. Nunca pisa lo que ya tienes.
