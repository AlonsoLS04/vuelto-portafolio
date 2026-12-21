# Sprint 12 — Base segura y presupuesto por cuenta

> Versión pública y resumida. El detalle operativo del sprint se gestiona en el repositorio privado.

- **Fechas:** 2026-12-12 → 2026-12-20 (fecha de fin fijada: 2026-12-25)
- **Objetivo:** cerrar la seguridad y la verificación de la base, que registrar un movimiento no tenga sorpresas y que cada cuenta muestre en Inicio cómo va su presupuesto y sus topes.
- **Versión:** v1.7.0
- **Resultado:** ✅ Objetivo cumplido · 19 de 19 puntos, dentro de la capacidad de 20

## Regla del sprint
- Vuelto está en producción: una rama por historia, Pull Request con CI en verde, despliegue verificado y prueba del PO en el teléfono.
- **Capacidad de 20 puntos sin excepciones** (acción de la retrospectiva del Sprint 11).
- **Todo paso en producción se verifica con el estado real** (contar en la base, registros o prueba en el teléfono), nunca con una simulación.

## Historias completadas
| ID | Historia | Puntos | Incremento |
|----|----------|--------|------------|
| HU-SEG.7 | Secretos fuera del repositorio | 2 | Auditoría del código y del historial de web y bot, con un escáner y revisión manual: sin hallazgos |
| DT-22 | Simulación de la migración confiable | 1 | La simulación muestra la base antes y después y cuántos movimientos faltan o sobran; con la base como fuente, aplicar la migración queda bloqueado salvo que se fuerce |
| BUG-4 | Monto sin negativos | 1 | La casilla del monto no acepta signos ni notación científica y avisa si el monto no vale, en vez de descartarlo en silencio |
| BUG-5 | Vista previa tras una lectura fallida | 1 | Si la lectura de una foto falla y se escribe el gasto, la vista previa muestra lo escrito |
| HU-UX.1 | Botones del monto en el celular | 2 | Botones − / + propios que conservan decimales, repiten al mantener y no abren el teclado |
| HU-PRE.3 | Disponible por cuenta | 1 | Disponible, % usado y alerta verificados con pruebas en cualquier cuenta |
| HU-PRE.4 | Topes por mes y por cuenta | 3 | Cada cuenta tiene sus topes por categoría y por mes, con barras y alertas al 80 % y al 100 % |
| HU-14.6 | Mover un movimiento de cuenta | 2 | Desde el editor, sin borrar y volver a registrar; los totales y los cierres se recalculan |
| HU-14.8 | Tarjetas por cuenta en Inicio | 3 | La cuenta activa en grande y las demás en pequeño con lo usado y lo asignado; tocar cambia de cuenta |
| HU-PRE.17 | Cobros programados | 3 | Tarjeta "Programado" en Inicio con los gastos ya registrados para meses siguientes y etiqueta en *Movimientos* |

- **Tests:** la web pasó de 537 a 579 tests unitarios (más pruebas contra una base PostgreSQL real en la CI) y de 82 a 142 pruebas visuales automáticas, con datos ficticios.
- **Verificación real:** cada historia la probó el PO en el teléfono tras su despliegue; la verificación final revisó el registro de lecturas de IA y los registros del servidor, sin errores.

## Registro diario
| Fecha | Hecho | Siguiente |
|-------|-------|-----------|
| 2026-12-12 | Sprint 12 planificado: 10 historias, 19 puntos | Secretos |
| 2026-12-13 | Auditoría de secretos sin hallazgos; simulación de la migración con base antes y después | Verificarla en producción |
| 2026-12-14 | Simulación verificada contando en la base; se bloquea aplicar la migración con la base como fuente | Casilla del monto |
| 2026-12-15 | Monto sin negativos, vista previa tras una lectura fallida y botones del monto, en producción | Presupuesto por cuenta |
| 2026-12-18 | Disponible por cuenta verificado con pruebas | Topes |
| 2026-12-19 | Topes por mes y por cuenta y mover un movimiento de cuenta, en producción | Tarjetas por cuenta |
| 2026-12-20 | Tarjetas por cuenta (revertidas y rediseñadas), cobros programados, verificación final, Sprint Review y retrospectiva | Sprint 13 |

## Sprint Review (2026-12-20)
El PO aceptó las 10 historias. Todas cumplen la Definición de Hecho: cada una entró a producción por su Pull Request,
con CI en verde y verificación del PO en el teléfono. El sprint cerró 5 días antes de su fecha de fin, con el objetivo
cumplido.

- **Diseño revertido y rediseñado:** la primera versión de las tarjetas por cuenta llegó a producción y no convenció al
  PO al verla en el teléfono. Se revirtió el mismo día y se rediseñó con su referencia; el rediseño, aprobado con
  capturas antes del Pull Request, salió a la primera.

## Retrospectiva (2026-12-20)
- ✅ **Funcionó:** respetar la capacidad: 19 puntos sin cambios de alcance grandes y sin jornadas largas.
- ✅ **Funcionó:** verificar con el estado real: contar en la base destapó un riesgo en la migración, que se cerró en el mismo sprint.
- ✅ **Funcionó:** agrupar las historias que tocan la misma pantalla: salieron el mismo día sin conflictos.
- ⚠️ **No funcionó:** una historia visual llegó a producción sin que el PO validara el diseño y hubo que revertirla.
- ⚠️ **No funcionó:** un pendiente externo quedó marcado como bloqueo todo el sprint sin resolverse a tiempo.
- 🔁 **Acción para el Sprint 13 (decisión del PO):** toda historia que cambia lo que se ve se valida con capturas antes de abrir el Pull Request.
