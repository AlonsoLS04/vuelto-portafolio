# Vuelto — caso de estudio de producto

**Asistente de finanzas personales que registra gastos a partir de la foto del comprobante.**
Bot de Telegram + app web instalable en iPhone, sobre una misma hoja de Google Sheets conectada a Power BI.

> 🔒 **El código fuente es privado**: Vuelto es una herramienta que uso a diario con mis datos financieros reales.
> Este repositorio documenta **cómo se gestionó el producto**: visión, backlog, sprints, decisiones técnicas y arquitectura.
> Puedo mostrar el código en una entrevista compartiendo pantalla.

<p align="center">
  <img src="capturas/web-inicio.png" width="250" alt="Inicio de la app web: gasto del mes, presupuesto y barras por categoría">
  <img src="capturas/web-foto.png" width="250" alt="Registro por foto: la IA lee una boleta y propone el gasto">
  <img src="capturas/web-presupuesto.png" width="250" alt="Presupuesto mensual y topes por categoría">
</p>
<p align="center"><sub>Capturas con datos ficticios.</sub></p>

---

## Mi rol
**Product Owner.** Definí la visión, escribí y prioricé el backlog, acepté cada incremento y tomé las decisiones de producto.
El desarrollo lo hice con asistencia de IA (Claude) actuando como equipo de desarrollo, bajo un flujo de trabajo
propio: una tarea por iteración, Definición de Hecho y registro de decisiones técnicas.

## El problema
Anotar gastos a mano es la razón principal por la que se abandona el control de finanzas personales. Las apps
que lo automatizan suelen pedir acceso al banco. En Perú, además, los pagos se reparten entre POS, Yape, Plin y transferencias,
cada uno con un comprobante distinto.

## La solución
Tomar foto → confirmar. Un modelo de visión lee monto, comercio, fecha, categoría y medio de pago de cualquier comprobante
peruano; el usuario confirma o corrige antes de guardar; los datos quedan tipados en Google Sheets, listos para Power BI.

| Bot de Telegram | App web |
|-----------------|---------|
| Foto o texto (`12.50 taxi`) → tarjeta de confirmación con botones | Inicio con total por semana/mes/año y barras por categoría |
| Correcciones por texto (`monto 35.50`, `fecha 23/10`) | Registro por foto, texto o voz; edición y división de movimientos |
| `/resumen`, `/ultimos`, `/deshacer`, `/hoja` | Presupuestos, topes con alertas al 80 %/100 %, recurrentes |
| Privado por lista de usuarios | Login con contraseña; se instala en el iPhone |

## Cómo se construyó: Scrum
| Sprint | Fechas | Objetivo | Versión |
|--------|--------|----------|---------|
| [1](docs/sprints/sprint-01.md) | 24 oct 2026 | MVP: registrar un gasto desde una foto en Telegram | v0.1.0 |
| [2](docs/sprints/sprint-02.md) | 25 oct 2026 | Vuelto disponible 24/7 en la nube | v0.2.0 |
| [3](docs/sprints/sprint-03.md) | 6–7 nov 2026 | App web conectada a la misma hoja | v0.3.0 |
| [4](docs/sprints/sprint-04.md) | 7 nov 2026 | Ingresos en la web | v0.4.0 |
| [5](docs/sprints/sprint-05.md) | 8–11 nov 2026 | Profesionalización: seguridad, tests, CI | v1.0.0 |
| [6](docs/sprints/sprint-06.md) | 12–15 nov 2026 | Lectura de vouchers resiliente | v1.1.0 |
| [7](docs/sprints/sprint-07.md) | 15–20 nov 2026 | Información de IA en las tarjetas | v1.2.0 |
| [8](docs/sprints/sprint-08.md) | 21–23 nov 2026 | Identidad visual | v1.3.0 |
| [9](docs/sprints/sprint-09.md) | 24–29 nov 2026 | Lectura confiable | v1.4.0 |
| [10](docs/sprints/sprint-10.md) | 29 nov – 1 dic 2026 | Cierre del mes | v1.5.0 |
| [11](docs/sprints/sprint-11.md) | 1–11 dic 2026 | Base de datos | v1.6.0 |
| [12](docs/sprints/sprint-12.md) | 12–20 dic 2026 | Base segura y presupuesto por cuenta | v1.7.0 |

- 📋 [Product Backlog](docs/product_backlog.md) — visión, épicas, historias de usuario con criterios de aceptación y deuda técnica
- 🔁 [Historial de sprints](docs/sprints/) — objetivo, incremento, evidencia y retrospectiva de cada sprint
- 🧭 [Decisiones técnicas (ADR)](docs/decisiones/) — por qué Telegram, Google Sheets, Gemini, Railway, web en vez de app nativa
- ✅ [Definición de Hecho](docs/definicion_de_hecho.md) · 📝 [CHANGELOG](CHANGELOG.md)

> Los Sprints 1–4 se hicieron en iteraciones cortas y se documentaron en formato Scrum de forma retroactiva, a partir del
> código y del historial de cambios. Desde el Sprint 5 el producto se planifica y ejecuta con Scrum desde el inicio.

## Arquitectura
```mermaid
flowchart LR
    T[Telegram] --> B["Bot · Python"]
    W[iPhone / navegador] --> S["Web · React + Express"]
    B --> V{{IA de visión}}
    S --> V
    B <--> G[(Google Sheets)]
    S <--> G
    G --> P[Power BI]
```
**Stack:** Python 3.12 · python-telegram-bot · React 19 · Vite · Tailwind CSS · Express · Google Sheets API · Gemini API · Docker · Railway · Power BI
Detalle en [`docs/arquitectura.md`](docs/arquitectura.md).

## Decisiones de producto destacadas
- **Telegram antes que una app propia**: validar la lectura de comprobantes en un día, sin construir cámara ni instalación ([ADR-001](docs/decisiones/ADR-001-telegram-como-canal.md)).
- **Google Sheets como única fuente de datos**: costo cero, edición manual y conector directo a Power BI ([ADR-002](docs/decisiones/ADR-002-google-sheets-como-fuente-unica.md)). Con varios usuarios en camino, será reemplazada por PostgreSQL con separación por usuario ([ADR-014](docs/decisiones/ADR-014-postgresql-reemplaza-a-sheets.md)).
- **El usuario siempre confirma**: un error de la IA nunca llega a los datos sin revisión ([ADR-003](docs/decisiones/ADR-003-extractor-gemini-con-alternativa-claude.md)).

## Próximos pasos
- Tests automatizados y CI · Spike: registro automático de pagos por Yape · Dashboard de Power BI en modelo estrella

---
**Alonso** — Product Owner · [GitHub](https://github.com/AlonsoLS04)
