# Sprint 9 — Lectura confiable

> Versión pública y resumida. El detalle operativo del sprint se gestiona en el repositorio privado.

- **Fechas:** 2026-11-24 → 2026-11-29 (fecha de fin fijada: 2026-12-07)
- **Objetivo:** que la lectura de fotos sea confiable y que sus fallos no se escondan.
- **Versión:** v1.4.0
- **Resultado:** ✅ Objetivo cumplido · 13 de 13 puntos (12 comprometidos, dentro de la capacidad, más 1 por un cambio de alcance aprobado por el PO)

## Regla del sprint
- Vuelto está en producción: una rama por historia, Pull Request con CI en verde, despliegue verificado y prueba del PO en el teléfono.
- Antes de cambiar la configuración de un servicio, revisar el formato que espera **ese** servicio (bot y web no siempre coinciden).
- La historia de investigación (SP-5) va al final y es lo primero que sale si algo crece. No se alarga la fecha de fin.

## Historias completadas
| ID | Historia | Puntos | Incremento |
|----|----------|--------|------------|
| DT-14 | La web acepta la lista de modelos de IA en el mismo formato que el bot | 2 | La configuración de modelos es la misma en los dos servicios y la web avisa al arrancar si un modelo no existe |
| DT-15 | El registro de lecturas de IA distingue un error de configuración de un reintento normal | 2 | Un error de configuración ya no queda oculto como "ok tras reintento" (web y bot) |
| HU-13.7 | Resaltar una fecha leída que no es razonable | 3 | Si la fecha de la foto es futura o tiene más de 30 días, la confirmación la resalta y ofrece "Usar hoy" (web y bot) |
| DT-16 | Aviso claro si falta la clave de la IA | 1 | La web lo avisa al arrancar y no ofrece "Reintentar" cuando reintentar no puede funcionar |
| DT-12 | La web reintenta ante errores de red | 1 | Igual que el bot: reintento con espera creciente en vez de saltar al modelo de respaldo |
| BUG-2 | El bot lee montos con el símbolo antiguo `S/.` | 1 | `S/.18.90` se lee como 18.90 |
| SP-5 | Spike: base de datos que reemplazará a Google Sheets | 3 | Comparación de 5 opciones, esquema con separación por usuario y decisión: PostgreSQL ([ADR-014](../decisiones/ADR-014-postgresql-reemplaza-a-sheets.md)) |

- **Cambio de alcance aprobado por el PO:** DT-16 entró a mitad del sprint, después de verse en una prueba local.
- **Decisiones del PO en SP-5:** el análisis en Power BI queda fuera del alcance (el PO lo hace por su cuenta);
  los datos de futuros usuarios quedan solo en la plataforma de la base, sin copias externas; los del dueño se copian
  además a su hoja como respaldo legible.
- **Tests:** la web pasó de 171 a 230 tests unitarios; el bot llegó a 181 tests con pytest.

## Registro diario
| Fecha | Hecho | Siguiente |
|-------|-------|-----------|
| 2026-11-24 | Sprint 9 planificado con fecha de fin y compromiso dentro de la capacidad | DT-14 |
| 2026-11-26 | DT-14 en producción | DT-15 |
| 2026-11-28 | DT-15, HU-13.7, DT-16, DT-12 y BUG-2 en producción, cada una verificada en el teléfono o en Telegram; informe y esquema de SP-5 aprobados | Sprint Review |
| 2026-11-29 | Sprint Review y retrospectiva | Sprint 10 |

## Sprint Review (2026-11-29)
El PO aceptó las 7 historias. Todas cumplen la Definición de Hecho: cada una entró a producción por su Pull Request,
con CI en verde y verificación del PO. La revisión del registro de lecturas de IA (acción del Sprint 8) no mostró
errores de configuración; en los registros del bot apareció ruido de cortes de red pasajeros, que pasó al backlog.

## Retrospectiva (2026-11-29)
- ✅ **Funcionó:** planificar con fecha de fin y compromiso dentro de la capacidad. El sprint terminó antes de la fecha sin recortar nada.
- ✅ **Funcionó:** ningún trabajo "de pasada": cada hallazgo se registró y lo decidió el PO antes de tocarlo.
- ⚠️ **No funcionó:** la lectura existe en el bot y en la web; cada historia que tocó un lado destapó el mismo problema en el otro, tarde.
- ⚠️ **No funcionó:** el bot se probó con simulación local y en Telegram recién en producción.
- ⚠️ **No funcionó:** la capacidad se quedó corta respecto al ritmo real.
- 🔁 **Acciones para el Sprint 10:** capacidad de 15 puntos; al planificar, revisar si el otro lado (bot o web) tiene el mismo problema; validar cada cambio del bot en Telegram en producción justo después del despliegue, con la vuelta atrás preparada (decisión del PO).
