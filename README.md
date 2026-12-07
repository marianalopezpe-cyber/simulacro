# RIWI HTML + CSS + Bootstrap 5 Starter Kit

Plantilla educativa y reutilizable para pruebas técnicas que permitan HTML5, CSS3 y Bootstrap 5.

## Estructura

```text
riwi-starter-kit/
├── index.html                 # Página base completa
├── css/
│   └── styles.css             # Estilos personalizados y responsive
├── componentes/
│   └── componentes.html       # Biblioteca de fragmentos Bootstrap
├── assets/
│   └── images/                # Guarda aquí tus imágenes
└── README.md
```

## Cómo usarla

1. Descarga o clona el repositorio.
2. Abre `index.html` en VS Code.
3. Lee el enunciado y decide qué secciones necesitas.
4. Cambia el título, textos, enlaces, imágenes y colores.
5. Elimina las secciones que no necesites.
6. Consulta `componentes/componentes.html` para copiar componentes adicionales.
7. Abre la página en el navegador y comprueba el diseño en móvil y escritorio.

## Tecnologías

- HTML5 semántico.
- CSS3.
- Bootstrap 5.3.3 mediante CDN.
- Bootstrap Bundle oficial para los componentes interactivos de Bootstrap (navbar, modal, accordion, etc.).

No contiene JavaScript personalizado. El archivo JavaScript CDN es el bundle oficial de Bootstrap y solo permite el funcionamiento de sus componentes interactivos.

## Personalización rápida

En `css/styles.css`, modifica las variables de `:root`:

```css
:root {
  --color-primary: #5b4bdb;
  --color-primary-dark: #4032b5;
  --color-dark: #202235;
  --color-muted: #687080;
  --color-light: #f5f6fa;
}
```

## Recordatorio de Grid Bootstrap

- `container`: ancho responsive centrado.
- `container-fluid`: ocupa todo el ancho.
- `row`: fila del sistema grid.
- `col-12`: una columna de ancho completo.
- `col-md-6`: mitad del ancho desde breakpoint md.
- `col-lg-4`: un tercio del ancho desde breakpoint lg.
- `g-3`: separación horizontal y vertical entre columnas.

## Breakpoints comunes

- `sm`: 576px.
- `md`: 768px.
- `lg`: 992px.
- `xl`: 1200px.
- `xxl`: 1400px.

## Importante para la prueba

- Confirma qué recursos están permitidos por el instructor.
- El CDN requiere conexión a internet.
- Un formulario HTML sin backend no almacena ni envía datos realmente.
- Usa `alt` descriptivos en imágenes.
- Cada `id` debe ser único en el documento.
- Verifica que los enlaces del navbar apunten a IDs existentes.
- No dependas de las imágenes de ejemplo: reemplázalas por imágenes disponibles o permitidas.
