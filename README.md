# Portafolio Ulises Enríquez

Portafolio personal estático desarrollado con HTML, Bootstrap y CSS personalizado. Presenta el perfil profesional, proyectos, habilidades y formas de contacto de Ulises Enríquez en una interfaz adaptable a distintos tamaños de pantalla.

## Objetivo del proyecto

El sitio organiza la información en estas secciones:

- Inicio y perfil.
- Proyectos de backend, cloud, bases de datos e IA aplicada.
- Habilidades y herramientas.
- Sobre mí.
- Contacto.

## Cómo ejecutar la página

No requiere instalación ni compilación para visualizarse.

1. Abre la carpeta del proyecto en VS Code o en tu explorador de archivos.
2. Abre el archivo `index.html` en el navegador.
3. También puedes usar la extensión Live Server para levantar la página en local con recarga automática.

Los estilos activos se encuentran en `assets/css/style.css`. La carpeta `assets/scss/` contiene archivos fuente vacíos; por eso, realiza los cambios de estilo directamente en el CSS hasta que se configure una fuente SCSS compilable.

## Componentes de Bootstrap utilizados

El proyecto utiliza Bootstrap 5.3.3 y Bootstrap Icons 1.13.1 mediante CDN. Entre sus componentes y utilidades están:

- `navbar` y `navbar-toggler` para la navegación superior fija.
- `collapse` para el menú desplegable en pantallas pequeñas.
- `container`, `row` y `col-*` para la estructura responsiva.
- `card`, `card-body` y `card-header` para la presentación de secciones y contenido.
- Utilidades como `d-flex`, `justify-content-center`, `align-items-center`, `text-center`, `ms-auto`, `gap-*`, `py-*`, `mb-*`, `rounded`, `bg-dark`, `text-white` e `img-fluid`.

## Elementos personalizados mediante CSS

Los estilos propios se concentran en `assets/css/style.css`. Entre los elementos personalizados destacan:

- Variables CSS con la paleta de colores y la tipografía base.
- Fondo general y comportamiento de desplazamiento suave.
- Barra de navegación con color, borde y estados hover personalizados.
- Tarjetas, botones y encabezados con bordes rectos y estilo uniforme.
- Secciones con fondo alterno y separación visual clara.
- Tipografía de títulos, subtítulos y texto secundario.
- Ajustes para imágenes de perfil y tarjetas de proyectos con `object-fit: cover`.
- Desplazamiento suave con margen para la navegación fija y soporte para `prefers-reduced-motion`.
- Pie de página en el flujo normal del documento.
- Estilo personalizado para enlaces azules y efectos hover.

## Decisiones de diseño

Durante el desarrollo se tomaron estas decisiones principales:

- Usar una interfaz limpia y de lectura rápida, con jerarquía visual clara.
- Mantener una paleta sobria basada en azules oscuros, blancos y grises para dar una apariencia profesional.
- Combinar Bootstrap con estilos propios para conservar la rapidez del framework sin perder identidad visual.
- Priorizar el diseño responsive para que el contenido se adapte bien en móvil, tableta y escritorio.
- Usar tarjetas para presentar proyectos con su problema, solución y tecnologías principales.
- Mantener la paleta azul, los bordes definidos y la identidad visual del portafolio.

## Estructura general

- `index.html`: estructura principal de la página.
- `assets/css/style.css`: estilos personalizados activos.
- `assets/scss/`: estructura fuente vacía, sin proceso de compilación configurado.
- `assets/img/`: recursos visuales del portafolio.


