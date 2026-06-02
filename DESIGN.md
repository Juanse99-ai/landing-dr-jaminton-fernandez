# DESIGN.md — Dr. Jaminton Fernández

Estética: **bold authority** — azul petróleo profundo + dorado. Masculino, premium, confiable.
Anclado en su marca real: monograma JF dorado (en la bata) + mármol negro del consultorio.
Deliberadamente distinto de la Dra. Katherine (que es cálido/nude claro).

## Color (OKLCH)
Estrategia: comprometida/drenched — el petróleo carga las secciones oscuras; dorado como joya.

- --petrol      oklch(0.30 0.055 222)   base oscura (hero, contacto)
- --petrol-deep oklch(0.215 0.045 224)  footer, banda
- --petrol-2    oklch(0.38 0.062 218)
- --gold        oklch(0.815 0.095 85)    dorado champán (acentos, monograma)
- --gold-deep   oklch(0.70 0.105 80)     botones (texto petrol-deep encima)
- --bone        oklch(0.967 0.006 210)   fondo claro
- --bone-2      oklch(0.938 0.009 215)
- --ink         oklch(0.265 0.035 226)   texto sobre claro
- --ink-2       oklch(0.455 0.030 224)
- --cream       oklch(0.955 0.012 95)    texto sobre oscuro
- --cream-2     oklch(0.795 0.022 205)
- --line / --line-dark   hairlines

Ritmo de secciones: hero OSCURO → sobre CLARO → cirugías CLARO → banda OSCURA (imagen
quirófano + overlay) → enfoque CLARO → FAQ CLARO → contacto OSCURO → footer OSCURO.

## Tipografía
- Display/UI: **Archivo** (700–900 títulos, 400–500 cuerpo). Fuerte, moderna, masculina.
- Acento serif: **Libre Caslon Display** para el nombre del Dr. (gravitas premium).
- Botones dorados con texto petrol-deep (contraste ~5:1).

## Componentes
- Monograma JF: círculo con borde dorado + "JF" en serif (CSS, imita su bordado real).
- Hero: foto en marco redondeado con borde dorado + badge JF.
- Cirugías: dos grupos (facial/corporal), índice editorial (número serif + título + desc).
- Banda: imagen de quirófano con overlay petróleo + statement serif + chips de seguridad.
- Contacto: panel petróleo; formulario → WhatsApp (compose) que funciona en Vercel.
- FAB WhatsApp dorado con morph a avión (MorphSVGPlugin) en bucle.

## Motion
GSAP 3.13 (core + ScrollTrigger + MorphSVGPlugin) por CDN. Entrada hero, reveals al scroll,
respiración Ken Burns en foto hero, morph WhatsApp. matchMedia para reduced-motion + fallback.

## Preview
launch.json → "jaminton" → http://localhost:8806
