# skydash-base — Plantilla Jinja2 base

Fuente de verdad para assets y templates Skydash. Todas las apps copian desde aquí.

## Estructura

```
skydash-base/
├── static/                  → copiar a app/static/
│   ├── css/style.css
│   ├── js/
│   ├── fonts/
│   ├── images/
│   └── vendors/
└── templates/               → copiar a app/templates/
    ├── base.html
    ├── auth/
    │   └── login.html
    └── partials/
        ├── _navbar.html
        ├── _sidebar.html
        └── _footer.html
```

## Copiar a una nueva app

```bash
cp -r /home/angomezr/skydash-base/static/   /home/angomezr/apps/<nombre-app>/app/static/
cp -r /home/angomezr/skydash-base/templates/ /home/angomezr/apps/<nombre-app>/app/templates/
```

## Variables de contexto requeridas en cada router

Todos los `TemplateResponse` deben incluir:

```python
from datetime import datetime

context = {
    "request": request,
    "current_user": current_user,   # objeto con .name, .email, .role
    "nav_items": nav_items,         # lista de ítems del sidebar
    "now": datetime.now(),          # para el año en el footer
}
```

## Estructura de nav_items

```python
# Ítem simple
{"label": "Dashboard", "icon": "icon-grid", "url": "/"}

# Ítem con submenú
{
    "label": "Gestión",
    "icon": "icon-layout",
    "url": "/gestion",
    "children": [
        {"label": "Listado", "url": "/gestion/lista"},
        {"label": "Nuevo",   "url": "/gestion/nuevo"},
    ]
}
```

## Bloques disponibles en base.html

| Bloque | Uso |
|---|---|
| `title` | Título de la pestaña (sin el sufijo " \| Grupo Galilea") |
| `extra_css` | `<link>` adicionales específicos de la página |
| `breadcrumb` | Migas de pan |
| `content` | Contenido principal de la página |
| `extra_js` | `<script>` adicionales al final del body |

## Ejemplo de página hija

```html
{% extends "base.html" %}

{% block title %}Mis Registros{% endblock %}

{% block breadcrumb %}
<nav aria-label="breadcrumb">
  <ol class="breadcrumb">
    <li class="breadcrumb-item"><a href="/">Inicio</a></li>
    <li class="breadcrumb-item active">Registros</li>
  </ol>
</nav>
{% endblock %}

{% block content %}
<div class="row">
  <div class="col-12">
    <div class="card">
      <div class="card-body">
        <h4 class="card-title">Mis Registros</h4>
        <!-- contenido aquí -->
      </div>
    </div>
  </div>
</div>
{% endblock %}
```
