# Organización del Proyecto y Recursos en Google Drive

Este documento define cómo se organiza **HydroStack** entre **GitHub** (código, contratos, Issues y Pull Requests) y **Google Drive** (recursos físicos, inventarios as-built, bitácoras de pruebas e informes ejecutivos).

> **Privacidad y seguridad:** La carpeta de Google Drive es privada para la cuenta propietaria y colaboradores autorizados. Nunca deben subirse a Drive ni a GitHub secretos en texto plano, tokens de Firebase, contraseñas WiFi, keystores (`.jks`) ni archivos `google-services.json` / `GoogleService-Info.plist`.

## 1. Regla de Separación: GitHub vs. Google Drive

| Plataforma | Rol Autorizado (Fuente de Verdad) |
| --- | --- |
| **GitHub (`ricardochinaski/HydroStack`)** | Código fuente Flutter, firmware Arduino/ESP, simulaciones Wokwi, reglas Firebase, workflows CI, arquitectura técnica, Issues, Milestones (`H0`–`H3`) y Pull Requests. |
| **Google Drive (`HydroStack`)** | Evidencia fotográfica y de video del prototipo físico, inventario *as-built*, hojas de cálculo de banco seguro E2E, datasheets de proveedores, bitácoras de cultivo e informes ejecutivos. |

## 2. Mapa de la Carpeta `HydroStack` en Google Drive

- **Carpeta raíz:** [HydroStack (Google Drive)](https://drive.google.com/drive/folders/1gyiXuV9BjPTDbovkERSH-trT3oR_kyUJ)
- **Índice principal:** [00 — Índice Maestro y Gobernanza — HydroStack](https://docs.google.com/document/d/1kCQuYmYKZbhHkljDGfULyzoypSdKG9atjuqG6hXEn5k/edit)

| Subcarpeta | Propósito y Recursos | Documentos Base / Vínculo GitHub |
| --- | --- | --- |
| [`01_Producto_y_Requisitos`](https://drive.google.com/drive/folders/1Oh0XOj3Zi_S1Q0mRj8QcQicmbPp8zS4V) | Alcance de producto, definición de niveles `BASIC` / `ECO` / `PRO`, historias de usuario y criterios de aceptación. | Epic `H0` (`#6`) |
| [`02_Hardware`](https://drive.google.com/drive/folders/19FNzqx26MRzaEjImLOJj4A-uR9TAUO9O) | Inventario físico real (*as-built*), BOM verificada, estructura PVC/hidráulica, fotos de componentes y datasheets mecánicos. | [Matriz As-Built, Hardware y Pruebas E2E](https://docs.google.com/spreadsheets/d/1HRskos3AmRjz_Se3RPIIh4z7xSub-NjV2twDOGXEhMM/edit) · Issue `#4` |
| [`03_Electronica_y_Control`](https://drive.google.com/drive/folders/1iP80RJU5P4zFRIqXu1sggddXPhZA2qf1) | Diagramas eléctricos reales (Mega 2560 + ESP8266 + ESP32-CAM), divisor UART `5 V → 3.3 V`, calibración ADC/pH y protecciones. | [`docs/hardware.md`](hardware.md) |
| [`04_Software`](https://drive.google.com/drive/folders/1_UePcEAxyegy07uEWCQAP5OV9CadqG3-) | Recursos visuales de apoyo, arquitectura móvil/cloud, notas de compilaciones de prueba y material de diseño UI/UX. | [`docs/architecture.md`](architecture.md) · [`docs/firebase.md`](firebase.md) |
| [`05_Cultivo_y_Pruebas`](https://drive.google.com/drive/folders/1g8KgtY7e-3yCsaArUgnS2nsaRIRhJsrP) | Ejecución de banco seguro E2E, curvas de pH/EC, parámetros agronómicos por especie y registros de cosecha/timelapse. | Acceso directo a [Matriz As-Built y Pruebas E2E](https://docs.google.com/spreadsheets/d/1HRskos3AmRjz_Se3RPIIh4z7xSub-NjV2twDOGXEhMM/edit) · Issue `#5` |
| [`06_Documentacion`](https://drive.google.com/drive/folders/1GvkT2-IX4lS1L6BgL8GPiSyWIVosoehT) | Informes de auditoría integral, reportes de avance, manuales operativos y actas de decisiones técnicas. | [Informe de Auditoría Integral (2026-12)](https://docs.google.com/document/d/1MXoSvwn98QC3w6RLFJvTNnENWq6ykdyTgHx9mtOaHJw/edit) · [`docs/audits/`](audits/) |

## 3. Taxonomía del Proyecto en GitHub

### Milestones

1. **`H0 — Base Segura, Reproducible y Verificable`:** Consolidar ownership Firebase, Command Protocol v2, gates mínimos de CI, inventario físico *as-built* y banco seguro E2E.
2. **`H1 — Telemetría Real y Flujos Core Mobile`:** Corregir serialización float UART en AVR, escala ADC/NTP, alertas por placeholders `0.0` y flujos de alta de plantas, sesión y actuadores en Flutter.
3. **`H2 — Provisioning, Cámara y Cumplimiento Nativo`:** Identidad única por torre sin `legacy_token`, hardening de ESP32-CAM, aislamiento dev/prod, configuración nativa iOS/Android y derechos de privacidad/cuenta.
4. **`H3 — Accesibilidad WCAG 2.1 AA, Optimización y Release V1`:** Contraste en Modo Oscuro/Claro, semántica para lectores de pantalla, localización completa, optimización de assets y suite de tests.

### Etiquetas (Labels)

- **Prioridad:** `P0` (bloqueante crítico), `P1` (alta prioridad E2E), `P2` (calidad/UX), `P3` (mejora incremental).
- **Área:** `area:firmware`, `area:mobile`, `area:firebase`, `area:hardware`, `area:ci`, `area:docs`, `area:a11y`.
- **Tipo transversal:** `epic`, `security`.
