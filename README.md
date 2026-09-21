<img width="1395" height="1254" alt="free animation glitch" src="https://github.com/user-attachments/assets/1b72ac11-987d-4bde-8aef-4cbdab7ceb43" />

# Free Animation Glitch
<p align="center">
  <a href="https://freeanimationpower.org"><img src="https://img.shields.io/badge/Web_Hub-freeanimationpower.org-ffdc00?style=for-the-badge" alt="Web Hub"></a>
  <a href="https://www.youtube.com/@freeanimationpower"><img src="https://img.shields.io/badge/YouTube-@freeanimationpower-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://github.com/freeanimationpower"><img src="https://img.shields.io/badge/GitHub-freeanimationpower-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="Free Animation Glitch — 37 modos de distorsión visual en tiempo real" width="860">
</p>

## 🎬 Videos

📺 Canal oficial: [@freeanimationpower](https://www.youtube.com/@freeanimationpower)

| Vídeo | Título |
|---|---|
| <a href="https://youtu.be/6wlgws6HbXg"><img src="https://i.ytimg.com/vi/6wlgws6HbXg/hqdefault.jpg" width="240"></a> | [Guía completa de los 37 efectos: qué hace cada uno y cuándo usarlo](https://youtu.be/6wlgws6HbXg) |
| <a href="https://youtu.be/VmLVMDmjJvY"><img src="https://i.ytimg.com/vi/VmLVMDmjJvY/hqdefault.jpg" width="240"></a> | [Los 37 efectos en una pasada rápida](https://youtu.be/VmLVMDmjJvY) |

**37 modos de distorsion visual en tiempo real.** Herramienta gratuita del ecosistema [Free Animation Power](https://freeanimationpower.org).

> **Accede directamente**: [freeanimationpower.org/tools/glitch/](https://freeanimationpower.org/tools/glitch/) — Usa Free Animation Glitch sin instalar nada.

Arrastra un video o activa tu camara web y mira como los pixeles se transforman con efectos de puntillismo, glitch, datamosh, CRT, Voronoi, fisheye, heat map y mas.

---

## Como usar

1. Abre `index.html` en cualquier navegador moderno
2. Arrastra un archivo de video (.mp4, .webm, .mov) sobre el canvas
3. O activa el checkbox "Usar camara" para usar tu webcam
4. Selecciona entre **37 modos** de distorsion en el menu desplegable
5. Ajusta densidad, tamano, intensidad y velocidad con los sliders
6. Exporta frames como PNG, SVG, GIF animado o video WebM

---

## Modos de distorsion (37)

```mermaid
flowchart LR
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#ffdc00', 'primaryBorderColor': '#1a1a1a', 'primaryTextColor': '#1a1a1a', 'lineColor': '#ff4200', 'fontFamily': 'Segoe UI'}}}%%
    classDef ui fill:#ffdc00,stroke:#1a1a1a,color:#1a1a1a,stroke-width:2px;
    classDef engine fill:#ff4200,stroke:#1a1a1a,color:#ffffff,stroke-width:2px;
    classDef data fill:#1a1a1a,stroke:#ff4200,color:#ffffff,stroke-width:2px;
    classDef ext fill:#ffffff,stroke:#1a1a1a,color:#1a1a1a,stroke-width:2px,stroke-dasharray:6 3;
        SRC["🎥 Fuente<br/>video arrastrado o cámara"] --> FR["🖼️ Frame en tiempo real"]
        FR --> FX["⚡ Cadena de efectos<br/>37 modos en 7 grupos"]
        subgraph GRUPOS["Grupos de distorsión"]
            direction TB
            G1["Puntillismo · 5"]
            G2["Glitch / Digital · 8"]
            G3["Geométrico · 8"]
            G4["Procesado · 4"]
            G5["Motion / Time · 5"]
            G6["Color / Proceso · 3"]
            G7["Temporal · 2 + Orgánico · 2"]
        end
        FX --> GRUPOS --> PREV["👁️ Preview 60 fps<br/>ajustes en vivo: estilo · densidad · tamaño"]
        PREV --> OUT["💾 Exportación<br/>WebM / MP4 con el efecto aplicado"]
        class SRC,PREV ui
        class FR,FX engine
        class G1,G2,G3,G4,G5,G6,G7 data
        class OUT ext
```

### Puntillismo (5)
| Modo | Descripcion |
|------|-------------|
| **Clasico — Seurat** | Solo puntos blancos sobre fondo negro. Stipple puro. Tamano inverso al brillo |
| **Organico — Natural** | Jitter con ruido Perlin, colores desaturados, bordes suaves. Fondo crema |
| **Neon — Glow digital** | 3 capas concentricas de glow por pixel. Alta saturacion |
| **Halftone — CMYK** | 4 canales CMYB con offsets. Estilo imprenta comic |
| **Vivo — Fluido** | Particulas que respiran con drift y lerp. Sistema de particulas vivas |

### Glitch / Digital (8)
| Modo | Descripcion |
|------|-------------|
| **RGB Shift — Glitch** | Canales R y B desplazados sinusoidalmente. Aberracion cromatica |
| **Pixel Sort — Datamosh** | Cada fila ordenada por brillo. Efecto melted screen |
| **Scanlines — CRT** | Lineas horizontales + vignette radial. Estilo monitor CRT |
| **Chromatic Fringe — Edge Shift** | Aberracion cromatica solo en bordes detectados (Sobel) |
| **Pixel Stretch — Horizontal** | Pixeles brillantes se estiran horizontalmente. Los oscuros no |
| **Wave Warp — Ondulante** | Sinusoidal vertical. Como mirar a traves de agua ondulante |
| **Block Shift — Brutal** | Grid 16x9 de bloques con offset aleatorio cada 15 frames. GPU corrupta |
| **Feedback — Recursivo** | Frame anterior reinyectado rotado y escalado. Camara apuntando al monitor |

### Geometrico (8)
| Modo | Descripcion |
|------|-------------|
| **Triangulacion — Mesh** | Malla de triangulos con color promediado. Stroke visible |
| **Voronoi — Celdas** | 200 semillas con colores actualizados en tiempo real |
| **Caleidoscopio — Mirror** | 8 segmentos con folding. Pantalla completa rectangular |
| **Fisheye — Ojo de pez** | Distorsion radial. Centro normal, bordes comprimidos |
| **Swirl — Remolino** | Rotacion que aumenta con la distancia al centro |
| **Ripple — Ondas** | Ondas concentricas desde el centro. Piedra en agua |
| **Pixelate — Mosaico** | Bloques grandes. El slider de densidad ajusta el tamano del bloque |
| **Lenticular — Espejo** | Compresion horizontal sinusoidal. Espejo de feria |

### Procesado (4)
| Modo | Descripcion |
|------|-------------|
| **ASCII Art — Terminal** | Caracteres mapeados a brillo. Verde sobre negro estilo Matrix |
| **Edge Detection — Contornos** | Operador Sobel. Solo dibuja bordes detectados |
| **Emboss — Relieve** | Relieve gris. Como superficie tallada direccional |
| **Dot Matrix — Matricial** | Fondo blanco, puntos negros. Estilo impresora matricial |

### Motion / Time (5)
| Modo | Descripcion |
|------|-------------|
| **Motion Trails — Ghost** | Fade sutil entre frames. Deja estela de movimiento |
| **Motion Map — Trayectoria** | Fade ultra lento. Objetos en movimiento pintan su recorrido completo |
| **Afterimage — Fantasmas** | 4 copias fantasma con offset progresivo y opacidad decreciente |
| **Time Slit — Temporal** | Franja vertical central empujada a la derecha frame a frame |
| **Strobe Freeze — Shutter** | Ciclos de reproduccion + congelado. Camara trabada ritmica |

### Color / Proceso (3)
| Modo | Descripcion |
|------|-------------|
| **Heat Map — Termico** | Brillo → gradiente: azul frio → verde → amarillo → rojo → blanco |
| **Posterize — Pop Art** | 4 niveles de cuantizacion por canal. Estilo poster |
| **Solarize — Invertido** | Invierte pixeles brillantes (>128). Efecto fotografico clasico |

### Temporal (2)
| Modo | Descripcion |
|------|-------------|
| **Channel Delay — RGB time** | R=frame actual, G=4 frames atras, B=8 frames atras. Rastro de color |
| **Displacement — Derretir** | Cada pixel desplazado segun su propio brillo. Derretimiento direccional |

### Organico / Caotico (2)
| Modo | Descripcion |
|------|-------------|
| **Flow Field — Corrientes** | 3000 particulas navegando campo de ruido Perlin |
| **Paint Drip — Escurrimiento** | Lineas verticales que simulan pintura escurriendo. Drip de 55px |

---

## Exportacion

| Formato | Descripcion |
|---------|-------------|
| **PNG** | Frame unico en PNG |
| **SVG** | Frame unico como circulos vectoriales SVG reales |
| **GIF 3s** | Animacion GIF de ~3 segundos (~90 frames) |
| **Video 5s** | Video WebM de 5 segundos via MediaRecorder API |

---

## Stack tecnologico

- **p5.js v1.11** (CDN) — renderizado canvas y 37 efectos visuales
- **gif.js v0.2** (CDN) — exportacion de GIF animados
- **Vanilla JS** — logica de video, webcam, drag & drop, UI, exportacion
- **CSS puro** — diseno responsive 4 breakpoints
- **MediaRecorder API** — exportacion de video WebM nativa

**Cero dependencias de build. Un solo archivo HTML autocontenido.**

---

## Diseno responsive

| Viewport | Ancho | Comportamiento |
|----------|-------|---------------|
| Mobile | ≤ 480px | Nav full-width fija. Controles 1 columna. Touch targets ≥34px |
| Tablet | 481–768px | Pill flotante. Controles 2 columnas |
| Laptop | 769–1024px | Pill flotante. Controles 3 columnas |
| Desktop | 1025px+ | Pill flotante. Controles auto-fill |

---

## Documentacion Tecnica

- [Informe Tecnico Free Animation Glitch](informes_pdf/05_Free_Animation_Glitch.pdf) — Documento completo de arquitectura, 37 modos de distorsion visual, stack tecnologico y especificaciones tecnicas.

---

## Licencia

Gratuito. Parte del ecosistema [Free Animation Power](https://freeanimationpower.org).

By [Eduardo Fierro](https://github.com/freeanimationpower).
