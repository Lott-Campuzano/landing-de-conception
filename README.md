# Conception v1.0 (Landing Page)

[English](#english) · [Español](#español) · [Live Site](https://conception-v1.vercel.app/)

---

<a id="english"></a>

## English

The original **Conception v1.0** landing page (`Comunidad de Conception` / Conception Software)—predecessor to [`conception-reboot`](https://github.com/Lott-Campuzano/conception-reboot).

Static site built with **HTML** and **Bootstrap 5.2.3** (loaded via CDN), with no build tools or JavaScript frameworks.

**Live site:** <https://conception-v1.vercel.app/>

### What's on the page

- **Fixed responsive navbar:** Conception logo, links (`Solutions`, `Systems`, `Productions`), search bar, and account icon.
- **Hero fade carousel:** 3 slides introducing Conception's concept products — **Ventura**, **Typeroom**, and **Spatial Loops**.
- **Product cards:**
  - **Typeroom** — word processor (Windows, Mac OS, Linux).
  - **Spatial Studio** — next-generation DAW for music producers (Windows, Mac OS, Linux).
  - **Ventura** — app for exploring the world (Android, iOS, Harmony OS).
- **Team featurettes:** alternating two-column profiles for the 5 community members (**Titi**, **YOSS**, **El profe**, **Isa**, and **Geeker**), showing their focus areas, certifications, languages, frameworks, skills, and values.
- **Dark footer:** newsletter sign-up form, 6 navigation columns (*Educación*, *Creatividad*, *Empresas*, *Nosotros*, *Programación*, *Utilidades*), copyright notice, and social links.

### Project structure

```text
index.html        → full landing page (Bootstrap 5.2.3)
css/fuentes.css   → custom JetBrains Mono helper class (.jmb)
fnt/              → bundled Fira Code, Fira Mono, and JetBrains Mono fonts (SIL OFL)
img/              → SVG logos, GIMP source (Logo.xcf), Unsplash hero photos, and team portraits
html/             → reserved directory for subpages
```

### Running locally

Because `index.html` references images from the root path (`/img/...`), serve the repo from a local static server rather than opening it via `file://`:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

### Credits

© 2024 **Comunidad de Conception** · [Lott Campuzano](https://github.com/Lott-Campuzano).

---

<a id="español"></a>

## Español

Landing page original de **Conception v1.0** (`Comunidad de Conception` / Conception Software) — antecesora de [`conception-reboot`](https://github.com/Lott-Campuzano/conception-reboot).

Sitio estático hecho con **HTML** y **Bootstrap 5.2.3** (por CDN), sin herramientas de compilación ni frameworks de JavaScript.

**Sitio en vivo:** <https://conception-v1.vercel.app/>

### Qué incluye la página

- **Barra de navegación fija y adaptable:** logotipo de Conception, enlaces (`Solutions`, `Systems`, `Productions`), buscador e icono de cuenta.
- **Carrusel principal con transición fade:** 3 diapositivas presentando los proyectos concepto de Conception — **Ventura**, **Typeroom** y **Spatial Loops**.
- **Tarjetas de productos:**
  - **Typeroom** — procesador de texto (Windows, Mac OS, Linux).
  - **Spatial Studio** — DAW de próxima generación para productores musicales (Windows, Mac OS, Linux).
  - **Ventura** — aplicación para explorar el mundo (Android, iOS, Harmony OS).
- **Sección de integrantes:** perfiles en diseño zigzag para los 5 miembros de la comunidad (**Titi**, **YOSS**, **El profe**, **Isa** y **Geeker**), con sus áreas, certificaciones, lenguajes, frameworks, habilidades y valores.
- **Footer oscuro:** registro al newsletter, 6 columnas de enlaces (*Educación*, *Creatividad*, *Empresas*, *Nosotros*, *Programación*, *Utilidades*), aviso de derechos y redes sociales.

### Estructura del proyecto

```text
index.html        → landing page completa (Bootstrap 5.2.3)
css/fuentes.css   → clase auxiliar para JetBrains Mono (.jmb)
fnt/              → tipografías incluidas: Fira Code, Fira Mono y JetBrains Mono (SIL OFL)
img/              → logotipos SVG, archivo fuente (Logo.xcf), fotos de portada de Unsplash y fotos del equipo
html/             → carpeta reservada para subpáginas
```

### Cómo verlo en local

Como `index.html` enlaza las imágenes desde la raíz (`/img/...`), conviene servir el repositorio con un servidor estático local en lugar de abrir el archivo directamente por `file://`:

```sh
python3 -m http.server 8000
```

Después abre <http://localhost:8000>.

### Créditos

© 2024 **Comunidad de Conception** · [Lott Campuzano](https://github.com/Lott-Campuzano).
