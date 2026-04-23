# 🟦 Charla Social — PWA de Mensajería

Red social minimalista de mensajería directa. Estilo azul marino y carbón.

## Características
- ✅ Registro y login con email (verificación por email)
- ✅ Perfiles con foto, nombre, usuario y bio
- ✅ Mensajes de texto en tiempo real (WebSockets via Supabase)
- ✅ Sistema de amigos (solicitudes, aceptar/rechazar)
- ✅ Estado en línea (presencia en tiempo real)
- ✅ Notificaciones in-app de nuevos mensajes
- ✅ Notificaciones nativas del navegador
- ✅ PWA instalable (funciona como app nativa)
- ✅ Offline básico (Service Worker con caché)

## Archivos
```
charla-social/
├── index.html       ← App completa
├── sw.js            ← Service Worker (caché + notificaciones push)
├── manifest.json    ← Manifesto PWA (instalable)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## Cómo desplegar (gratis)

### Opción A — Netlify (recomendado)
1. Ve a https://netlify.com → "Add new site" → "Deploy manually"
2. Arrastra la carpeta `charla-social/` entera
3. Listo. Obtienes una URL tipo `https://charla-xyz.netlify.app`

### Opción B — Vercel
1. `npm i -g vercel`
2. Dentro de la carpeta: `vercel --prod`

### Opción C — GitHub Pages
1. Crea un repo, sube los archivos
2. Settings → Pages → Deploy from branch `main`

## Supabase (ya configurado)
- Proyecto: `charla-social` (eu-west-1)
- URL: `https://plgpgytpmnlkglrgucgx.supabase.co`
- Auth, Base de datos y Realtime ya están activos

## Para activar storage de avatares
En Supabase Dashboard → Storage → "New bucket":
- Nombre: `avatars`
- Público: ✅ Sí
- Tamaño máximo: 2MB
- MIME permitidos: `image/png, image/jpeg, image/webp`

## Registrar usuarios
Al crear cuenta, Supabase envía un email de verificación.
Puedes desactivar la verificación en:
Supabase Dashboard → Authentication → Providers → Email → "Confirm email" OFF
(recomendado para pruebas)
