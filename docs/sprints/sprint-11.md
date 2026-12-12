# Sprint 11 — Base de datos

> Versión pública y resumida. El detalle operativo del sprint se gestiona en el repositorio privado.

- **Fechas:** 2026-12-01 → 2026-12-11 (fecha de fin fijada: 2026-12-14)
- **Objetivo:** que Vuelto deje Google Sheets y pase a una base de datos propia sin perder nada (la hoja queda como respaldo diario), y crear las primeras cuentas adicionales sobre esa base.
- **Versión:** v1.6.0
- **Resultado:** ✅ Objetivo cumplido · 44 de 44 puntos (con una excepción de capacidad aprobada por el PO: la capacidad era de 20)

## Regla del sprint
- Vuelto está en producción: una rama por historia, Pull Request con CI en verde, despliegue verificado y prueba del PO en el teléfono (y en Telegram si toca el bot).
- **Orden obligatorio de la base:** crear → migrar → backups y restauración probados → recién entonces bot y web usan la base. La hoja queda intacta y recibe una copia diaria.
- **Cambio con vuelta atrás:** el paso de la hoja a la base se controla con una sola configuración por servicio; volver atrás es cambiarla y redesplegar.

## Historias completadas
| ID | Historia | Puntos | Incremento |
|----|----------|--------|------------|
| BUG-3 | Alerta del presupuesto de 0 % a 100 % | 1 | El control empieza en 0 % y el 50 % queda a la mitad |
| DT-20 | Cuota de IA agotada | 3 | Web y bot pasan de inmediato al modelo de respaldo y recuerdan la cuota agotada hasta que se reinicia |
| HU-SEG.2 | Base de datos con seguridad por fila | 8 | PostgreSQL sin acceso público, migraciones versionadas y reglas por tabla probadas con dos usuarios ficticios |
| HU-SEG.3 | Migración del histórico | 3 | Script repetible, de solo lectura sobre la hoja, con conciliación por mes y moneda |
| HU-SEG.6 | Backups y restauración | 5 | Backup diario con aviso si falla, copia diaria a la hoja y restauración probada en un entorno aparte |
| HU-SEG.4 | Bot y web sobre la base | 8 | Ambos canales leen y escriben en la base; corte en producción con plan de vuelta atrás escrito |
| HU-14.1 | Cuentas adicionales | 5 | Crear, editar, archivar o eliminar cuentas desde una hoja "Tus cuentas" |
| HU-14.2 | Cuenta activa | 5 | Se elige en la web y en Telegram; lo nuevo se registra en ella |
| HU-14.3 | Cuentas aisladas | 3 | Movimientos, saldos, recurrentes y reportes de cada cuenta por separado |
| HU-PRE.1 | Presupuesto por mes y por cuenta | 2 | Editable desde Inicio y Presupuesto, con validación |
| HU-PRE.16 | Movimientos desde los topes | 1 | Tocar una categoría en *Topes por categoría* abre sus movimientos del mes |

- **Tests:** la web pasó de 343 a 537 tests unitarios, más pruebas contra una base PostgreSQL real en la CI, y llegó a 82 pruebas visuales automáticas.
- **Verificación real:** el PO validó el corte y las cuentas de punta a punta en el teléfono y en Telegram; la verificación final revisó los servicios, los backups y el registro de lecturas de IA (sin errores de configuración).

## Registro diario
| Fecha | Hecho | Siguiente |
|-------|-------|-----------|
| 2026-12-01 | Sprint 11 planificado con excepción de capacidad; alerta de 0 % a 100 % en producción | Cuota de IA |
| 2026-12-03 | Cuota de IA en web y bot; base de datos creada con seguridad por fila; histórico migrado y conciliado | Backups |
| 2026-12-05 → 08 | Backup diario, copia a la hoja y restauración probada | Bot y web sobre la base |
| 2026-12-09 | Corte en producción: bot y web sobre la base; se suman al sprint las historias de cuentas (decisión del PO) | Cuentas |
| 2026-12-10 | Cuentas, cuenta activa, aislamiento y presupuesto por cuenta en producción, juntas en web y bot | Movimientos desde los topes |
| 2026-12-11 | Movimientos desde los topes en producción; verificación final; Sprint Review y retrospectiva | Sprint 12 |

## Sprint Review (2026-12-11)
El PO aceptó las 11 historias. Todas cumplen la Definición de Hecho: cada una entró a producción por su Pull Request,
con CI en verde y verificación del PO en el teléfono y, si tocaban el bot, en Telegram. El sprint cerró 3 días antes
de su fecha de fin, con el objetivo cumplido.

- **Incidente del corte (corregido el mismo día):** un paso de la migración final se dio por hecho al leer una
  simulación que siempre muestra el resultado como si ya se hubiera aplicado. Faltaron algunos movimientos recientes
  en la base; se detectó en el teléfono, se aplicó el paso y se verificó contando en la base. No se perdió nada.

## Retrospectiva (2026-12-11)
- ✅ **Funcionó:** el orden obligatorio de la base: ningún canal la usó sin backups y restauración probados, y el corte tuvo vuelta atrás.
- ✅ **Funcionó:** la regla del PO de no publicar nada a medias: las cuentas llegaron completas, en web y bot, y la prueba de punta a punta salió al primer intento.
- ✅ **Funcionó:** las mismas pruebas contra las dos fuentes de datos (hoja y base), en web y bot.
- ⚠️ **No funcionó:** se comprometió más del doble de la capacidad por cambios de alcance; salió, pero sin margen para imprevistos.
- ⚠️ **No funcionó:** dar por hecho un paso en producción con una simulación en vez de con el estado real.
- 🔁 **Acciones para el Sprint 12:** capacidad de 20 puntos sin excepciones; todo paso en producción se verifica leyendo el estado real (contar en la base, registros o prueba en el teléfono), nunca con una simulación.
