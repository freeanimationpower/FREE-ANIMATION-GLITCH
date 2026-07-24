# Free Animation Glitch

**16 modos de distorsion visual en tiempo real.** Herramienta gratuita del ecosistema Free Animation Power.

Arrastra un video o activa tu camara web y mira como los pixeles se transforman en tiempo real con efectos de puntillismo, glitch, datamosh, CRT, Voronoi, triangulacion y mas.

---

## Como usar

1. Abre `index.html` en cualquier navegador moderno
2. Arrastra un archivo de video (.mp4, .webm, .mov) sobre el canvas
3. O activa el checkbox "Usar camara" para usar tu webcam
4. Selecciona entre 16 modos de distorsion en el menu desplegable
5. Ajusta densidad, tamano, intensidad y velocidad con los sliders
6. Exporta frames como PNG, SVG, GIF animado o video WebM

---

## Modos de distorsion

### Puntillismo
| Modo | Descripcion |
|------|-------------|
| **Clasico — Seurat** | Circulos con color exacto del pixel, tamano inverso al brillo. Fondo negro |
| **Organico — Natural** | Jitter con ruido Perlin, colores desaturados, bordes suaves. Fondo crema |
| **Neon — Glow digital** | 3 capas concentricas de glow por pixel. Alta saturacion |
| **Halftone — CMYK** | 4 canales CMYB con offsets. Estilo imprenta comic |
| **Vivo — Fluido** | Particulas que respiran con drift y lerp. Sistema de particulas vivas |

### Glitch / Digital
| Modo | Descripcion |
|------|-------------|
| **RGB Shift — Glitch** | Canales R y B desplazados sinusoidalmente. Aberracion cromatica |
| **Pixel Sort — Datamosh** | Cada fila ordenada por brillo. Efecto melted screen |
| **Scanlines — CRT** | Lineas horizontales + vignette radial. Estilo monitor CRT |

### Geometrico
| Modo | Descripcion |
|------|-------------|
| **Triangulacion — Mesh** | Malla de triangulos con color promediado. Stroke visible |
| **Voronoi — Celdas** | 200 semillas, celdas planas con color del seed mas cercano |
| **Caleidoscopio — Mirror** | 8 segmentos radiales con folding. Cubre toda la pantalla |

### Procesado
| Modo | Descripcion |
|------|-------------|
| **ASCII Art — Terminal** | Caracteres mapeados a brillo. Verde sobre negro estilo Matrix |
| **Edge Detection — Contornos** | Operador Sobel. Solo dibuja bordes detectados |
| **Motion Trails — Ghost** | Fade parcial entre frames. Deja estela de movimiento |

### Organico / Caotico
| Modo | Descripcion |
|------|-------------|
| **Flow Field — Corrientes** | 3000 particulas navegando campo de ruido Perlin |
| **Paint Drip — Escurrimiento** | Lineas verticales que simulan pintura escurriendo |

---

## Exportacion

| Formato | Descripcion |
|---------|-------------|
| **PNG** | Frame unico en PNG |
| **SVG** | Frame unico como circulos vectoriales SVG reales |
| **GIF 3s** | Animacion GIF de ~3 segundos |
| **Video 5s** | Video WebM de 5 segundos via MediaRecorder |

---

## Stack tecnologico

- **p5.js** (CDN) — renderizado canvas y efectos visuales
- **gif.js** (CDN) — exportacion de GIF animados
- **Vanilla JS** — logica de video, webcam, drag & drop, UI
- **CSS puro** — diseno responsive (mobile, tablet, laptop, desktop)
- **MediaRecorder API** — exportacion de video WebM

**Cero dependencias de build. Un solo archivo HTML.**

---

## Diseno responsive

| Viewport | Ancho | Comportamiento |
|----------|-------|---------------|
| Mobile | ≤ 480px | Nav full-width fija. Controles 1 columna |
| Tablet | 481–768px | Pill flotante. Controles 2 columnas |
| Laptop | 769–1024px | Pill flotante. Controles 3 columnas |
| Desktop | 1025px+ | Pill flotante. Controles auto-fill |

---

## Licencia

Gratuito. Parte del ecosistema [Free Animation Power](https://freeanimationpower.org).

By [Eduardo Fierro](https://github.com/freeanimationpower).
