[README (2).md](https://github.com/user-attachments/files/36214352/README.2.md)
# FORUM AI

> Aplicación web que convierte una pregunta en un hilo de foro con varias perspectivas generadas por IA · Proyecto Intermodular I · 1º CFGS ASIR · Curso 2026/27

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-blue)
![Metodología](https://img.shields.io/badge/metodolog%C3%ADa-Kanban-green)

## Elevator Pitch

Para **estudiantes y personas que investigan herramientas, cursos o soluciones tecnológicas** y que pierden tiempo comparando opiniones repartidas en muchas páginas y foros, **FORUM AI** es **una aplicación web** que **convierte una pregunta en un hilo organizado con tres perspectivas generadas por IA y un resumen de acuerdos y desacuerdos**. A diferencia de buscar en múltiples fuentes o de un chat lineal, ofrece **una lectura clara tipo foro, con roles diferenciados y un historial de debates consultable**.

> Las intervenciones están identificadas como **simuladas por IA**: no son testimonios reales.

## Producto Mínimo Viable (MVP v1.0)

- [ ] **M1** · Formulario de consulta con validación de entrada
- [ ] **M2** · Endpoint backend que recibe la pregunta y devuelve JSON estructurado
- [ ] **M3** · Consumo de una API REST de IA desde el servidor (clave en variable de entorno)
- [ ] **M4** · Generación de tres perspectivas mediante plantillas de prompt por rol
- [ ] **M5** · Interfaz responsive con hilo de foro e identidad de rol
- [ ] **M6** · Persistencia relacional e historial con CRUD básico

### Fuera de la v1.0 (futuro)

Autenticación y perfiles, comentarios y debate multi-ronda, votaciones, modo oscuro, notificaciones, exportación a PDF, enlaces para compartir, buscador avanzado, app móvil y moderación.

## Gestión del proyecto

- **Metodología:** Kanban (Backlog → To Do → In Progress → Review → Done), con límite de 2 tarjetas en *In Progress* y revisión por el compañero antes de pasar a *Done*.
- **Tablero Kanban:** [Trello · forum-ai-desarrollo](https://trello.com/invite/b/6b100faed15a61a1b88565f3/ATTI2712d79ffe6b50fed33f1ffa9cdf46e324BBB238/forum-ai-desarrollo)
- **Documentación:** carpeta [`/docs`](./docs)

## Tecnologías previstas

- Aplicación web responsive (interfaz de foro)
- Backend con API REST propia (JSON)
- API REST externa de IA (no se entrena modelo propio)
- Base de datos relacional
- Git y GitHub

## Estructura del repositorio

```text
.
├── README.md
├── .gitignore
└── docs/          # Documentación del proyecto (actividades 1 a 9)
```

## Equipo

| Nombre | GitHub |
|--------|--------|
| Josue Diaz | [@josuediazarias1786-dotcom](https://github.com/josuediazarias1786-dotcom) |
| Iker Sadik | [@usuario](https://github.com/usuario) |

## Normas de trabajo

- Cada miembro trabaja con **su cuenta personal** de GitHub.
- Los cambios se hacen en ramas y se integran mediante *pull request*.
- **Nunca** se suben claves de API, contraseñas ni ficheros `.env` (ver `.gitignore`).
- Se aplicarán límites de consultas y no se almacenarán datos personales innecesarios.

## Licencia

Proyecto académico del IES El Caminàs. Uso educativo.
