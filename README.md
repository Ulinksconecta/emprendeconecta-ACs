# Tríptico / Flyer — Servicios para la Reactivación y Fortalecimiento de ACs

Este repositorio contiene un **flyer estático** (archivo `index.html`) listo para publicarse en **GitHub Pages**. No requiere Node, Vite ni instalaciones: solo subir el archivo.

---

## 🧭 ¿Qué hay en este repo?
- `index.html` — La página con el diseño (usa Tailwind por CDN).
- `LICENSE` — MIT (opcional, te da permiso para reutilizar y modificar).

---

## 🚀 Publicar en GitHub Pages (100% principiante)

### Opción A: usando solo la web (más fácil)
1. Entra a https://github.com y **inicia sesión** (o crea tu cuenta).
2. Haz clic en **New** para crear un repositorio nuevo.
3. Ponle nombre, por ejemplo: `brochure-acs`.
   - **Visibility**: Public (recomendado para Pages).
   - **No** marques “Add a README” (no es obligatorio).
4. Clic en **Create repository**.
5. En la nueva pantalla, haz clic en **Add file → Upload files**.
6. Arrastra y suelta el archivo `index.html` (y opcionalmente `LICENSE`).
7. Abajo, haz clic en **Commit changes**.
8. Ve a **Settings → Pages** (barra lateral izquierda).
9. En **Source**, elige **Deploy from a branch**.
10. Selecciona **Branch: `main`** y **Folder: `/ (root)`**. Clic en **Save**.
11. Espera unos segundos y verás un enlace del tipo:
    `https://TU-USUARIO.github.io/brochure-acs/`
12. Ábrelo: ¡tu flyer está publicado! 🎉

> Tip: Si no ves la opción Pages, verifica que el repo sea **público** o busca “Pages” en la caja de búsqueda de Settings.

### Opción B: con Git (línea de comandos, opcional)
1. Descarga este proyecto y descomprime.
2. Abre la terminal en la carpeta descomprimida y ejecuta:
   ```bash
   git init
   git add .
   git commit -m "Publicación inicial del flyer"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/brochure-acs.git
   git push -u origin main
   ```
3. Activa GitHub Pages: **Settings → Pages → Source: Deploy from a branch → main / (root)**.

---

## ✏️ Personalizar
- **Título y descripción**: edítalos en `<head>` dentro de `index.html`.
- **Colores/estilos**: Cambia clases de Tailwind en el HTML.
- **Texto de contacto**: al final del `index.html` (WhatsApp y correo).
- **Impresión**: En tu navegador, usa `Ctrl/Cmd + P` para imprimir a PDF.
- **Dominio propio (opcional)**: en `Settings → Pages` agrega tu dominio y crea un registro CNAME en tu proveedor de dominio.

---

## 🧩 ¿Quieres convertirlo a React/Vite?
No es necesario para GitHub Pages, pero si lo prefieres, te puedo generar el proyecto base listo para deploy.

---

## 📄 Licencia
MIT — úsalo, modifícalo y publícalo libremente. Agradece con una estrellita ⭐ en GitHub si te sirvió.
