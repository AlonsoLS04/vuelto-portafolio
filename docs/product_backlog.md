# Product Backlog — Vuelto

**Product Owner:** Alonso
**Producto:** Vuelto (bot de Telegram + app web)
**Última actualización:** 2026-11-23

> **Nota de proceso.** Los Sprints 1 a 4 se desarrollaron en iteraciones cortas con asistencia de IA
> y se documentaron en formato Scrum de forma **retroactiva** el 2026-11-07, a partir del código, el
> historial de git y las fechas de los archivos. Desde el Sprint 5 el proyecto se gestiona con Scrum
> desde la planificación. Ver [`docs/sprints/`](sprints/).

## Visión
Para mí, que quiero saber en qué se va mi dinero sin perder tiempo anotando, **Vuelto** es un asistente de
finanzas personales que registra cada gasto o ingreso a partir de la foto del comprobante o de una frase corta.
A diferencia de las apps de presupuesto tradicionales, no exige conectar el banco ni escribir formularios,
y deja los datos en una hoja estructurada lista para analizar en Power BI.

**Fuera de alcance (por ahora):** múltiples usuarios, conexión con bancos, publicación en tiendas de apps.

## Convenciones
- ID: `HU-<épica>.<n>` · Spike: `SP-<n>` · Deuda técnica: `DT-<n>`
- Prioridad MoSCoW: **M**ust · **S**hould · **C**ould · **W**on't (por ahora)
- Puntos (solo en historias pendientes): 1, 2, 3, 5, 8
- Estado: Pendiente · En sprint N · Hecha (Sprint N)
- Desde el 2026-11-08 también se usan IDs por sigla de épica (`HU-IA`, `HU-ING`, `HU-PRE`) y `BUG-n` para bugs, tal como los define el PO.
- Seguimiento en un tablero privado de GitHub Projects. En este repositorio solo se publica el issue de HU-9.5 (#1).

---

# ✅ Completado

## Épica 1 — Captura de comprobantes por foto (bot)
> Registrar un movimiento solo enviando una foto.

| ID | Historia | Sprint |
|----|----------|--------|
| HU-1.1 | Como usuario, quiero enviar al bot la foto o captura de un voucher, boleta, Yape o Plin, para no registrar el gasto a mano. | 1 |
| HU-1.2 | Como usuario, quiero que el bot lea monto, moneda, comercio, fecha, hora, categoría y medio de pago, para que el registro sea automático. | 1 |
| HU-1.3 | Como usuario, quiero ver una tarjeta de confirmación con botones Guardar / Categoría / Descartar, para revisar antes de guardar. | 1 |
| HU-1.4 | Como usuario, quiero elegir entre Gemini (gratuito) o Claude como lector de imágenes, para controlar el costo. | 1 |
| HU-1.5 | Como usuario, quiero que una imagen que no es comprobante se rechace con un mensaje claro, para no guardar basura. | 1 |

**Criterios de aceptación de referencia (HU-1.2):**
- Dado un voucher con subtotal, IGV y total, cuando lo envío, entonces el monto registrado es el **total**.
- Dada una fecha impresa como `24/10/26`, cuando se lee, entonces se guarda como `2026-10-24`.
- Dado un voucher con número de tarjeta, cuando se lee, entonces el medio de pago **no** incluye dígitos de la tarjeta.

## Épica 2 — Registro y corrección por texto (bot)
| ID | Historia | Sprint |
|----|----------|--------|
| HU-2.1 | Como usuario, quiero registrar con texto rápido (`12.50 taxi`, `+3000 sueldo`, `us$ 10 steam`), para cuando no tengo comprobante. | 1 |
| HU-2.2 | Como usuario, quiero corregir un borrador escribiendo `monto 35.50`, `comercio Tambo`, `fecha 23/10`, `hora`, `medio` o `nota`, para arreglar errores de lectura. | 1 |
| HU-2.3 | Como usuario, quiero cambiar un borrador entre gasto e ingreso y entre soles y dólares, para registrar bien cualquier movimiento. | 1 |
| HU-2.4 | Como usuario, quiero que el texto que acompaña la foto se guarde como nota, para dar contexto al gasto. | 1 |

## Épica 3 — Consultas desde Telegram
| ID | Historia | Sprint |
|----|----------|--------|
| HU-3.1 | Como usuario, quiero `/resumen` (y `/resumen 09`) con gastos, ingresos y balance por categoría, para saber cómo voy en el mes. | 1 |
| HU-3.2 | Como usuario, quiero `/ultimos` para ver mis 5 últimos registros. | 1 |
| HU-3.3 | Como usuario, quiero `/deshacer` para borrar lo último que guardé. | 1 |
| HU-3.4 | Como usuario, quiero `/hoja` para abrir mi Google Sheets desde el chat. | 1 |

## Épica 4 — Almacenamiento y análisis
| ID | Historia | Sprint |
|----|----------|--------|
| HU-4.1 | Como usuario, quiero que cada movimiento se guarde como fila en la pestaña **Movimientos** de Google Sheets, con fecha y monto tipados, para analizarlo sin limpiar datos. | 1 |
| HU-4.2 | Como analista, quiero conectar la hoja a Power BI con medidas de Gastos, Ingresos y Balance, para construir mi dashboard. | 1 |
| HU-4.3 | Como usuario, quiero que bot y web compartan la misma hoja, para tener una sola fuente de verdad. | 3 |

## Épica 5 — Operación 24/7
| ID | Historia | Sprint |
|----|----------|--------|
| HU-5.1 | Como usuario, quiero que el bot funcione aunque mi laptop esté apagada, para registrar gastos en cualquier momento. | 2 |
| HU-5.2 | Como desarrollador, quiero el bot empaquetado en Docker con un `Procfile`, para desplegarlo en Railway. | 2 |
| HU-5.3 | Como desarrollador, quiero un script de instalación como servicio en una VM Linux, para tener una alternativa de despliegue. | 2 |
| HU-5.4 | Como usuario, quiero la app web desplegada en Railway junto al bot, compartiendo sus variables de entorno. | 3 |

## Épica 6 — App web: registro y consulta
| ID | Historia | Sprint |
|----|----------|--------|
| HU-6.1 | Como usuario, quiero un inicio con el total gastado del periodo (semana/mes/año) y barras por categoría, para ver mi situación de un vistazo. | 3 |
| HU-6.2 | Como usuario, quiero una lista de movimientos con búsqueda y filtros, para encontrar un gasto. | 3 |
| HU-6.3 | Como usuario, quiero registrar escribiendo o dictando varios gastos en una frase, para registrar en segundos. | 3 |
| HU-6.4 | Como usuario, quiero tomar o subir la foto de un voucher desde la web y confirmar antes de guardar, igual que en el bot. | 3 |
| HU-6.5 | Como usuario, quiero editar, recategorizar, dividir o borrar un movimiento, para corregir lo que la IA infirió. | 3 |
| HU-6.6 | Como usuario de iPhone, quiero agregar la web a mi pantalla de inicio con su ícono, para usarla como una app. | 3 |
| HU-6.7 | Como usuario, quiero un rediseño del inicio y una guía de estilos consistente, para que la app sea agradable de usar. | 3 |
| HU-6.8 | Como usuario, quiero ver, registrar y editar **ingresos** en la web (sueldo, freelance, otros), no solo gastos. | 4 |

## Épica 7 — Presupuestos, recurrentes y alertas (web)
| ID | Historia | Sprint |
|----|----------|--------|
| HU-7.1 | Como usuario, quiero un presupuesto mensual y topes por categoría con lo que me queda por día, para controlar mi gasto. | 3 |
| HU-7.2 | Como usuario, quiero un aviso cuando una categoría pasa el 80 % o el 100 % de su tope. | 3 |
| HU-7.3 | Como usuario, quiero registrar gastos recurrentes (suscripciones) que se publiquen solos al vencer. | 3 |
| HU-7.4 | Como usuario, quiero que presupuestos, recurrentes y reglas aprendidas se guarden en la hoja (pestaña **WebConfig**), para verlos igual en laptop y celular. | 3 |
| HU-7.5 | Como usuario, quiero que el presupuesto cuente solo gastos aunque la web muestre ingresos. | 4 |

## Épica 8 — Seguridad y privacidad
| ID | Historia | Sprint |
|----|----------|--------|
| HU-8.1 | Como usuario, quiero que solo mi ID de Telegram pueda usar el bot, para que nadie más vea o escriba mis datos. | 1 |
| HU-8.2 | Como usuario, quiero que la web pida contraseña, bloquee temporalmente los intentos fallidos repetidos y mantenga la sesión iniciada. | 3 |
| HU-8.3 | Como usuario, quiero que la credencial de Google viva solo en el servidor y nunca llegue al navegador. | 3 |

## Épica 9 — Profesionalización
| ID | Historia | Sprint |
|----|----------|--------|
| HU-9.1 | Como PO, quiero el proyecto documentado con Scrum (backlog, sprints, ADR, DoD), para gestionarlo y mostrarlo en mi portafolio. | 5 |
| HU-9.2 | Como desarrollador, quiero la carpeta local del bot enlazada con su repositorio privado, para trabajar con commits y ramas en lugar de subir archivos por la web. | 5 |
| HU-9.3 | Como PO, quiero corregir los hallazgos de la auditoría, para mantener el código limpio y seguro. | 5 |
| HU-9.4 | Como desarrollador, quiero tests de las funciones puras (parsers, presupuesto, recurrentes, `parse_amount`, `parse_date`) y CI en GitHub Actions. | 5 |
| HU-9.5 ([#1](https://github.com/AlonsoLS04/vuelto-portafolio/issues/1)) | Como PO, quiero un repositorio público de caso de estudio (sin código) con capturas de datos ficticios, para mostrar el producto manteniendo el código privado. | 5 |

## Épica 13 — Lectura de vouchers resiliente
| ID | Historia | Sprint |
|----|----------|--------|
| HU-13.1 | Como usuario, quiero que si la IA está saturada el sistema reintente solo (web y bot), para no tener que volver a enviar el voucher. | 6 |
| HU-13.2 | Como usuario de la web, quiero ver un mensaje claro y un botón "Reintentar" si la lectura falla, para no ver códigos técnicos. | 6 |
| HU-13.3 | Como usuario del bot, quiero que el bot me avise que está leyendo y, si falla, me responda con un mensaje claro y un botón "Reintentar". | 6 |
| HU-13.5 | Como usuario, quiero que la imagen se comprima antes de enviarse a la IA, para que la lectura sea más rápida y falle menos. | 6 |
| HU-13.4 | Como Product Owner, quiero que cada fallo de la IA quede registrado, para medir con qué frecuencia pasa. | 6 |

| HU-13.7 | Como usuario, quiero que si la fecha leída de una foto es futura o de hace más de 30 días, la confirmación la resalte y me proponga la de hoy (web y bot). | 9 |

- **HU-13.6** (proveedor de IA de respaldo de otra empresa): **descartada (W)** por el PO el 2026-11-15. Vuelto usa un solo proveedor (Gemini) con un modelo de respaldo (HU-13.1). Ver [ADR-003](decisiones/ADR-003-extractor-gemini-con-alternativa-claude.md).

## Épica IA — Información de IA en las tarjetas
| ID | Historia | Sprint |
|----|----------|--------|
| HU-IA.3 | Como dueño del producto, quiero que los datos de IA (método de registro y fuente de la categoría) se guarden aunque no se muestren, para usarlos en una vista de administrador y en el BI. | 7 |
| HU-IA.1 | Como usuario, quiero que la tarjeta de vista previa no muestre "IA xx%", para ver solo tipo, categoría, fecha y monto. | 7 |
| HU-IA.2 | Como usuario, quiero que el detalle del movimiento no muestre la línea "IA: …", para que se vea limpio. | 7 |

- **Sin confianza:** HU-IA.3 iba a guardar también la confianza de la IA, pero el modelo no la devuelve y el valor que se mostraba era fijo. Decisión del PO (2026-11-20): no se guardan datos inventados.
- **BUG-1** (coherencia entre tipo, categoría y color del monto): **descartada** por el PO el 2026-11-20. El usuario ya puede cambiar entre Gasto e Ingreso en la web y en Telegram, y la IA nunca guarda una categoría que no corresponda al tipo.

## Sprint 9 — Lectura confiable
| ID | Historia | Sprint |
|----|----------|--------|
| SP-5 | Spike: elegir la base de datos que reemplazará a Google Sheets y proponer un esquema con separación por usuario. Resultado: PostgreSQL ([ADR-014](decisiones/ADR-014-postgresql-reemplaza-a-sheets.md)). | 9 |
| BUG-2 | El bot no leía montos escritos con el símbolo antiguo `S/.`. | 9 |

- Las demás historias del sprint (DT-12, DT-14, DT-15 y DT-16) son deuda técnica: ver el resumen al final.

## Épica WRAP — Cierre del mes (Sprint 10)
> El cierre de cada mes se presenta como una **boleta impresa** cuyo total final se llama **VUELTO**. Nada se abre solo:
> un aviso discreto invita a verla cuando el usuario quiera.

| ID | Historia | Sprint |
|----|----------|--------|
| HU-PRE.13 | Como usuario, quiero que al terminar cada mes se guarde su cierre y verlo en "Mis cierres", para saber cómo me fue cada mes. | 10 |
| HU-WRAP.1 | Como usuario, quiero ver el cierre de cada mes como una boleta (gastado, lo que más pesó, mi presupuesto y mi vuelto), para entender mi mes de un vistazo y sin estrés. | 10 |
| HU-WRAP.2 | Como usuario, quiero un aviso discreto arriba del Inicio cuando mi boleta está lista, para verla cuando yo quiera sin que me interrumpa. | 10 |
| HU-WRAP.3 | Como usuario, quiero que la boleta me sugiera el presupuesto del mes siguiente y me deje aplicarlo o ajustarlo ahí mismo, para planificar de forma realista. | 10 |

- **Decisión del PO:** el cierre se recalcula al abrir la web si cambiaron los movimientos de ese mes, así cubre también las correcciones hechas desde el bot.
- Pendientes de esta épica: topes por categoría sugeridos con la misma regla y una boleta del año.

## Sprint 11 — Base de datos y primeras cuentas
> Vuelto deja Google Sheets y pasa a una base de datos propia sin perder nada; la hoja queda como respaldo diario. Sobre
> esa base nacen las cuentas: llevar por separado las finanzas de otras personas.

| ID | Historia | Sprint |
|----|----------|--------|
| HU-SEG.2 | Crear la base de datos con seguridad por fila en todas las tablas, para que ningún usuario vea ni cambie datos de otro. | 11 |
| HU-SEG.3 | Migrar el histórico de Google Sheets sin perder movimientos, con conciliación por mes y moneda. | 11 |
| HU-SEG.6 | Backups diarios con aviso si fallan, restauración probada y copia diaria a la hoja. | 11 |
| HU-SEG.4 | El bot y la web leen y escriben en la base, con vuelta atrás a la hoja cambiando una sola configuración. | 11 |
| HU-14.1 | Como usuario, quiero crear, editar y eliminar cuentas adicionales (o archivarlas si tienen movimientos). | 11 |
| HU-14.2 | Como usuario, quiero escoger la cuenta activa en la web y en Telegram. | 11 |
| HU-14.3 | Como usuario, quiero que los movimientos, saldos y reportes de cada cuenta estén aislados. | 11 |
| HU-PRE.1 | Como usuario, quiero un presupuesto mensual fijo y editable por mes (y por cuenta). | 11 |
| HU-PRE.16 | Como usuario, quiero tocar una categoría en *Topes por categoría* y ver sus movimientos del mes. | 11 |
| BUG-3 | El control de la alerta del presupuesto empezaba en 50 % en vez de 0 %. | 11 |

- **Orden obligatorio:** ningún canal usó la base hasta tener backups y restauración probados.
- **Decisión del PO:** nada de cuentas se publica a medias; las cuatro historias de cuentas llegaron juntas a producción, en web y bot.
- DT-20 (cuota de IA agotada → respaldo inmediato) es deuda técnica: ver el resumen al final.

## Sprint 12 — Base segura y presupuesto por cuenta
> Se cierra la seguridad de la base, registrar un movimiento deja de tener sorpresas y cada cuenta muestra en Inicio
> cómo va su presupuesto y sus topes.

| ID | Historia | Sprint |
|----|----------|--------|
| HU-SEG.7 | Como dueño del producto, quiero que los tokens y claves vivan solo en la configuración del servidor y nunca en el repositorio. | 12 |
| HU-PRE.3 | Como usuario, quiero ver "Disponible de tu presupuesto" en tiempo real en cada cuenta, en alerta si me paso. | 12 |
| HU-PRE.4 | Como usuario, quiero asignar un tope a cada categoría de gasto, guardado por mes y por cuenta. | 12 |
| HU-14.6 | Como usuario, quiero mover un movimiento registrado por error a otra cuenta, sin borrarlo y volver a registrarlo. | 12 |
| HU-14.8 | Como usuario con varias cuentas, quiero ver en Inicio una tarjeta por cuenta con lo usado y lo asignado, y cambiar de cuenta con un toque. | 12 |
| HU-PRE.17 | Como usuario, quiero ver los cobros que ya registré con fecha futura, para saber cuánto tengo comprometido. | 12 |
| HU-UX.1 | Como usuario, quiero botones − / + del monto que respondan en el celular. | 12 |
| BUG-4 | La casilla del monto aceptaba negativos y los descartaba en silencio. | 12 |
| BUG-5 | Tras fallar la lectura de una foto, la vista previa del gasto escrito mostraba esa foto. | 12 |

- **Decisión del PO:** toda historia visual se valida con capturas antes del Pull Request (retrospectiva del Sprint 12).
- DT-22 (simulación de la migración con la base antes y después) es deuda técnica: ver el resumen al final.
---

# 🔜 Pendiente

## Épica 10 — Captura automática de pagos
| ID | Historia | Prioridad | Puntos |
|----|----------|-----------|--------|
| SP-1 | Spike: investigar cómo capturar pagos de Yape en iPhone sin enviar nada (Atajos de iOS, correos de constancia, capturas). Entregable: recomendación con factibilidad y riesgos. | S | 3 |
| HU-10.1 | Como usuario, quiero que cada pago por Yape se registre solo y el bot me confirme por Telegram. Depende de SP-1. | C | 8 |

## Épica 11 — Datos y BI
| ID | Historia | Prioridad | Puntos |
|----|----------|-----------|--------|
| HU-11.1 | Como analista, quiero un dashboard de Power BI en modelo estrella (calendario, categorías, movimientos) publicado con capturas en el repo. | S | 5 |
| HU-11.2 | Como analista, quiero cargar la hoja a una base SQL con un proceso programado, para consultar con SQL. | C | 5 |
| HU-11.3 | Como usuario, quiero crear mis propias categorías (`/categorias`) de gasto e ingreso, compartidas entre bot y web (incluye HU-ING.8). | C | 5 |

## Épica 12 — Experiencia
| ID | Historia | Prioridad | Puntos |
|----|----------|-----------|--------|
| HU-12.1 | Como usuario, quiero que la web se actualice sola cuando registro algo por Telegram, sin recargar. | C | 3 |
| HU-12.2 | Como usuario, quiero leer varias fotos de un mismo voucher largo. | C | 3 |
| HU-12.3 | Como usuario, quiero Vuelto como app nativa para iOS y Android. | W | — |

## Épica UI — Identidad visual (Sprint 8: núcleo ✅ en v1.3.0)
> Darle a Vuelto una identidad visual propia y no genérica: elegir la dirección estética con prototipos reales y aplicarla
> al sistema de diseño, a los montos y al Resumen. Solo cambia la interfaz de la web. Las historias se prueban primero en
> una demo local y llegan a producción juntas, con el OK del PO.

| ID | Historia | Prioridad | Puntos | Estado |
|----|----------|-----------|--------|--------|
| SP-6 | Spike: prototipar 4 direcciones estéticas (4 pantallas cada una), con capturas en móvil y escritorio y el peso que agrega cada librería. Elegida: fondo casi negro, acento lima y Space Grotesk. | M | 3 | ✅ Hecha (Sprint 8) |
| HU-UI.1 | Como usuario, quiero que toda la app use un único sistema de diseño (colores, tipografías, bordes, radios, espaciado), para que se vea coherente y propia. | M | 3 | ✅ Hecha (Sprint 8) |
| HU-UI.2 | Como usuario, quiero que los montos de las listas usen cifras de ancho igual alineadas a la derecha, y el saldo grande cifras proporcionales, para compararlos de un vistazo. | M | 2 | ✅ Hecha (Sprint 8) |
| HU-UI.3 | Como usuario, quiero el Resumen rediseñado ("Disponible de tu presupuesto", "Ingresos del mes" y "Balance del mes"), para entender cómo voy en menos de 3 segundos. | M | 5 | ✅ Hecha (Sprint 8) |
| HU-UI.7 | Como dueño del producto, quiero una revisión visual automática y una auditoría de diseño antes de cerrar el sprint, para no publicar regresiones. | M | 2 | ✅ Hecha (Sprint 8) |
| HU-UI.4 | Como usuario, quiero las tarjetas de movimientos rediseñadas con la nueva dirección, para leer mi historial más rápido. | S | 3 | Pendiente |
| HU-UI.5 | Como usuario, quiero ver mis gastos por categoría y mi flujo mensual en gráficos con el estilo de la app. | S | 5 | Pendiente |
| HU-UI.6 | Como usuario, quiero micro-interacciones sutiles, para que la app se sienta cuidada sin volverse lenta. | S | 3 | Pendiente |

## Épica IA — Vista de administrador
| ID | Historia | Prioridad | Puntos | Estado |
|----|----------|-----------|--------|--------|
| SP-2 | Spike: decidir cómo distinguir al administrador del resto (comparar seguridad, esfuerzo y costo). | S | 3 | Pendiente |
| HU-IA.4 | Como administrador, quiero iniciar sesión en Vuelto, para que solo yo acceda a las funciones internas. Depende de SP-2. | S | 5 | Pendiente |
| HU-IA.5 | Como administrador, quiero ver en cada tarjeta la información de IA (confianza, método, fuente). La API no la envía a quien no sea administrador. Depende de HU-IA.3 y HU-IA.4. | S | 3 | Pendiente |
| HU-IA.6 | Como administrador, quiero un panel de calidad de la IA (confianza promedio, baja confianza). Depende de HU-IA.3 y HU-IA.4. | C | 5 | Pendiente |

- **HU-IA.6 — decisión pendiente del PO:** hoy, si el usuario corrige la categoría de un movimiento, la fuente de la categoría no cambia a "usuario". Se decide al refinar HU-IA.6, porque cambia cómo se mide la calidad de la IA.

## Épica ING — Ingresos por categoría
> Un apartado de ingresos equivalente al de gastos, con selector segmentado "Gastos | Ingresos" (verde para ingresos). Categorías iniciales: Sueldo, Freelance, Ventas, Inversiones e intereses, Reembolsos, Transferencias recibidas, Otros ingresos.

| ID | Historia | Prioridad | Puntos | Estado |
|----|----------|-----------|--------|--------|
| HU-ING.1 | Como usuario, quiero un catálogo de categorías de ingreso separado del de gastos (ampliado a 7 categorías en web y bot), para clasificar bien lo que entra. | M | 2 | Pendiente |
| HU-ING.3 | Como usuario, quiero un selector "Gastos | Ingresos" en la vista de categorías, para cambiar de análisis con un toque. | M | 3 | Pendiente |
| HU-ING.4 | Como usuario, quiero ver el total de ingresos del mes por categoría, ordenado y con porcentaje, para saber de dónde viene más dinero. | M | 3 | Pendiente |
| HU-ING.5 | Como usuario, quiero que el bot asigne la categoría de ingreso y me pida confirmar cuando no esté seguro. | S | 5 | Pendiente |
| HU-ING.7 | Como usuario, quiero reclasificar los ingresos antiguos que quedaron en "Otros ingresos". | C | 2 | Pendiente |

- **HU-ING.2** (solo categorías del tipo elegido) ya está cubierta por HU-6.8 (Sprint 4); su verificación va en los tests de BUG-1.
- **HU-ING.8** (crear categorías de ingreso propias) se fusionó en **HU-11.3**.
- Decisión del PO (2026-11-08): "Reembolsos" y "Transferencias recibidas" **sí cuentan** en el total de ingresos.

## Épica PRE — Presupuesto mensual
> Presupuesto siempre fijo y editable (los ingresos no lo cambian); disponible = presupuesto − gastos del mes; la diferencia con la suma de topes se muestra como "Sin asignar"; los ingresos del mes van en una tarjeta aparte. Resumen: tarjeta principal "Disponible de tu presupuesto" y dos secundarias, "Ingresos del mes" y "Balance del mes".

| ID | Historia | Prioridad | Puntos | Estado |
|----|----------|-----------|--------|--------|
| HU-PRE.1 | Presupuesto mensual fijo y editable por mes (y por cuenta). | M | 2 | ✅ Hecha (Sprint 11) |
| HU-PRE.2 | Como usuario, quiero ver "Ingresos del mes" y "Balance del mes" en tarjetas separadas del presupuesto (incluye HU-PRE.11). | M | 3 | Pendiente |
| HU-PRE.3 | "Disponible de tu presupuesto" en tiempo real, por cuenta, en alerta si me paso. | M | 1 | ✅ Hecha (Sprint 12) |
| HU-PRE.4 | Topes por categoría guardados por mes y por cuenta. | M | 3 | ✅ Hecha (Sprint 12) |
| HU-PRE.5 | Como usuario, quiero ver "Sin asignar" (presupuesto − topes) y una alerta si asigné de más. | M | 2 | Pendiente |
| HU-PRE.7 | Como usuario, quiero que el bot me responda cuánto me queda del total y de la categoría al registrar un gasto. | S | 3 | Pendiente |
| HU-PRE.9 | Como usuario, quiero copiar el presupuesto y los topes del mes anterior. | C | 2 | Pendiente |
| HU-PRE.10 | Como usuario, quiero un modo estricto opcional donde todo el presupuesto quede asignado a categorías. | C | 3 | Pendiente |
| HU-PRE.12 | Como usuario de Vuelto, quiero definir en qué día empieza mi mes de presupuesto, para que coincida con mi día de cobro. | S | 3 | Pendiente |
| HU-PRE.13 | Cierre del mes y "Mis cierres". | S | 5 | ✅ Hecha (Sprint 10, ver Épica WRAP) |
| HU-PRE.14 | Como usuario de Vuelto, quiero activar opcionalmente que el sobrante del ciclo pase al siguiente, para premiar los meses en que gasto menos. | C | 3 | Pendiente |

- **HU-PRE.6** (avance por categoría y alertas al 80 % / 100 %) ya está cubierta por HU-7.1 y HU-7.2 (Sprint 3).
- **HU-PRE.11** (balance del mes) se fusionó en HU-PRE.2.
- El presupuesto (HU-PRE.1) y los topes (HU-PRE.4) ya se guardan **por mes y por cuenta**.
- **Decisiones del PO (2026-11-08, resueltas):** el mes de presupuesto es un **ciclo con día de inicio configurable** (por defecto 1; día fijo; si el mes no tiene ese día empieza el último día; se nombra por el mes en que termina, ej. "Noviembre · 22 oct – 21 nov"). El **sobrante no se acumula** ni el exceso se arrastra; al cerrar cada ciclo se guarda "Te sobró / Te pasaste" como historial. Una **sola función de ciclo** calcula todo lo "del mes" desde la primera historia de presupuesto; los movimientos guardan su fecha real.

## Backlog de mejoras (lenguaje natural del PO)
<!-- Escribe aquí ideas sueltas. /planificar-sprint las convierte en historias. -->
-

## Deuda técnica
La deuda técnica se registra y prioriza en el repositorio privado. Resumen al 2026-11-29:

| Estado | Cantidad | Ejemplos |
|--------|----------|----------|
| ✅ Resuelta | 9 | Exclusión de archivos locales en la imagen Docker · limpieza de la especificación · código del bot bajo control de versiones · autoría de commits vinculada al perfil · tests automatizados y CI (HU-9.4) · en el Sprint 9: reintento ante errores de red en la web, mismo formato de modelos de IA en bot y web, errores de configuración visibles en el registro de IA, aviso si falta la clave de la IA |
| 📋 En backlog | 7 | Unificar la lista de categorías y el prompt entre bot y web · retirar código del prototipo inicial · ordenar carpetas locales · datos ficticios para las pruebas visuales · aviso en el bot si falta la clave de la IA · lectura de montos con `S/.` en la web · registrar los cortes de red pasajeros del bot como avisos |
| ⚖️ Aceptada | 1 | Borradores del bot no persistentes entre despliegues ([ADR-004](decisiones/ADR-004-railway-para-despliegue.md)) |
