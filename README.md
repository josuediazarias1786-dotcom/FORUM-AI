# FORUM-AI[README.md](https://github.com/user-attachments/files/36214266/README.md)
# OfficeNet

> Diseño y simulación de la red de una oficina · Proyecto Intermodular I · CFGS ASIR · Curso 2026/27

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-blue)
![Simulador](https://img.shields.io/badge/simulador-Cisco%20Packet%20Tracer-1BA0D7)

## Elevator Pitch

Para **pequeñas empresas** que necesitan **una red fiable, segura y fácil de ampliar**, OfficeNet es **un diseño completo de red de oficina, probado en simulación antes de su implantación**, que **reduce errores, costes y tiempos de instalación**. A diferencia de las redes montadas sin planificar, nuestra propuesta **parte de una topología documentada, con direccionamiento IP organizado y VLAN por departamentos**.

## Producto Mínimo Viable (MVP)

- [ ] Topología de red de la oficina (router, switches, puntos de acceso y equipos)
- [ ] Plan de direccionamiento IP con subredes por departamento (VLSM)
- [ ] VLAN configuradas por departamentos
- [ ] Simulación funcional en Cisco Packet Tracer (fichero `.pkt`)
- [ ] Configuración básica y segura de los dispositivos (acceso por SSH y contraseñas cifradas)
- [ ] Documentación técnica: esquema de red, tabla de direcciones y pruebas de conectividad

## Gestión del proyecto

- **Tablero Kanban:** [Enlace a Trello/Jira](https://pega-aqui-el-enlace)
- **Documentación:** carpeta [`/docs`](./docs)

## Estructura del repositorio

```text
.
├── README.md
├── .gitignore
├── docs/          # Documentación del proyecto
├── simulacion/    # Ficheros de Packet Tracer (.pkt)
└── configs/       # Configuraciones de dispositivos (sin contraseñas reales)
```

## Tecnologías

- Cisco Packet Tracer
- Cisco IOS (CLI)
- Git y GitHub
- Markdown

## Equipo

| Nombre | Rol | GitHub |
|--------|-----|--------|
| Josue Diaz | Por definir | [@usuario](https://github.com/usuario) |
| Compañero/a 2 | Por definir | [@usuario](https://github.com/usuario) |
| Compañero/a 3 | Por definir | [@usuario](https://github.com/usuario) |

## Normas de trabajo

- Cada miembro trabaja con **su cuenta personal** de GitHub.
- Los cambios se hacen en ramas (`git checkout -b nombre-rama`) y se integran mediante *pull request*.
- **Nunca** se suben contraseñas, claves privadas ni ficheros `.env` (ver `.gitignore`).

## Licencia

Proyecto académico del IES El Caminàs. Uso educativo.
