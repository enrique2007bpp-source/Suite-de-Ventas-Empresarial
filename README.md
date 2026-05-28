# FlowCRM — Suite de Ventas Empresarial

> CRM completo, analítica avanzada y automatizaciones sin código, todo en un único archivo HTML sin dependencias de instalación.

---

## ¿Qué es FlowCRM?

FlowCRM es una aplicación web de gestión de relaciones con clientes (CRM) construida íntegramente en un solo archivo `index.html`. No requiere servidor, base de datos externa ni proceso de build. Ábrelo en cualquier navegador moderno y funciona de inmediato, con persistencia de datos vía `localStorage` y soporte PWA para instalación en escritorio o móvil.

---

## Características principales

### CRM
- **Contactos** — Gestión completa de clientes y leads con historial de actividad, timeline de interacciones, emails y notas
- **Pipeline de ventas** — Vista Kanban con fases configurables (Lead → Propuesta → Negociación → Ganado/Perdido)
- **Tareas** — Seguimiento de tareas por contacto o deal, con fechas límite y prioridades
- **Automations** — Motor de automatizaciones con disparadores y acciones configurables (toggle on/off)

### Analytics
- **Dashboard** — Métricas clave, tendencias y actividad reciente en tiempo real
- **Forecasting** — Proyecciones de ventas y análisis predictivo del pipeline
- **Visualizaciones** — Gráficos interactivos con Chart.js (barras, líneas, donut)
- **Data Warehouse** — Tablas dinámicas con filtros, agrupaciones y formato condicional

### Productividad
- **Document Processor** — Editor de documentos con versiones, modo presentación y exportación
- **Hoja de cálculo integrada** — Celdas editables con fórmulas básicas y conector a gráficos
- **Paleta de comandos** — Acceso rápido a cualquier sección con `Ctrl+K` / `⌘K`
- **Centro de notificaciones** — Alertas y recordatorios en tiempo real
- **Asistente IA** — Chatbot flotante con respuestas contextuales sobre el negocio

### Sistema
- **Autenticación** — Login con roles (Admin, Manager, Viewer) y gestión de workspace
- **PWA** — Instalable en escritorio y móvil, con caché offline mediante Service Worker
- **Autosave** — Guardado automático en `localStorage` con exportación de backup
- **Diseño dark** — UI profesional con variables CSS, tipografías Syne + DM Sans y tokens de color coherentes
- **CSP configurada** — Cabeceras de seguridad incluidas en el propio HTML

---

## Stack tecnológico

| Tecnología | Uso |
|---|---|
| React 18 (CDN) | UI y gestión de estado |
| Babel Standalone | Transpilación JSX en el navegador |
| Chart.js 4 | Gráficos y visualizaciones |
| Google Fonts | Tipografías (Syne, DM Sans) |
| localStorage | Persistencia de datos |
| Service Worker | Caché offline (PWA) |

Sin Node.js. Sin npm. Sin build tools. Cero dependencias locales.

---

## Uso

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/flowcrm.git

# Abrir directamente en el navegador
open index.html
```

O simplemente descarga `index.html` y ábrelo. No necesitas nada más.

Para aprovechar el PWA y el Service Worker, sírvelo desde un servidor local:

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

---

## Capturas de pantalla

> Dashboard principal con métricas de ventas, pipeline Kanban y asistente IA flotante.

---

## Estructura del proyecto

```
flowcrm/
└── index.html      # Aplicación completa (React + estilos + lógica)
```

---

## Roadmap

- [ ] Sincronización con backend (REST API / Supabase)
- [ ] Exportación a PDF de reportes
- [ ] Integración con email real (SMTP / SendGrid)
- [ ] Modo multiusuario con backend compartido
- [ ] Temas de color personalizables

---

## Licencia

MIT — libre para uso personal y comercial.

---

*Desarrollado como proyecto de portfolio. Construido con React 18, Chart.js y CSS puro, sin ningún proceso de build.*
