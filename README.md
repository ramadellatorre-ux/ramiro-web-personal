# Ramiro Della Torre — Web Personal v2

Landing de marca personal, versión **Miami, FL**. Rediseño single-file (todo en `index.html`) con enfoque en los 2 pilares: diseño web + automatización con IA.

## Stack

- **HTML + CSS + JS** puro, un solo archivo, sin build step ni dependencias.
- **Tipografías:** Bricolage Grotesque (display) · Instrument Sans (body) · JetBrains Mono (UI) — Google Fonts.
- **Paleta:** paper `#faf8f5` + tinta `#1a1714` + naranja `#ff6b35`.

## Qué incluye

- Hero con diagrama de workflow animado (WhatsApp/Web → IA → cliente registrado).
- Secciones: Problema · Servicios · Trabajos (portfolio) · Proceso · Contacto.
- Reveal on scroll (IntersectionObserver), responsive y `prefers-reduced-motion`.
- SEO básico + focus states accesibles.

## Cómo correr local

```bash
cd ramiro-web-personal-v2
python3 -m http.server 8080
# abrir http://localhost:8080
```

## Deploy

**GitHub Pages**
```bash
gh repo create ramiro-web-personal --public --source=. --push
# Settings → Pages → Source: main / root
```

**Vercel:** importar el repo → deploy automático en cada push a `main`.

## Pendientes / TODO antes de publicar

- [ ] **WhatsApp:** los links usan el placeholder `wa.me/10000000000`. Reemplazar por el número real de Miami en los 2 CTAs.
- [ ] **Email:** el mailto apunta a `hola@ramirodelatorre.com` (dominio con una sola "l" y sin dominio confirmado). Verificar/definir.
- [ ] **Redes:** los links de Instagram y LinkedIn en el footer van a las home genéricas — apuntar a los perfiles reales.
- [ ] **Dominio** definitivo.

## Notas

- El HTML original venía con encoding roto (mojibake en acentos/ñ). Esta versión ya está corregida a UTF-8.
- v1 de la marca personal (dark + lima, Buenos Aires) vive en `../Web Marca Personal RDT/`.
