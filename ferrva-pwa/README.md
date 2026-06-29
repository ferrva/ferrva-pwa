# Ferrva PT — PWA · Guía de despliegue

App de partes de trabajo para cerraduras electrónicas.  
Funciona offline, instalable en móvil, genera PDF y envía por email.

---

## 📁 Estructura de archivos

```
ferrva-pwa/
├── index.html        ← App completa
├── manifest.json     ← Configuración PWA
├── sw.js             ← Service Worker (modo offline)
├── CNAME             ← Dominio personalizado (app.ferrva.com)
├── README.md         ← Esta guía
└── icons/
    ├── icon-72x72.png
    ├── icon-96x96.png
    ├── icon-128x128.png
    ├── icon-144x144.png
    ├── icon-152x152.png
    ├── icon-192x192.png
    ├── icon-384x384.png
    └── icon-512x512.png
```

---

## 🚀 Despliegue en GitHub Pages (paso a paso)

### 1. Crear repositorio en GitHub

1. Ve a [github.com](https://github.com) e inicia sesión (o crea cuenta gratuita)
2. Clic en **"New repository"**
3. Nombre: `ferrva-pwa` (o el que prefieras)
4. Visibilidad: **Public** (requerido para GitHub Pages gratuito)
5. Clic en **"Create repository"**

### 2. Subir los archivos

**Opción A — Desde el navegador (más fácil):**
1. En tu repositorio recién creado, clic en **"uploading an existing file"**
2. Arrastra toda la carpeta `ferrva-pwa/` (o selecciona todos los archivos)
3. Clic en **"Commit changes"**

**Opción B — Con Git (si tienes Git instalado):**
```bash
cd ferrva-pwa
git init
git add .
git commit -m "Primer despliegue Ferrva PT"
git remote add origin https://github.com/TU-USUARIO/ferrva-pwa.git
git branch -M main
git push -u origin main
```

### 3. Activar GitHub Pages

1. En tu repositorio, ve a **Settings** (⚙️)
2. En el menú lateral, clic en **Pages**
3. En "Source" selecciona: **Deploy from a branch**
4. Branch: **main** / carpeta: **/ (root)**
5. Clic en **Save**

GitHub tardará 1-2 minutos en publicar la app.  
URL temporal: `https://TU-USUARIO.github.io/ferrva-pwa`

### 4. Configurar dominio personalizado (app.ferrva.com)

**En GitHub:**
1. En Settings → Pages, introduce `app.ferrva.com` en el campo "Custom domain"
2. Marca la casilla **"Enforce HTTPS"**
3. Clic en **Save** (el archivo CNAME ya está incluido en los archivos)

**En tu proveedor de DNS (donde gestiones ferrva.com):**

Añade un registro CNAME:
```
Tipo:   CNAME
Nombre: app
Valor:  TU-USUARIO.github.io.
TTL:    3600 (o Auto)
```

La propagación DNS puede tardar entre 10 minutos y 24 horas.  
Una vez activo, la app estará en: **https://app.ferrva.com**

---

## 📱 Instalar en el móvil

**En iPhone/iPad (Safari):**
1. Abre `https://app.ferrva.com` en Safari
2. Toca el botón de compartir (□↑)
3. Toca **"Añadir a pantalla de inicio"**
4. Confirma → la app aparece como icono en el escritorio

**En Android (Chrome):**
1. Abre `https://app.ferrva.com` en Chrome
2. Aparecerá un banner automático "Añadir a pantalla de inicio"
3. O desde el menú (⋮) → "Añadir a pantalla de inicio"

---

## 🔄 Actualizar la app

Para publicar cambios:
1. Modifica `index.html` con los cambios necesarios
2. En GitHub, ve al archivo → clic en el lápiz ✏️ → edita → "Commit changes"
3. O sube el archivo actualizado reemplazando el anterior

Los usuarios con la PWA instalada recibirán la actualización automáticamente la próxima vez que abran la app con conexión.

---

## 💾 Almacenamiento de datos

Los albaranes se guardan en el **localStorage del navegador** del dispositivo.  
- Cada técnico tiene sus propios albaranes en su móvil
- No se comparten entre dispositivos automáticamente
- Para sincronización entre dispositivos, en el futuro se puede añadir Firebase o Supabase

---

## ✉️ Envío de email

La app abre el cliente de email del móvil (Mail, Gmail, etc.) con el asunto y cuerpo prefabricados. El PDF se descarga previamente para adjuntarlo manualmente.

Para envío automático con PDF adjunto (sin pasos manuales), se necesita un servicio backend como **EmailJS** (gratuito hasta 200 emails/mes) — consultar con Ferrva si se desea implementar.

---

## 🛠️ Soporte

Desarrollado con tecnologías web estándar:
- HTML5 + CSS3 + JavaScript (sin frameworks)
- jsPDF para generación de PDF
- Service Worker para modo offline
- localStorage para persistencia de datos

Compatible con: iOS Safari 14+, Android Chrome 90+, cualquier navegador moderno.
