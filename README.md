# 🍷 Sommelier Virtual — Guía de Publicación en Vercel

## Estructura del proyecto
```
sommelier-vercel/
├── api/
│   └── chat.js          ← Función serverless (protege tu API key)
├── public/
│   └── index.html       ← La app que ven tus clientes
├── vercel.json          ← Configuración de Vercel
└── README.md
```

---

## PASO 1 — Personaliza el catálogo

Abre `public/index.html` y busca estas dos líneas al inicio del script:

```js
const RESTAURANT_NAME = "Tu Vinoteca";  // ← Pon el nombre de tu restaurante

const WINE_CATALOG = `...`;  // ← Pega aquí tus ~500 vinos
```

**Formato recomendado para cada vino (una línea por vino):**
```
Nombre: Zuccardi Malbec | Tipo: Tinto | Uva: Malbec | País: Argentina | Región: Mendoza | Año: 2021 | Precio: $45.000 | Características: Cuerpo pleno, notas a ciruela y chocolate | Maridaje: Carnes rojas
```

---

## PASO 2 — Sube el proyecto a GitHub

1. Ve a https://github.com y crea una cuenta si no tienes
2. Crea un repositorio nuevo (ej: `sommelier-virtual`)
3. Sube los 4 archivos manteniendo la misma estructura de carpetas

---

## PASO 3 — Despliega en Vercel

1. Ve a https://vercel.com y regístrate con tu cuenta de GitHub
2. Haz clic en **"Add New Project"**
3. Selecciona tu repositorio `sommelier-virtual`
4. Haz clic en **"Deploy"** (Vercel detecta la configuración automáticamente)

---

## PASO 4 — Agrega tu clave API (MUY IMPORTANTE)

En Vercel, después del deploy:
1. Ve a tu proyecto → **Settings** → **Environment Variables**
2. Agrega esta variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-api03-...` (tu clave real)
3. Haz clic en **Save**
4. Ve a **Deployments** → haz clic en los 3 puntos → **Redeploy**

✅ Tu clave queda guardada de forma segura en el servidor. Nunca la verán tus clientes.

---

## PASO 5 — ¡Comparte el link!

Vercel te da una URL tipo:
```
https://sommelier-virtual-turestaurante.vercel.app
```

Puedes compartir ese link, incrustarlo en tu sitio web con un iframe, o conectar tu propio dominio desde Vercel Settings → Domains.

---

## Costos

- **Vercel:** Gratis para proyectos personales / pequeños
- **Anthropic API:** Pagas solo por uso (~$0.003 por conversación de 10 mensajes)
  - Con 1.000 conversaciones/mes ≈ $3 USD

---

## Soporte

Para cambiar el catálogo de vinos, simplemente edita `index.html`, sube el cambio a GitHub, y Vercel lo actualiza automáticamente en segundos.
