# Smash Padel Club — Sitio funnel de conversión (demo)

4 páginas listas para subir a **GitHub Pages**. Cada `.html` lleva su CSS y JS **incrustados dentro del propio archivo** — no hay carpetas `css/` ni `js/`, así que no hay rutas que se puedan romper al subirlo.

```
smash-padel-club/
├── index.html       → 1. Landing / Inicio
├── registro.html    → 2. Formulario de registro (lead)
├── checkout.html     → 3. Carrito / Checkout (pago simulado)
├── gracias.html      → 4. Thank you page (conversión)
└── README.md
```

## Publicar en GitHub Pages
1. Sube los 4 `.html` directamente a la raíz del repositorio (sin carpetas).
2. **Settings → Pages → Branch: main → `/root`** → Save.
3. Tu web estará en `https://tu-usuario.github.io/tu-repo/`.

## El embudo
`index.html` (elige clase o producto) → **registro.html** (lead, evento `generate_lead`) → **checkout.html** (pago simulado, evento `add_payment_info`) → **gracias.html** (evento `purchase`, aquí se disparan las conversiones).

## Etiquetas — mismas ubicaciones que en el sitio anterior
- **GTM**: `<head>` + noscript tras `<body>`, en las 4 páginas — busca `<!-- INICIO: Google Tag Manager -->`.
- **GA4 / Google Ads**: mejor como tags dentro de GTM, disparados por el evento `purchase` del dataLayer en `gracias.html`. Alternativa manual: bloques comentados en `gracias.html`.
- **Search Console**: meta etiqueta en `<head>` de `index.html`.
- **Meta Pixel**: `<head>` de las 4 páginas + evento `Lead` en registro / `Purchase` en gracias.
- **TikTok Pixel**: `<head>` de las 4 páginas + evento `SubmitForm` en registro / `CompletePayment` en gracias.
- **Looker Studio** y **Meta Business Suite**: no llevan código, se conectan desde su propia plataforma.

⚠️ No actives GTM y los bloques manuales a la vez para la misma herramienta — duplicarías conversiones.
