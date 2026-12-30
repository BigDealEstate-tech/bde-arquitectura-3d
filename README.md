# Escenas 3D y Arquitectura — Torres, Planos y Disponibilidad

**Herramienta interna de BigDeal Estate** *(basada en [Video ShotCraft](https://github.com/Vincentwei1021/video-shotcraft) y [Remotion](https://www.remotion.dev/) · licencia Apache 2.0)*

---

## ¿Qué es y para qué sirve?

**Escenas 3D y Arquitectura** te permite crear **maquetas animadas de edificios en 3D**, recorridos de cámara, vistas explotadas planta por planta, iluminación selectiva de unidades y contadores animados con precisión de agencia.

Es ideal para explicar en segundos proyectos inmobiliarios complejos cuando el espectador necesita **ver** lo que está escuchando: dónde está la laguna, qué torres ya están construidas, qué porcentaje está vendido y exactamente qué pisos siguen disponibles.

---

## Ejemplos de uso en BigDeal Estate

- **Disponibilidad en preventa:** elevar las torres del complejo en 3D, escanear el edificio hasta `100 % VENDIDO` y dejar iluminados en dorado únicamente los pisos disponibles (por ejemplo, el ático y una unidad de 3 dormitorios).
- **Vista explotada de una torre:** separar las plantas verticalmente con líneas guía para señalar tipologías, orientación o terraza con claridad total.
- **Amenidades y entorno:** presentar lagunas, zonas comunes o fases ya construidas antes de pasar al metraje real del proyecto.

---

## Cómo usarlo en 3 pasos

1. **Abre tu asistente de IA** (Antigravity, Codex o Claude Code) con esta carpeta conectada.
   *(Solo necesitas tener instalado **Node.js 22+** y **FFmpeg** en tu ordenador).*
2. **Copia el prompt de abajo**, indica cuántas torres/plantas tiene el proyecto y qué unidades quieres resaltar.
3. **Recibe el vídeo MP4** en `1920×1080` (o pide `1080×1920` si es para Reels/Shorts) listo para Premiere o CapCut.

---

## Prompt listo para copiar y pegar

```text
Crea un vídeo de motion graphics arquitectónico en 3D (1920x1080, 30 fps)
usando Remotion y el lenguaje de cámara de Video ShotCraft (recorrido aéreo +
vista explotada + contador numérico animado).

Objetivo:
- Representa el complejo residencial en 3D sobre un fondo azul noche (#0B1A30)
  con cuadrícula arquitectónica sutil y las amenidades principales (laguna,
  piscina o parque).
- Usa gráficos vectoriales nítidos con iluminación limpia y orden de profundidad
  correcto (torres lejanas detrás, plantas ordenadas de abajo hacia arriba).

Secuencia sugerida:
1. Apertura orbital mostrando la amenidad y las torres elevándose suavemente.
2. Barrido de luz diagonal ("proyecto en marcha").
3. Escaneo horizontal iluminado subiendo por los edificios + contador animado
   de 0 % a 100 % vendido.
4. Acercamiento a la torre protagonista y vista explotada (separando las plantas)
   iluminando en dorado (#D4AF5A) solo las unidades disponibles con etiquetas claras.
5. Cierre suave dejando brillar las unidades disponibles junto al logo de BigDeal Estate.

Guion o datos del proyecto:
[PEGA AQUÍ EL FRAGMENTO DEL VÍDEO O LOS DATOS: TORRES, PLANTAS, UNIDADES DISPONIBLES]

Audio:
- [Opcional] Genera voz en castellano de España o déjalo sin voz para montarlo
  encima de la grabación original.

Entrega:
- Verifica que no haya errores, exporta el MP4 a 1080p 30 fps y revisa los
  fotogramas clave de cada etapa.
```

---

## Referencia y galería visual

- Catálogo oficial con **150 planos animados de ejemplo**: [vincentwei1021.github.io/video-shotcraft](https://vincentwei1021.github.io/video-shotcraft/)
- Librerías incluidas en este repositorio: [`upstream/video-shotcraft`](upstream/video-shotcraft) y [`upstream/remotion-skills`](upstream/remotion-skills).
