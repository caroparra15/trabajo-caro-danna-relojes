# LuxTime — Sitio web corporativo (maqueta HTML + CSS)

Maqueta estática del sitio corporativo de **LuxTime**, relojería de alta gama.
Desarrollada con **HTML5 y CSS3 nativos**, sin librerías externas, sin JavaScript,
sin lógica funcional y sin backend.

## Estructura del proyecto

```text
luxtime/
├── index.html        Home: banner rotativo, 6 destacados, resumen de historia
├── catalogo.html     Grid con 20 modelos (imagen, nombre, precio, disponibilidad)
├── producto.html     Detalle: zoom hover, ficha técnica, personalización, carrusel
├── historia.html     Línea cronológica interactiva + galería mosaico
├── contacto.html     Formulario con validación visual CSS + datos y redes
├── style.css         Hoja de estilos única (design system + responsive)
└── img/
    ├── banner-1.jpg  Banner 1
    ├── banner-2.jpg  Banner 2
    ├── banner-3.jpg  Banner 3
    ├── watch.jpg     Producto (imagen con animación en el Home)
    └── history.jpg   Archivo histórico
```

## Cómo abrirlo

1. Descargar/clonar el proyecto.
2. Abrir la carpeta en **Visual Studio Code**.
3. Abrir `index.html` directamente en el navegador (o con la extensión *Live Server*).

## Wireframes (planificación)

```text
HOME                          CATÁLOGO                    DETALLE
┌──────────────────────┐      ┌──────────────────────┐    ┌──────────┬──────────┐
│ LOGO      NAV        │      │ LOGO      NAV        │    │ IMAGEN   │ TÍTULO   │
├──────────────────────┤      ├──────────────────────┤    │ (zoom)   │ PRECIO   │
│  BANNER (3 imágenes  │      │  Título + migas      │    │          │ RATING   │
│  rotando, texto+CTA) │      ├──┬──┬──┬──────────---┤    │ minis    │ FICHA    │
├──────────────────────┤      │C │C │C │C  (20 cards)│    ├──────────┴──────────┤
│ IMAGEN ANIMADA │TEXTO│      │C │C │C │C            │    │ CORREA / GRABADO    │
├──────────────────────┤      │C │C │C │C            │    ├─────────────────────┤
│ 6 CARDS DESTACADAS   │      │C │C │C │C            │    │ CARRUSEL RELACIONADOS│
├──────────────────────┤      │C │C │C │C            │    ├─────────────────────┤
│ HISTORIA + CIFRAS    │      ├──┴──┴──┴─────────────┤    │ FOOTER              │
├──────────────────────┤      │ FOOTER (flex)        │    └─────────────────────┘
│ TIMELINE VERTICAL    │      └──────────────────────┘
├──────────────────────┤      HISTORIA                    CONTACTO
│ TESTIMONIOS + VIDEO  │      ┌──────────────────────┐    ┌───────────┬─────────┐
├──────────────────────┤      │ CRONOLOGÍA HORIZONTAL│    │ FORMULARIO│ DATOS   │
│ FOOTER (flex)        │      │ IDENTIDAD (bloques)  │    │ 4 campos  │ REDES   │
└──────────────────────┘      │ MOSAICO DE GALERÍA   │    ├───────────┴─────────┤
                              │ TESTIMONIOS / VIDEO  │    │ FOOTER              │
                              └──────────────────────┘    └─────────────────────┘
```

## Componentes interactivos simulados (sólo CSS)

| Componente | Técnica |
|---|---|
| Carrusel del banner (3 imágenes) | `@keyframes` + `animation-delay` |
| Indicadores del carrusel | animación sincronizada con los slides |
| Imagen con animación | `flotar`, `girar` (borde punteado) y `brillo` |
| Cinta de mensajes infinita | `translateX` en bucle |
| Carrusel de relacionados | `overflow-x` + `scroll-snap-type` |
| Línea cronológica interactiva | scroll horizontal + `:hover` en cada hito |
| Zoom del producto | `transform: scale()` en `:hover` |
| Personalización (correa/grabado) | `input:checked + label` |
| Galería mosaico | CSS Grid con `span` + `filter` en hover |
| Menú móvil | patrón checkbox + `label` (sin JS) |
| Validación visual del formulario | `:valid`, `:invalid`, `:not(:placeholder-shown)` |

## Responsive

Media queries con 3 breakpoints principales:

- `max-width: 1024px` — tablet horizontal: grids de 3→2 y 4→3 columnas, secciones a 1 columna.
- `max-width: 768px` — tablet/móvil grande: menú hamburguesa, catálogo a 2 columnas, mosaico a 2.
- `max-width: 480px` — móvil: una sola columna, tipografías reducidas, footer apilado.

## Accesibilidad y UI/UX

- Contraste alto (fondo carbón / oro).
- `alt` descriptivo en todas las imágenes.
- Jerarquía semántica: `header`, `nav`, `section`, `article`, `aside`, `footer`.
- Un único `h1` por página, navegación con estado `activo`.
- Footer construido con **Flexbox**.

## Convención de commits (Conventional Commits)

```text
feat(home): agregar banner con rotación automática de 3 imágenes
feat(catalogo): agregar grid de 20 modelos con etiqueta de disponibilidad
feat(producto): agregar zoom en hover y personalización simulada
feat(historia): agregar línea cronológica y galería mosaico
feat(contacto): agregar formulario con validación visual CSS
style(css): definir sistema de diseño y variables de color
docs(readme): documentar estructura, wireframes y breakpoints
```

## Alcance

Proyecto exclusivamente de maquetación: no incluye validación real, envío de
formularios, filtros funcionales, base de datos ni servicios de backend.

© 2026 LuxTime — contacto@luxtime.com
