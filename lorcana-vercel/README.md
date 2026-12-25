# 🌟 Lorcana Companion — Grimorio Digital

Aplicación completa para el TCG Disney Lorcana: catálogo de cartas, escáner con IA, colección personal y gestión de mazos.

## 🚀 Desplegar en Vercel

### Paso 1 — Sube el proyecto a GitHub

```bash
git init
git add .
git commit -m "Lorcana Companion v1"
git remote add origin https://github.com/TU_USUARIO/lorcana-companion.git
git push -u origin main
```

### Paso 2 — Conecta con Vercel

1. Ve a [vercel.com](https://vercel.com) → **Add New Project**
2. Importa tu repositorio de GitHub
3. En configuración: Framework = **Other**, Root = `/lorcana-vercel`
4. Haz clic en **Deploy**

### Paso 3 — Añade tu API Key de Gemini

En el dashboard de Vercel, ve a tu proyecto:
**Settings → Environment Variables** y añade:

| Name | Value |
|------|-------|
| `GOOGLE_API_KEY` | `AIza...` (tu API key de Google AI Studio) |

Consigue tu key en: https://aistudio.google.com/app/apikey

Después haz **Redeploy** para aplicar la variable.

---

## 📁 Estructura del proyecto

```
lorcana-vercel/
├── api/
│   ├── scan.js          ← Escáner IA vía Gemini (Edge Function, clave en el servidor)
│   └── cards.js         ← Proxy del catálogo de LorcanaJSON
├── public/
│   └── index.html       ← La app completa (frontend único)
├── vercel.json          ← Rutas de Vercel
├── package.json
├── .env.example         ← Variables de entorno de ejemplo
├── .gitignore
└── README.md
```

## ✨ Funcionalidades

- 📚 **Catálogo completo** — todos los sets de Lorcana con búsqueda y filtros (tinta, rareza, tipo)
- 📷 **Escáner IA** — identifica cartas con la cámara o subiendo una foto (vía `/api/scan` + Gemini)
- ⭐ **Colección** — estadísticas, valor estimado, progreso por set y distribución por tinta/rareza
- 🃏 **Mazos** — crea y gestiona mazos con hasta 60 cartas (máximo 2 tintas por mazo, regla oficial)
- ⬆⬇ **Export/Import** — JSON, CSV, texto plano
- ☁ **Modo offline** — funciona sin conexión a la API de cartas (catálogo demo + localStorage)

## 🔒 Seguridad

La API key de Gemini nunca se expone en el frontend. Todas las llamadas a la IA se hacen a través de `/api/scan` (Edge Function en Vercel), que inyecta la key desde las variables de entorno del servidor.

## 🛠 Desarrollo local

```bash
npm install -g vercel
vercel dev
```

Copia `.env.example` a `.env.local` y rellena tu key:

```
GOOGLE_API_KEY=AIza...
```
