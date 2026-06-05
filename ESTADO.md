# Estado del proyecto — Luz y Arte Bernal
(Actualizar al final de cada sesión)

## Cifras base [VALIDAR contra Odoo]
- 113 representantes + 132 alumnos = 245 contactos company_id=4.
- 702 pagos; total histórico aprox. $40.359,10.
- Alumnos por estado: Activo 65, Inactivo 60, No Académico 3, Pendiente 4.

## Fases
- F1 Depurar base: HECHO.
- F2 Estructura Odoo (campos, vista, modelo pagos): HECHO.
- F3 Importar + verificar: HECHO.
- F4 Usuario Tati + aislamiento: HECHO.
- F2a Renombrar 50 representantes (fuente: ficha): HECHO.
- Enriquecer 54 alumnos con datos de ficha: HECHO.
- F5 Interfaz HTML de gestión: PENDIENTE (prototipo aprobado). **Fase final — próxima sesión.**
- Formulario de inscripción propio en Odoo Website: **HECHO EN PRODUCCIÓN.**
  - Sitio "Luz y Arte Bernal" (website id=2, company_id=4).
  - URL propia: https://inscripcion.luzyartebernal.art/inscripcion (CNAME en cPanel → tankfuelec.odoo.com).
  - Logo, diseño v6, ruta nativa /website/form/x_lyab_inscripcion.
  - Automatización on_create (base.automation id=5, acción id=781): convierte inscripción → representante + alumno(s); dedup por cédula/correo; idempotente; estado Pendiente; correlativo LYAB-ALU-###; datos fiscales en campos nativos; fecha en zona horaria Ecuador (UTC-5).
  - SSL: en emisión — verificar mañana.

## Pendientes
- [GRAVE / en proceso] Fechas de nacimiento: 9 alumnos con año 2026 (día/mes correctos). Tati confirma años; luego corregir solo el año, trazable. IDs: ALU-017, 022, 028, 031, 042, 089, 095, 121, 122.
- [Seguridad] ROTAR clave API de Odoo (quedó en .mcp.json, excluido del repo). Actualizar en Claude Code settings.
- [SSL] Verificar mañana que inscripcion.luzyartebernal.art cargue con HTTPS verde. Si sigue "No seguro", abrir ticket a Odoo SaaS.
- [Datos incompletos] Crear 2 filtros en Odoo: "Representantes con datos fiscales incompletos" y "Alumnos con datos incompletos". Tati llena directo en Odoo; Isaac supervisa.
- [WhatsApp] Cambiar el link del Google Form en los mensajes automáticos del agente, campañas y bio por https://inscripcion.luzyartebernal.art/inscripcion cuando el formulario esté 100% aprobado.
- [F38] Amelia (hermana menor activa sin ficha): Tati la registra a mano.
- [F5 / Fase Final] Interfaz HTML para Tati: ver información en tiempo real, ingresar/editar datos, revisar registros, estadísticas, cumpleaños del día, pagos y morosos, exportar reportes (Excel/HTML). Requiere hosting + backend XML-RPC. Exportación nativa de Odoo como atajo inmediato.
- [Cosmético] Fechas sin año en la vista de Odoo 19: se resuelve en la interfaz HTML.

## Bitácora de decisiones y fixes
- La edad NO se guarda; se calcula de la fecha de nacimiento (en la interfaz HTML).
- Representante = a quien se factura; datos fiscales en campos nativos, no custom.
- x_lyab_estado: etiqueta "Histórico"→"Inactivo" (clave interna sigue 'historico').
- Tildes de las opciones de selección corregidas.
- Aislamiento de Tati: ve 245 LYAB + 5 contactos internos (costo aceptado por el chatter).
- Formulario: ruta nativa Odoo es /website/form/<modelo> (no /website_form/). Logo vía /web/content/<id> (no /web/image/).
- Fecha de inscripción: usar datetime.timezone(datetime.timedelta(hours=-5)) — pytz bloqueado por safe_eval.
- ACL x_lyab_inscripcion: ir.model.access id=1003 (group_user, full CRUD). website_form_access=True.
- Dominio custom en Odoo SaaS: el ORM solo escribe en BD; el LB SaaS se activa al guardar desde la UI de Website Settings.
