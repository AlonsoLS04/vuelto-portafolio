# Sprint 10 — Cierre del mes

> Versión pública y resumida. El detalle operativo del sprint se gestiona en el repositorio privado.

- **Fechas:** 2026-11-29 → 2026-12-01 (fecha de fin fijada: 2026-12-13)
- **Objetivo:** que al terminar noviembre la web guarde su cierre y lo muestre como una boleta, con un aviso discreto en el Inicio y la sugerencia de presupuesto para diciembre.
- **Versión:** v1.5.0
- **Resultado:** ✅ Objetivo cumplido · 13 de 13 puntos (dentro de la capacidad de 15)

## Regla del sprint
- Vuelto está en producción: una rama por historia, Pull Request con CI en verde, despliegue verificado y prueba del PO en el teléfono.
- Los cierres se guardan en una pestaña nueva de la hoja, sin tocar las existentes, con un plan de vuelta atrás escrito antes del primer despliegue.
- **Recorte acordado:** si algo crece, la sugerencia de presupuesto (HU-WRAP.3) es lo primero que sale. No se alarga la fecha de fin.
- **Referencias visuales obligatorias:** cada pantalla se compara con su imagen de referencia en una captura automática de 390 px antes de cerrar la tarea.

## Historias completadas
| ID | Historia | Puntos | Incremento |
|----|----------|--------|------------|
| HU-PRE.13 | Cierre del mes y "Mis cierres" | 5 | El cierre de cada mes se guarda solo al abrir la web y se recalcula si cambian sus movimientos, también desde el bot; "Mis cierres" lista una tarjeta por mes |
| HU-WRAP.1 | Boleta de cierre | 3 | Pantalla completa con lo gastado, lo que más pesó y el vuelto (o lo que faltó) del mes |
| HU-WRAP.2 | Aviso discreto en el Inicio | 2 | Una tarjeta avisa que la boleta está lista; no es una ventana emergente, se puede ocultar y desaparece sola |
| HU-WRAP.3 | Presupuesto sugerido para el mes siguiente | 3 | La boleta propone un presupuesto realista, explica por qué y permite aplicarlo o ajustarlo ahí mismo |

- **Decisión del PO en la planificación:** recalcular el cierre al abrir la web, en vez de solo al guardar desde la web, para cubrir las correcciones hechas desde el bot sin tocar el bot.
- **Tests:** la web pasó de 230 a 343 tests unitarios y llegó a 63 pruebas visuales automáticas.
- **Verificación real:** el PO revisó en el teléfono el cierre real de noviembre y corrigió un gasto desde el bot para confirmar que el cierre se recalculaba.

## Registro diario
| Fecha | Hecho | Siguiente |
|-------|-------|-----------|
| 2026-11-29 | Sprint 10 planificado; modelo de datos del cierre decidido de una vez; HU-PRE.13 y HU-WRAP.1 en producción | HU-WRAP.2 |
| 2026-11-30 | HU-WRAP.2 en producción; regla del presupuesto sugerido con sus pruebas | HU-WRAP.3 |
| 2026-12-01 | HU-WRAP.3 en producción y cierre real de noviembre verificado en el teléfono; Sprint Review y retrospectiva | Sprint 11 |

## Sprint Review (2026-12-01)
El PO aceptó las 4 historias. Todas cumplen la Definición de Hecho: cada una entró a producción por su Pull Request,
con CI en verde y verificación del PO con el cierre real de noviembre. El registro de lecturas de IA no mostró errores
de configuración. El sprint cerró 12 días antes de su fecha de fin, con el objetivo cumplido.

## Retrospectiva (2026-12-01)
- ✅ **Funcionó:** las imágenes de referencia comparadas con capturas automáticas: cada pantalla salió al primer intento.
- ✅ **Funcionó:** decidir el modelo de datos del cierre una sola vez, al inicio, para no cambiarlo durante el sprint.
- ✅ **Funcionó:** tener un plan de recorte escrito de antemano permitió comprometer una historia más sin poner en riesgo el objetivo.
- ⚠️ **No funcionó:** la capacidad se quedó corta por segundo sprint seguido respecto al ritmo real.
- ⚠️ **No funcionó:** el uso del proveedor de IA llegó a su límite a mitad del sprint y se detectó por los registros, no por una revisión planificada.
- 🔁 **Acciones para el Sprint 11:** capacidad de 20 puntos con sprints de 2 semanas (decisión del PO); revisar el uso del proveedor de IA al planificar.
