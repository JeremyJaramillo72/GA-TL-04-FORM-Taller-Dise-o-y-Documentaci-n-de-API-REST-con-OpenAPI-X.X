# GA-TL-04 — Taller de diseño y documentación del API REST con OpenAPI 3.0

Proyecto Fin de Curso (**Bolsa de Empleos para Graduados UTEQ**), asignatura **Aplicaciones Distribuidas (`ISR-701`)**, Universidad Técnica Estatal de Quevedo (UTEQ), SPA 2026–2027.

Actividad formativa preparatoria para la **Práctica Experimental de la Unidad 2 (`PE-U2` / `GA-SUM-03`)** y para la **Entrega 2 del Proyecto Fin de Curso (`TA-PFC-E2`)**.

## Microservicio documentado
Se especifica el contrato **OpenAPI 3.0.3** de la fachada REST pública (expuesta vía **Kong API Gateway** bajo `/api/v1`) correspondiente al microservicio central **Servicio de Ofertas y Validación**, definido en el diagrama de componentes C4 Nivel 3 (`GA-TL-02`) y en los registros `ADR-001`, `ADR-003` y `ADR-005`.

## Integrantes y roles del equipo
| Integrante | Rol en el proyecto | Usuario GitHub |
| :--- | :--- | :--- |
| Luis Jeremy Jaramillo Acosta | Arquitecto | `@JeremyJaramillo72` |
| Kenny Isaías España Vera | Líder de Desarrollo | `@kespanav` |
| Heiner Ariel Zambrano Ronquillo | Responsable de Calidad | `@Heiner-ZZZ` |
| Luis Alberto Paca Pilataza | Responsable de Documentación | `@Luis-paca` |

## Estructura del repositorio
```text
├── docs/
│   ├── api/
│   │   ├── openapi.yaml                                 # Contrato OpenAPI 3.0.3 validado en Swagger Editor
│   │   ├── bolsa_uteq_ofertas.postman_collection.json   # Colección Postman v2.1 ({{baseUrl}} y {{token}})
│   │   └── bolsa_uteq.postman_environment.json          # Entorno exportado de Postman (baseUrl y token)
│   ├── evidencias/
│   │   └── validacion_swagger_editor.png                # Captura de validación sin errores con fecha y hora
│   ├── main.tex                                         # Documento justificativo en LaTeX (1–2 páginas)
│   ├── main.pdf                                         # Documento justificativo compilado
│   ├── hoja_sga.tex                                     # Fuente LaTeX de la hoja única para el SGA
│   └── hoja_sga.pdf                                     # Hoja única PDF (1 página) para entrega en el SGA
└── README.md
```

## Validación del contrato OpenAPI
1. Abrir [Swagger Editor](https://editor.swagger.io/).
2. Importar `docs/api/openapi.yaml` (*File → Import file*).
3. Verificar cero errores de esquema y estructura REST (`/api/v1/ofertas`, `/api/v1/ofertas/{ofertaId}`, `/api/v1/ofertas/{ofertaId}/revisiones`).

## Uso de la colección de Postman
1. Importar `docs/api/bolsa_uteq_ofertas.postman_collection.json` en Postman.
2. Configurar las variables `baseUrl` (por defecto `http://localhost:8000`) y `token` (JWT Bearer para rutas protegidas).
