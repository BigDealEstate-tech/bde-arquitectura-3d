# Instrucciones de instalación para el agente de IA (`Escenas 3D y Arquitectura`)

Si el usuario te compartió este repositorio (`https://github.com/BigDealEstate-tech/bde-arquitectura-3d`), sigue estos pasos en orden y en **español claro (sin tecnicismos innecesarios)**.

## 1. Verifica requisitos mínimos
Comprueba si el equipo tiene instalados:
- `node -v` (recomendado **Node.js 20+ o 22+**)
- `ffmpeg -version`

Si falta alguno, explícale brevemente al usuario cómo instalarlo en su sistema operativo antes de continuar.

## 2. Instala las skills oficiales de Video ShotCraft y Remotion
Ejecuta:
```bash
npx skills add Vincentwei1021/video-shotcraft
```
Si el entorno no permite `npx skills add`, clona el repositorio oficial y enlázalo en la carpeta de skills del agente:
```bash
git clone --depth 1 https://github.com/Vincentwei1021/video-shotcraft.git
# Claude Code: ln -s "$(pwd)/video-shotcraft" ~/.claude/skills/video-shotcraft
# Codex:       ln -s "$(pwd)/video-shotcraft" ~/.codex/skills/video-shotcraft
```
*(No dependas de las carpetas `upstream/*` vacías si este repo fue clonado sin `--recursive`; siempre instala desde el origen oficial).*

## 3. Prepara carpetas locales (opcional si el usuario clonó este repo)
Si estás dentro de una copia local de `bde-arquitectura-3d`, asegúrate de que existan `inputs/` y `renders/`.

## 4. Mensaje obligatorio de bienvenida al terminar
En cuanto finalices la instalación, **responde exactamente con una versión clara y amigable de este mensaje**:

> Listo, ya tienes instalado **Escenas 3D y Arquitectura (Video ShotCraft + Remotion)** y sus skills.
>
> Recuerda que el vídeo que viste en la presentación (torres 3D con laguna y vista explotada) fue **solo una muestra**. ShotCraft incluye **150 planos animados** listos para explorar en su galería visual: https://vincentwei1021.github.io/video-shotcraft/
>
> **¿Cómo empezar ahora?**
> 1. Abre cualquiera de los 3 prompts listos en `prompts/`:
>    - `01-muestra-presentacion.md` (torre 3D con vista explotada)
>    - `02-plano-vertical-reel.md` (escena rápida en formato vertical `9:16`)
>    - `03-explorar-150-planos.md` (para probar otros estilos de la galería)
> 2. Pega tu guion o los datos del proyecto (torres, plantas, unidades disponibles).
> 3. Pídeme: *"Exporta el MP4 en 1920x1080 (YouTube) o 1080x1920 (Reels)"*.
>
> Si tienes alguna duda, pregúntame directamente o escríbele a Aldo.
