# Landing Page – Raíz & Grano (Empresa Agroexportadora de Cacao y Café)

**Estudiante:** Jair Orlando Uribe Aveiga
**Tema asignado:** Empresa agroexportadora de cacao y café de especialidad
**Actividad:** Diseño y desarrollo de landing page profesional con HTML5, CSS externo y Bootstrap 5 (mobile first)

## Descripción del proyecto

Landing page ficticia para **Raíz & Grano**, una empresa agroexportadora dedicada a la
compra, procesamiento y exportación de cacao fino de aroma y café de especialidad.
El sitio comunica la propuesta de valor de la empresa, sus servicios (cultivos y
productores, procesos de calidad, logística y mercados internacionales), su catálogo
exportable, indicadores de trayectoria, testimonios y un formulario de contacto comercial.

La página fue desarrollada únicamente con HTML5 semántico, CSS3 externo y Bootstrap 5,
sin JavaScript personalizado, backend ni base de datos, siguiendo un enfoque **mobile first**.

## Tecnologías utilizadas

- HTML5 semántico
- CSS3 (3 archivos externos, sin estilos en línea ni `<style>`)
- Bootstrap 5.3.3 (grid, navbar, carrusel, cards, formularios, utilidades)
- Bootstrap Icons 1.11.3
- Google Fonts (Fraunces + Mulish)
- Git y GitHub / GitHub Pages para el control de versiones y publicación

> El único JavaScript presente en el proyecto es el `bootstrap.bundle.min.js` oficial
> del framework, necesario para que funcionen el menú colapsable y el carrusel.
> No se escribió ni un JavaScript personalizado.

## Estructura del proyecto

```
uribe-jair-landing/
│
├── index.html
│
├── css/
│   ├── variables.css     -> paleta de colores y tipografías (variables CSS)
│   ├── estilos.css       -> estilos generales, layout y media queries
│   └── componentes.css   -> botones, tarjetas, carrusel, formulario
│
├── img/
│   ├── logo.png
│   ├── hero.jpg
│   ├── servicio-01.jpg
│   ├── servicio-02.jpg
│   ├── servicio-03.jpg
│   ├── catalogo-01.jpg
│   ├── catalogo-02.jpg
│   └── catalogo-03.jpg
│
├── docs/
│   └── informe.pdf
│
└── README.md
```

## Cómo abrir el proyecto

1. Descomprimir la carpeta `uribe-jair-landing`.
2. Abrir el archivo `index.html` directamente con cualquier navegador (Chrome, Edge, Firefox).
3. No requiere instalación, servidor local ni conexión a base de datos.
   Sí requiere conexión a internet la primera vez, ya que Bootstrap, los íconos y las
   fuentes se cargan desde su CDN oficial.

## Publicación en GitHub Pages

1. Subir la carpeta del proyecto a un repositorio de GitHub.
2. Ir a **Settings > Pages**.
3. Seleccionar la rama `main` y la carpeta raíz `/`.
4. Guardar y esperar a que GitHub genere el enlace público.

Enlace de GitHub Pages: *(pendiente de publicar / completar una vez subido el repositorio)*

## Captura principal

La captura de la sección de inicio (hero) se encuentra dentro del informe técnico
en `docs/informe.pdf`, sección "Resultados obtenidos".

## Fuentes de imágenes e íconos

- Todas las imágenes (`logo.png`, `hero.jpg`, `servicio-01.jpg`, `servicio-02.jpg`,
  `servicio-03.jpg`, `catalogo-01.jpg`, `catalogo-02.jpg`, `catalogo-03.jpg`) son
  ilustraciones originales, elaboradas por el estudiante para este proyecto
  (generadas con Python/Pillow), por lo que no requieren atribución externa.
- Iconografía: [Bootstrap Icons](https://icons.getbootstrap.com/) (licencia MIT).
- Tipografías: [Google Fonts](https://fonts.google.com/) — Fraunces y Mulish
  (licencia Open Font License).

## Datos e información de contacto

Todos los datos de la empresa (nombre, dirección, teléfono, correo, testimonios y
cifras de trayectoria) son **ficticios** y se utilizan únicamente con fines académicos.
