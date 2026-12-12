# ERGOEXPRESS, C.A. — Portal Web Corporativo

Portal público corporativo y receptor de solicitudes de estudios técnicos de **ERGOEXPRESS, C.A.** (RIF: `J-50251246-2`), conectado de forma unidireccional con **ERGOEXPRESS CRM** mediante Google Apps Script (`WEB_SUBMIT_QUOTE`).

## Estructura

```text
ERGOEXPRESS-WEB/
├── index.html
├── vercel.json
└── assets/
    ├── logo.png
    ├── hero-industrial.jpg
    └── hygiene-fieldwork.jpg
```

## Integración con ERGOEXPRESS CRM

1. Las solicitudes enviadas desde la web se registran automáticamente en el CRM (`Contactos`, `Cotizaciones`, `Seguimiento` y `Agenda`) usando `WEB_SUBMIT_QUOTE` + `WEB_INTAKE_TOKEN`, sin exponer la `API_KEY` privada del CRM ni precios públicos.
2. En el backend (`apps-script/Code.gs` de `ERGOEXPRESS CRM`), ejecuta una sola vez `inicializarAlertasWebCRM('ERGO-WEB-2026-INTAKE-9C4E7A2B1D')` y publica una nueva versión del Web App.
