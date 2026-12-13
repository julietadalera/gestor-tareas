# Gestor de Tareas

Sistema web de gestión de tareas que permite **registrar, visualizar, filtrar y eliminar** tareas pendientes.
Cada tarea tiene un título, una descripción, una fecha y un estado (pendiente o completada).

> Proyecto académico desarrollado por etapas (sprints).

**Sitio publicado:** https://julietadalera.github.io/gestor-tareas/

## Objetivo

Facilitar la organización personal mediante una interfaz sencilla para administrar tareas.

## Integrantes

| Nombre | Usuario de GitHub |
|--------|-------------------|
| Julieta Dalera | [@julietadalera](https://github.com/julietadalera) |

## Estructura del proyecto

```
gestor-tareas/
├── index.html          # Página de inicio
├── tareas.html         # Listado (tabla) y filtros
├── nueva-tarea.html    # Formulario de registro
├── css/
│   └── style.css       # Hoja de estilos externa
├── img/
│   └── logo.svg
└── README.md
```

## Sprint 2: estilos y responsividad

- CSS externo y nativo (sin frameworks ni estilos inline) en `css/style.css`.
- Variables CSS en `:root` para colores, tipografías, espaciados y radios.
- Tipografías de Google Fonts: **Poppins** (títulos) e **Inter** (texto).
- Layout con **CSS Grid** (estructura de página y formularios) y **Flexbox** (cabecera, navegación, botones, pie).
- Responsive con `@media` para móvil (375px) y escritorio (1280px+); en móvil la tabla se transforma en tarjetas para evitar scroll horizontal.
- Estados `:hover`, `:focus-visible` y `:active` en enlaces, botones y campos.

## Sprints

| Sprint | Contenido | Fecha límite | Estado |
|--------|-----------|--------------|--------|
| 1 | HTML5 semántico, Git y GitHub | - | Entregado |
| 2 | Estilización y layout responsivo con CSS3 | 27/11 | En curso |
| 3 | Lógica client-side, DOM y eventos con JS/TS | 18/12 | Pendiente |
| 4 | Persistencia, bibliotecas/APIs y deploy | 14/01 | Pendiente |

## Cómo ejecutar

1. Clonar el repositorio: `git clone https://github.com/julietadalera/gestor-tareas.git`
2. Abrir `index.html` en el navegador (o usar la extensión *Live Server* de VS Code).
