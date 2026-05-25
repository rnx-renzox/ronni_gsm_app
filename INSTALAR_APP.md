# 📲 Instalar Ronni GSM como App

## Opción A — GitHub Pages (recomendado, GRATIS)

### Paso 1: Subir los archivos a GitHub
Necesitas subir estos 4 archivos a un repo de GitHub:
- `ronni_gsm.html`
- `manifest.json`
- `sw.js`
- `icon-192.png`
- `icon-512.png`

### Paso 2: Activar GitHub Pages
1. En tu repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / `root`
4. Click **Save**
5. En ~1 minuto tienes una URL pública:
   `https://TU-USUARIO.github.io/TU-REPO/ronni_gsm.html`

### Paso 3: Instalar en Android
1. Abre Chrome en tu celular
2. Ve a la URL de GitHub Pages
3. Menú (3 puntos) → **"Añadir a pantalla de inicio"**
   O espera el banner automático **"📲 Instalar App"**
4. Confirma → ¡Listo! Aparece como app en tu celular

### Paso 4: Instalar en iPhone (iOS)
1. Abre Safari (debe ser Safari, no Chrome)
2. Ve a la URL
3. Botón compartir (cuadrado con flecha ↑)
4. **"Añadir a pantalla de inicio"**
5. Confirma

---

## Opción B — Netlify (aún más fácil)
1. Ve a https://netlify.com → drag & drop de la carpeta con los 5 archivos
2. Obtienes URL instantánea tipo `https://ronni-gsm.netlify.app`
3. Instala como en el Paso 3

---

## ¿Qué hace la app instalada?
- ✅ Aparece en el launcher del celular con ícono propio
- ✅ Se abre en pantalla completa (sin barra del navegador)
- ✅ Accede al backend en Render → Google Drive
- ✅ Si no hay internet, carga desde cache (datos locales)
- ✅ Se actualiza automáticamente cuando cambias el HTML
- ✅ Funciona en Android e iPhone

## Estructura de archivos necesaria
```
tu-repo/
  ├── ronni_gsm.html   ← App principal
  ├── manifest.json    ← Config PWA
  ├── sw.js            ← Service Worker (cache + offline)
  ├── icon-192.png     ← Ícono app
  └── icon-512.png     ← Ícono splash screen
```
