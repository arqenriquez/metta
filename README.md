# mettā — Arquitectura y Construcción
### Sitio web oficial · Hermosillo, Sonora

---

## Estructura de archivos

```
metta/
├── index.html          # Página principal (single-page)
├── css/
│   └── style.css       # Todos los estilos
├── js/
│   └── main.js         # Interacciones y animaciones
├── images/             # Coloca aquí tus imágenes
│   ├── hero.jpg              ← Imagen principal del hero (recomendado: 1920×1080 o superior)
│   ├── about.jpg             ← Foto del equipo o proyecto emblemático (relación 4:5)
│   ├── service-residencial.jpg
│   ├── service-corporativo.jpg
│   ├── service-industrial.jpg
│   ├── service-interiores.jpg
│   ├── service-pm.jpg
│   ├── proj-concordia.jpg
│   ├── proj-residencia-cm.jpg
│   ├── proj-desierto.jpg
│   ├── proj-oficinas-ic.jpg
│   ├── proj-costa-del-mar.jpg
│   ├── proj-suspiros.jpg
│   ├── logo-suspiros.png     ← Logos de clientes (PNG con fondo transparente)
│   ├── logo-lasriberas.png
│   ├── logo-ventura.png
│   ├── logo-casasplatino.png
│   ├── logo-modernstay.png
│   └── logo-tec.png
└── README.md
```

---

## Imágenes

- **Hero**: Usa una imagen de alta calidad de uno de tus proyectos o una vista de Hermosillo. Mínimo 1920px de ancho.
- **About**: Foto del equipo o interior de proyecto emblemático. Proporción 4:5 (vertical).
- **Servicios**: Fotos representativas de cada servicio. Proporción 4:3.
- **Proyectos**: Renders o fotografías de proyectos. Las celdas grandes funcionan mejor con horizontales.
- **Logos clientes**: PNG con fondo transparente. El CSS los convierte automáticamente a escala de grises.

---

## Métricas (Sección 2)

Los placeholders actuales son:
- +18 años de experiencia
- +120 proyectos entregados
- 3 líneas de servicio
- 100% compromiso con el cliente

**Actualiza estos números** en `index.html` buscando la sección `<!-- MÉTRICAS -->`.

---

## Formulario de contacto

El formulario actualmente simula el envío. Para activarlo en producción:

### Opción A: Formspree (recomendado, gratis)
1. Crea cuenta en [formspree.io](https://formspree.io)
2. Crea un nuevo formulario y copia tu endpoint
3. En `index.html`, cambia `<form class="contact-form" id="contactForm">` por:
   ```html
   <form class="contact-form" id="contactForm" action="https://formspree.io/f/TU_ID" method="POST">
   ```
4. En `js/main.js`, en la sección de "CONTACT FORM", comenta el `setTimeout` de simulación y descomenta el submit nativo.

### Opción B: EmailJS (sin backend)
Consulta [emailjs.com](https://www.emailjs.com) para configuración.

---

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (ej: `metta-web`)
2. Sube todos los archivos:
   ```bash
   git init
   git add .
   git commit -m "Initial commit — mettā website"
   git remote add origin https://github.com/TU_USUARIO/metta-web.git
   git push -u origin main
   ```
3. Ve a **Settings → Pages → Source: Deploy from branch → main → / (root)**
4. Tu sitio estará en: `https://TU_USUARIO.github.io/metta-web`

Para un dominio personalizado (mettastudio.mx), agrega un archivo `CNAME` con tu dominio y configura los DNS en tu proveedor.

---

## Personalización rápida

### Colores (en `css/style.css`, líneas 12–21)
```css
--gold:  #C9A96E;   /* Color acento principal — cámbialo si quieres otro tono */
--cream: #F5F3EE;   /* Fondo de secciones alternas */
```

### Tipografía
El sitio usa **Cormorant Garamond** (títulos serif) + **Outfit** (sans). Cargadas desde Google Fonts, sin instalación adicional.

---

© mettā Group 2025
