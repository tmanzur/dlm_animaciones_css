# Libros & Gatos — Tienda Online de Libros
Proyecto de desafío semanal: tienda online temática desarrollada con HTML5 y CSS3, aplicando Media Queries, CSS Grid y Flexbox para la construcción del layout y los componentes, de manera que sea responsivo en vista mobile, tablet y desktop.
___

## Requerimientos del desafío 🏅
1. Implementar un menú lateral que contenga enlaces a diferentes secciones de la página, utilizando Flexbox o CSS Grid para su diseño. En dispositivos pequeños el menú queda en la parte superior del sitio. El menú incluye un logo. (2 Puntos)
2. Todas las secciones de la página web se ajustan en función del tamaño de la pantalla utilizando media queries. (2 Puntos)
3. La sección principal es una galería de imágenes que utiliza transiciones y transformaciones para crear un efecto visual atractivo. (2 Puntos)
4. Footer con información de contacto y enlaces a redes sociales, usando Flexbox y media queries. (2 Puntos)
5. La página emplea CSS para crear una apariencia visual coherente, con colores y estilos ajustados al tema y la marca. (2 Puntos)
___

## Vista previa 👀
https://tmanzur.github.io/dlm_animaciones_css/

📱 Mobile (base):

![alt text](image.png)

💻 Desktop (min-width: 992px):

![alt text](image-1.png)

📲 Tablet (min-width: 768px):
![alt text](image-2.png)

___

## Tecnologías utilizadas 👩🏻‍💻

HTML5 semántico
CSS3 (Grid + Flexbox + Media Queries + Animations)
Google Fonts — Cormorant Garamond + DM Mono
Font Awesome (íconos de búsqueda, contacto y redes sociales)
___

## Estructura del layout 📏
El layout principal está construido con CSS Grid usando grid-template-areas:

📱 Mobile (base):
```
.grid-container {
    display: grid;
    grid-template-columns: 1fr;
    grid-template-rows: auto auto auto 1fr auto;
    grid-template-areas:
        "header"
        "navbar"
        "menu"
        "main"
        "footer";
}
```
```
┌─────────────────┐
│     HEADER      │
├─────────────────┤
│     NAVBAR      │
├─────────────────┤
│      MENU       │
│  (links arriba) │
├─────────────────┤
│      MAIN       │
│  (grilla 1 col) │
├─────────────────┤
│     FOOTER      │
└─────────────────┘
```

💻 Desktop (min-width: 992px):
```
.grid-container {
    grid-template-columns: auto 1fr;
    grid-template-rows: auto auto 1fr auto;
    grid-template-areas:
        "header  header"
        "navbar  navbar"
        "menu    main"
        "footer  footer";
}
```
```
┌──────────────────────────┐
│          HEADER          │
├──────────────────────────┤
│          NAVBAR          │
├──────────┬───────────────┤
│          │               │
│   MENU   │     MAIN      │
│(sidebar) │ (grilla 3col) │
├──────────┴───────────────┤
│          FOOTER          │
└──────────────────────────┘
```
___

## Efectos visuales ✨

- **Logo flotante**: animación `float` con translateY en loop sobre el logo del header
- **Íconos de oferta**: animación `flicker` con opacity y scale en la barra de descuentos
- **Links del menú**: efecto de elevación con translateY y box-shadow al hover
- **Galería de productos**: al hacer hover, las portadas pasan de saturación baja (40%) a saturación alta (130%), combinado con zoom y animación de balanceo (`rotacion`)
- **Lupa del header**: rotación 180° al hover (visible solo en mobile)
- **Botones**: cambio de color y elevación con translateY al hover

___

## Estructura de archivos 📁

```
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    └── img/
        ├── logo.png
        ├── icon.png
        ├── el_café_de_la_luna_llena.webp
        ├── el_café_de_los_gatos_mensajeros.webp
        ├── el_gato_que_amaba_los_libros.webp
        ├── el_gato_que_cuidaba_las_bibliotecas.webp
        ├── el_gato_y_la_ciudad.webp
        ├── la_biblioteca_de_los_nuevos_comienzos.webp
        ├── mis_tardes_en_el_pequeño_café_de_tokio.webp
        ├── te_receto_un_gato.webp
        ├── te_receto_otro_gato.webp
        ├── tu_gato_te_lo_está_diciendo.webp
        ├── un_buen_dia_para_estar_sola.webp
        └── un_regalo_de_la_luna_llena.webp
```
___

🎀 Autor
Tatiana Manzur M.
Desafío semanal — Bootcamp Desafío Latam
2026