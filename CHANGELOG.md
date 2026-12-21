# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y versionado [SemVer](https://semver.org/lang/es/).
Cada sprint cerrado genera una versión. Las versiones 0.1.0–0.4.0 se registraron de forma retroactiva.

## [1.7.0] - 2026-12-20 — Sprint 12: Base segura y presupuesto por cuenta
### Añadido
- [HU-PRE.4] Topes por categoría guardados por mes y por cuenta, con barras y alertas al 80 % y al 100 % en todas las cuentas.
- [HU-14.6] Mover un movimiento a otra cuenta desde su editor; los totales y los cierres se recalculan.
- [HU-14.8] Una tarjeta por cuenta en Inicio: la activa en grande y las demás en pequeño con lo usado y lo asignado; tocar cambia de cuenta.
- [HU-PRE.17] Tarjeta "Programado" en Inicio con los gastos ya registrados para meses siguientes, su lista y una etiqueta en *Movimientos*.
- [HU-UX.1] Botones − / + propios para el monto que conservan decimales, repiten al mantener y no abren el teclado.
- [HU-SEG.7] Auditoría de secretos en el código y el historial de web y bot, sin hallazgos.
### Cambiado
- [DT-22] La simulación de la migración muestra la base antes y después y cuántos movimientos faltan o sobran; con la base como fuente, aplicarla queda bloqueado salvo que se fuerce.
- [HU-PRE.3] "Disponible de tu presupuesto" y su alerta, verificados con pruebas en cualquier cuenta.
### Corregido
- [BUG-4] La casilla del monto ya no acepta negativos y avisa si el monto no vale, en vez de descartarlo en silencio.
- [BUG-5] Si la lectura de una foto falla y se escribe el gasto, la vista previa muestra lo escrito.

## [1.6.0] - 2026-12-11 — Sprint 11: Base de datos
### Añadido
- [HU-SEG.2] Base de datos PostgreSQL propia, sin acceso público, con migraciones versionadas y seguridad por fila en todas las tablas: cada usuario solo puede ver y cambiar sus propios datos.
- [HU-SEG.3] Migración del histórico desde Google Sheets, repetible y de solo lectura sobre la hoja, con conciliación por mes y moneda.
- [HU-SEG.6] Backup diario automático con aviso si falla, copia diaria de los movimientos a la hoja como respaldo y restauración probada.
- [HU-14.1] Cuentas adicionales para llevar por separado las finanzas de otras personas: crear, editar, archivar y eliminar.
- [HU-14.2] Elegir la cuenta activa en la web y en Telegram; lo nuevo se registra en ella.
- [HU-14.3] Movimientos, saldos, recurrentes y reportes aislados por cuenta.
- [HU-PRE.1] Presupuesto por mes y por cuenta, editable y con validación.
- [HU-PRE.16] Tocar una categoría en *Topes por categoría* muestra sus movimientos del mes.
### Cambiado
- [HU-SEG.4] La web y el bot dejan Google Sheets y pasan a la base de datos; la hoja queda como respaldo diario.
- [DT-20] Si el modelo de IA principal agota su cuota diaria, web y bot pasan de inmediato al de respaldo y lo recuerdan hasta que la cuota se reinicia.
### Corregido
- [BUG-3] El control de la alerta del presupuesto va de 0 % a 100 % (antes empezaba en 50 %).
## [1.5.0] - 2026-12-01 — Sprint 10: Cierre del mes
### Añadido
- [HU-PRE.13] Cierre de cada mes guardado automáticamente: gastado, presupuesto, vuelto o faltante y gasto por categoría. Se recalcula si se corrige un movimiento de ese mes, también desde el bot.
- [HU-PRE.13] Sección "Mis cierres" en Presupuesto, con una tarjeta por mes.
- [HU-WRAP.1] Boleta de cierre a pantalla completa: gastado, lo que más pesó y el vuelto del mes.
- [HU-WRAP.2] Aviso discreto en el Inicio cuando la boleta del mes está lista, sin ventanas que interrumpan.
- [HU-WRAP.3] La boleta sugiere el presupuesto del mes siguiente, explica por qué y permite aplicarlo o ajustarlo ahí mismo.
### Cambiado
- Se ajustó el orden de los modelos de IA de respaldo en web y bot (configuración, sin código).
## [1.4.0] - 2026-11-29 — Sprint 9: Lectura confiable
### Añadido
- [HU-13.7] Web y bot resaltan una fecha leída de una foto que es futura o de hace más de 30 días y ofrecen "Usar hoy".
- [DT-14] La web acepta la lista de modelos de IA en el mismo formato que el bot y avisa al arrancar si un modelo no existe.
- [DT-15] El registro de lecturas de IA distingue un error de configuración de un reintento normal, en web y bot.
- [DT-16] Si falta la clave de la IA, la web lo avisa al arrancar y muestra un mensaje claro, sin "Reintentar".
- [SP-5] Decisión de la base de datos que reemplazará a Google Sheets: PostgreSQL con separación por usuario (ADR-014). Sin cambios en la app todavía.
### Cambiado
- [HU-13.7] La web ya no cambia en silencio una fecha leída futura: la decide la confirmación.
- [DT-12] La web reintenta ante errores de red con espera creciente, igual que el bot.
### Corregido
- [BUG-2] El bot lee montos escritos con el símbolo antiguo `S/.`.

## [1.3.0] - 2026-11-23 — Sprint 8: Identidad visual
### Añadido
- [SP-6] Dirección visual elegida por el PO entre 4 prototipos: fondo casi negro, acento verde lima y tipografía Space Grotesk.
- [HU-UI.1] Sistema de diseño único: colores, radios y tamaños de texto en un solo lugar; fuente alojada en la app; contraste WCAG AA verificado con tests.
- [HU-UI.2] Montos con cifras de ancho igual en listas (céntimos alineados) y cifras proporcionales en el saldo grande.
- [HU-UI.3] Resumen nuevo: "Disponible de tu presupuesto", "Puedes gastar por día" y tarjetas de ingresos y balance del mes.
- [HU-UI.7] Pruebas visuales con Playwright y datos ficticios: comparación antes/después y zonas táctiles de al menos 44 px.
### Cambiado
- [HU-UI.1] Toda la web pasa al tema oscuro con acento lima; las etiquetas de billeteras digitales conservan su color de marca.
- [HU-UI.7] Hojas emergentes y tarjetas con los radios de la nueva dirección; barra inferior sólida; textos del Resumen más claros.
### Corregido
- [HU-UI.3] Los montos de "Por categoría" no se alineaban con los de "Recientes".
- [HU-UI.7] Textos largos de los movimientos cortados sin puntos suspensivos.
- Configuración del servidor (sin código): la web leía fotos sin modelo de IA de respaldo; ahora tiene principal y respaldo.

## [1.2.0] - 2026-11-20 — Sprint 7: Información de IA en las tarjetas
### Añadido
- [HU-IA.3] La web y el bot guardan el método de registro y la fuente de la categoría de cada movimiento nuevo, sin mostrarlos al usuario. No se guarda la confianza de la IA: el modelo no la devuelve.
### Cambiado
- [HU-IA.1] Web: la vista previa del registro rápido ya no muestra "IA xx%"; con foto se mantiene "Leído de la foto".
- [HU-IA.2] Web: el detalle del movimiento ya no muestra la línea "IA: …".
- Se descartó BUG-1: el cambio manual entre Gasto e Ingreso ya existe en la web y en Telegram.

## [1.1.0] - 2026-11-15 — Sprint 6: Lectura de vouchers resiliente
### Añadido
- [HU-13.1] Si la IA está saturada, la web y el bot reintentan solos con espera creciente y pasan a un modelo de respaldo.
- [HU-13.2] Web: mensaje claro y botón "Reintentar" que reenvía la misma foto, sin códigos técnicos.
- [HU-13.3] Bot: aviso "Leyendo tu voucher…" que se reemplaza por el resultado y botón "Reintentar" si falla.
- [HU-13.4] Registro de cada lectura que necesitó reintentos o falló (canal, código, intentos, duración), en web y bot.
- El CI de la web construye la imagen Docker y verifica que arranca.
### Cambiado
- [HU-13.5] Bot: las imágenes enviadas como archivo se comprimen antes de enviarse a la IA.
- Vuelto usa un solo proveedor de IA (Gemini); se descartó un proveedor de respaldo de pago (HU-13.6).

## [1.0.0] - 2026-11-11 — Sprint 5: Profesionalización
### Añadido
- [HU-9.1] Documentación Scrum: backlog, historial de sprints, ADR, arquitectura y Definición de Hecho.
- [HU-9.4] Tests de funciones puras: 53 en la web con Vitest (parsers, presupuesto, recurrentes) y 53 en el bot con pytest (lectura de montos y fechas).
- [HU-9.4] Integración continua con GitHub Actions: tests y build en cada push.
- [HU-9.5] Repositorio público de caso de estudio: README orientado a portafolio, documentación curada y capturas con datos ficticios.
### Cambiado
- [HU-9.2] El código del bot se gestiona con git (ramas y Pull Requests); el script de instalación quedó versionado.
- Autoría de commits vinculada al perfil de GitHub.
### Corregido
- [HU-9.3] Bot: corregida la exclusión de archivos locales al construir la imagen Docker.
- [HU-9.3] `SPEC.md`: retirada una sección fuera del alcance del producto.

## [0.4.0] - 2026-11-07 — Sprint 4: Ingresos en la web
### Añadido
- [HU-6.8] La web muestra, registra y edita ingresos (sueldo, freelance, otros).
- La lectura de vouchers en la web reconoce ingresos ("Te yapearon", "Abono por traspaso").
### Cambiado
- [HU-7.5] Presupuestos y topes siguen contando solo gastos.

## [0.3.0] - 2026-11-07 — Sprint 3: App web conectada a la misma hoja
### Añadido
- [HU-6.1–6.7] App web: inicio con barras por categoría, movimientos, registro por foto/texto/voz, edición y división, rediseño e ícono para iPhone.
- [HU-7.1–7.4] Presupuestos, alertas por categoría, recurrentes y configuración sincronizada en `WebConfig`.
- [HU-8.2–8.3] Login con contraseña, sesión firmada y bloqueo ante intentos fallidos; credenciales solo en el servidor.
- [HU-4.3, HU-5.4] Web desplegada en Railway sobre la misma hoja del bot.

## [0.2.0] - 2026-10-25 — Sprint 2: Vuelto 24/7
### Añadido
- [HU-5.1–5.3] Dockerfile, Procfile y script de instalación como servicio; bot desplegado en Railway.

## [0.1.0] - 2026-10-24 — Sprint 1: MVP del bot
### Añadido
- [HU-1.1–1.5] Lectura de comprobantes por foto con Gemini o Claude y confirmación con botones.
- [HU-2.1–2.4] Registro y corrección por texto.
- [HU-3.1–3.4] Comandos `/resumen`, `/ultimos`, `/deshacer`, `/hoja`.
- [HU-4.1–4.2] Registro en Google Sheets con tipos listos para Power BI.
- [HU-8.1] Bot privado por lista de IDs.
