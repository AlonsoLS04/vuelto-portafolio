# ADR-014: PostgreSQL como fuente de datos (reemplaza a ADR-002)

- **Fecha:** 2026-11-28 · **Estado:** Aceptada · **Sprint:** 9 (spike SP-5) · se implementa en una épica posterior

## Contexto
Vuelto pasará a tener varios usuarios en la web, cada uno viendo solo lo suyo. Google Sheets no permite separar datos
por usuario de forma segura, no tiene transacciones y depende de las cuotas de su API. [ADR-002](ADR-002-google-sheets-como-fuente-unica.md)
ya anticipaba una base de datos cuando hubiera necesidad. El spike comparó cinco opciones por costo, backups y esfuerzo de migración.

## Decisión
1. **PostgreSQL en la misma plataforma donde ya corren el bot y la web**, conectado por su red privada, sin exponerse a internet.
2. **Toda tabla con datos de una persona lleva `user_id`**, y los movimientos llevan además la **cuenta** (finanzas
   separadas dentro de un mismo usuario). La API siempre filtra por el usuario de la sesión, nunca por uno que mande el navegador.
3. **Seis tablas:** usuarios, cuentas, movimientos, categorías, configuración y registro de lecturas de IA (la única
   sin `user_id`, porque solo guarda métricas técnicas).
4. **Backups (decisión del PO):** los datos de todos los usuarios quedan solo en la plataforma de la base, con sus
   backups automáticos; no hay copias externas. Los movimientos del dueño se copian además a su hoja, como respaldo legible.
5. **Power BI queda fuera de alcance:** el dueño descarga los datos por su cuenta.

## Migración
Por pasos y con vuelta atrás: crear la base vacía → backups activos y una restauración probada → copiar el histórico
de la hoja (que queda intacta) comparando cantidad y suma por mes → recién entonces bot y web pasan a la base.
Hasta ese último paso la hoja sigue siendo la fuente de datos.

## Alternativas consideradas
- **Servicios de base de datos con plan gratuito** — descartados por ahora: pausa por inactividad o restauración muy corta.
- **SQLite** — descartada: bot y web no pueden compartir el mismo archivo.
- **Seguir en Sheets** — descartada: no hay forma segura de separar usuarios.
- **Copia de la base fuera de la plataforma** — descartada por el PO: los datos de otros usuarios no salen de la plataforma.

## Consecuencias
- ✅ Separación real por usuario y borrado de cuenta simple (en cascada).
- ✅ Un solo proveedor; la hoja sigue existiendo como respaldo legible de los datos del dueño.
- ⚠️ Riesgo aceptado por el PO: sin copia externa, una pérdida en la plataforma afectaría los datos de otros usuarios;
  se mitiga probando la restauración antes de migrar y protegiendo el almacenamiento de la base.
- ⚠️ Bot y web cambian su capa de datos: es el paso con riesgo y tiene vuelta atrás.
