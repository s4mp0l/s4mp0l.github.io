# Guía de deploy — s4mp0l.github.io

Sitio hecho con **Jekyll + Chirpy**, publicado en **GitHub Pages** mediante
**GitHub Actions**. Esta guía cubre: preview local (en Kali/Linux) y publicación.

---

## 1. Preview local (opcional pero recomendado)

### 1.1 Instalar dependencias en Kali / Debian

```bash
sudo apt-get update
sudo apt-get install -y ruby-full build-essential zlib1g-dev
```

Para no instalar gems como root, agregá esto a tu `~/.zshrc` (o `~/.bashrc`) y
reabrí la terminal:

```bash
export GEM_HOME="$HOME/.gem"
export PATH="$HOME/.gem/bin:$PATH"
```

Instalá Bundler:

```bash
gem install bundler
```

### 1.2 Instalar las dependencias del sitio

Desde la raíz del repo (`s4mp0l.github.io/`):

```bash
bundle install
```

### 1.3 Levantar el servidor local

```bash
bundle exec jekyll serve
```

Abrí <http://127.0.0.1:4000>. El servidor recarga solo cuando editás archivos
(los cambios en `_config.yml` sí requieren reiniciarlo con Ctrl+C y volver a
correr el comando).

---

## 2. Publicar en GitHub Pages

### 2.1 Requisitos

- El repositorio debe ser **público** (necesario para GitHub Pages en el plan
  gratuito).
- El repo ya incluye el workflow `.github/workflows/pages-deploy.yml`, que
  **buildea y publica** el sitio automáticamente en cada push a `main`.

### 2.2 (Una sola vez) Si generás `Gemfile.lock` localmente

Si corriste `bundle install` en Kali, se crea un `Gemfile.lock`. Por defecto
está ignorado en `.gitignore`, así que **no hace falta commitearlo**. Si decidís
versionarlo, antes ejecutá esto para que el runner Linux de Actions pueda
resolver las gems:

```bash
bundle lock --add-platform x86_64-linux
```

### 2.3 Subir los cambios

```bash
git add -A
git commit -m "Rediseño: portfolio + blog con Jekyll Chirpy"
git push origin main
```

### 2.4 (Una sola vez) Configurar la fuente de Pages — paso MANUAL

Este paso se hace en la interfaz web de GitHub (no se puede automatizar desde
el repo). Hoy el sitio probablemente usa "Deploy from a branch"; hay que
cambiarlo a Actions:

1. Entrá a tu repo en GitHub → **Settings**.
2. En el menú lateral, **Pages**.
3. En **Build and deployment → Source**, elegí **GitHub Actions**.

> Importante: este cambio solo se hace una vez. Después, cada `git push` a
> `main` dispara el deploy automáticamente.
{: .prompt-warning }

### 2.5 Verificar el deploy

1. Andá a la pestaña **Actions** del repo.
2. Vas a ver el workflow **"Build and Deploy"** corriendo.
3. Cuando termine en verde (build + deploy), el sitio queda publicado en:

   **<https://s4mp0l.github.io>**

El primer deploy puede tardar un par de minutos.

---

## 3. Flujo de trabajo día a día

1. Escribí/editá tu post en `_posts/YYYY-MM-DD-titulo.md`.
2. (Opcional) Previsualizá con `bundle exec jekyll serve`.
3. `git add -A && git commit -m "Nuevo post: ..." && git push`.
4. GitHub Actions rebuildea y publica solo. Listo.

---

## 4. Troubleshooting

- **El workflow falla en "Test site" (htmlproofer):** suele ser un link roto
  interno o una imagen que no existe. Revisá el log del job en Actions y corregí
  la ruta.
- **Cambié `_config.yml` y no veo cambios en local:** reiniciá `jekyll serve`
  (ese archivo no se recarga en caliente).
- **La página carga sin estilos:** verificá que `url` en `_config.yml` sea
  exactamente `https://s4mp0l.github.io` y que `baseurl` esté vacío (`""`).
- **Error de plataforma al correr Actions con `Gemfile.lock` versionado:**
  corré `bundle lock --add-platform x86_64-linux` y volvé a pushear.
