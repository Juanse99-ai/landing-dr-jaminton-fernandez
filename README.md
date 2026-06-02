# Dr. Jaminton Fernández · Cirugía plástica y estética

Landing page del Dr. Jaminton Fernández Seoanes, cirujano plástico y estético
(Médico Universidad Libre).

**En vivo:** https://landing-jaminton-fernandez.vercel.app

## Stack

Sitio estático autocontenido: HTML + CSS + JS vanilla. Sin build.

- Diseño: cinematográfico full-bleed, paleta azul petróleo + dorado.
- Tipografías: Archivo + Libre Caslon Display (Google Fonts).
- Animación: GSAP 3.13 (core + ScrollTrigger + MorphSVGPlugin) vía CDN: parallax
  full-bleed, reveals, morph del WhatsApp, anillo del logo. Con fallback de robustez.
- Imágenes en WebP (`<picture>` + fallback JPEG).
- Hosting: Vercel (auto-deploy desde GitHub).
- Formulario de contacto: compone un mensaje de WhatsApp con los datos del paciente.

## Estructura

```
index.html              # toda la página (cinematográfica)
assets/                 # fotos (jpeg + webp) + logo
robots.txt  sitemap.xml
PRODUCT.md  DESIGN.md    # contexto de marca
```

## Configuración (`index.html`, bloque `CONFIG`)

```js
const CONFIG = {
  whatsapp: "57XXXXXXXXXX",   // pendiente: número real
  instagram: "https://www.instagram.com/drjamintonfernandez/",
  mapsUrl: "..."              // pendiente: confirmar ciudad
};
```

## Pendiente
- WhatsApp / teléfono reales, ciudad (dirección: Calle 5 #19-60, Barrio Arizona, piso 3)
  y Registro Médico → completar en `CONFIG`, la sección de contacto y el Schema.org.
- Search Console: descomentar el `<meta name="google-site-verification">`.

## Desarrollo / despliegue

```bash
python3 -m http.server 8806   # local
vercel deploy --prod          # o push a main (auto-deploy)
```
