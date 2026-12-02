---
layout: post
title: "Bienvenido a mi Sitio"
date: 2026-07-22 10:00:00 -0300
lang: es
description: "El propósito de este sitio y un resumen técnico de cómo funciona: Jekyll, Liquid, front-matter, GitHub Pages y el pipeline completo de despliegue."
topics:
  - meta
  - jekyll
  - sitios-estaticos
---

Bienvenido a mi sitio personal creado con **Jekyll** y alojado en **GitHub Pages**.

## Propósito de este sitio

Las notas publicadas aquí son un archivo personal: un lugar para guardar ideas, explicaciones y referencias que quiero poder repasar. Los temas son abiertos: tecnología, ingeniería de software, lógica, experiencias personales o cualquier otra cosa que me resulte de interés volver a consultar de tanto en tanto.

Este no es un blog en el sentido tradicional. Las notas pueden ser cortas o largas, detalladas o preliminares. El objetivo es la accesibilidad antes que la presentación: tener la información en un lugar donde pueda encontrarla de nuevo.

## Cómo funciona este sitio

Interpretar el código del sitio requiere cierta familiaridad con Jekyll y su ecosistema. A continuación hay un desglose detallado de los conceptos clave.

### Jekyll

[Jekyll](https://jekyllrb.com/) es un **generador de sitios estáticos** (static site generator) escrito en Ruby. Lee una carpeta con archivos Markdown, plantillas HTML y configuración, y genera un sitio web estático completo: sin base de datos ni lógica del lado del servidor en tiempo de ejecución.

El comando de compilación es:
```bash
bundle exec jekyll build
```
El resultado se genera en `_site/`, que es lo que finalmente se despliega.

### Front-Matter

Cada post y página comienza con un bloque YAML delimitado por `---`. Jekyll lee estos metadatos y los deja disponibles como variables de página.

```yaml
---
layout: post
title: "My Note Title"
date: 2026-07-22 10:00:00 -0300
lang: es
topics:
  - tecnologia
  - logica
---
```

Campos clave utilizados en este sitio:

| Campo | Propósito |
|---|---|
| `layout` | Plantilla HTML que envuelve este contenido |
| `title` | Título del post, renderizado en las etiquetas `<h1>` y `<title>` |
| `date` | Fecha de publicación, utilizada para ordenar y mostrar |
| `lang` | Código de idioma (`en` / `es`), utilizado para el filtrado bilingüe |
| `topics` | Array de temas, renderizados como etiquetas (pills) y utilizados para generar las páginas de cada tema |
| `description` | Breve resumen mostrado en el listado de `/writing/` |
| `related_notes` | Array de slugs de posts renderizados como una lista de "Notas relacionadas" al pie del post |
| `recommended` | Array de slugs de posts renderizados como una lista de "Recomendado" al pie del post |

<br>
### Layouts y la carpeta `_layouts/`

Los layouts son plantillas HTML almacenadas en `_layouts/`. Forman una cadena de herencia:

```
default.html         ← base HTML shell (head, header, footer)
  └── home.html      ← homepage: bio + topics cloud + post list
  └── page.html      ← generic page (About)
  └── writing.html   ← /writing/ archive: post cards
  └── post.html      ← individual notes: title, meta, body, related notes
  └── topic.html     ← per-topic index pages (auto-generated)
```

Un layout declara a su propio padre con `layout: <name>` en su propio front-matter. `{% raw %}{{ content }}{% endraw %}` es donde se inyecta el contenido hijo.

### Plantillas Liquid

Jekyll utiliza [Liquid](https://shopify.github.io/liquid/){: .external-link target="_blank" rel="noopener noreferrer"} como motor de plantillas. Se ejecuta en tiempo de compilación (build time), no en el navegador.

{% raw %}
```liquid
{% for post in site.posts %}
  <a href="{{ post.url }}">{{ post.title }}</a>
{% endfor %}
```

Conceptos clave:

- `{{ variable }}` — imprime un valor
- `{% tag %}` — lógica: `for`, `if`, `assign`, `include`
- `site.*` — datos globales del sitio (`site.posts`, `site.navigation`, `site.data`)
- `page.*` — front-matter de la página actual (`page.title`, `page.lang`, `page.topics`)
{% endraw %}

### La carpeta `_data/`

Los archivos YAML en `_data/` son accesibles como `site.data.<filename>`. Este sitio utiliza `_data/translations.yml` para almacenar todos los textos de la interfaz en inglés y español, permitiendo el cambio de idioma sin duplicar layouts.

### La carpeta `_plugins/`

El archivo `_plugins/topic_generator.rb` es un generador personalizado de Jekyll en Ruby. Se ejecuta al compilar el sitio, lee el array `topics` de cada post y crea dinámicamente una página `/topics/<slug>/index.html` por cada tema único. Por esta razón no es necesario mantener manualmente las páginas de temas.

### GitHub Pages y despliegue

El sitio se despliega mediante un flujo de trabajo de GitHub Actions (`.github/workflows/deploy.yml`). En cada push a la rama `main`, el workflow:

1. Descarga el repositorio (checkout).
2. Instala Ruby y ejecuta `bundle exec jekyll build`.
3. Sube la carpeta `_site/` como un artefacto de GitHub Pages.
4. Lo despliega en `https://lgcallejask.github.io`.

El `Gemfile` fija las dependencias: Jekyll (`~> 4.3`) y el plugin `jekyll-relative-links`, que permite que los archivos Markdown se vinculen entre sí mediante el nombre de archivo en lugar de usar URLs absolutas.
