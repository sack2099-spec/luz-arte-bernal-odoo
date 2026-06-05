# Pendientes — Luz y Arte Bernal

## En curso
- **Interfaz HTML de gestión de Tati (Fase 5 / Fase Final):** ver información en tiempo real, ingresar/editar datos, revisar registros, estadísticas, cumpleaños del día, pagos y morosos, exportar reportes (Excel/HTML). Requiere hosting + backend XML-RPC. La exportación nativa de Odoo queda como atajo inmediato mientras tanto.

## Próximos
- **[URGENTE] SSL inscripcion.luzyartebernal.art:** verificar mañana que cargue con HTTPS verde. Si sigue "No seguro", abrir ticket a Odoo SaaS.
- **[URGENTE] Rotar clave API de Odoo:** quedó expuesta en historial de sesión. Regenerar en Odoo → Preferencias → Claves API; actualizar en Claude Code settings (.mcp.json).
- **Revisar y completar datos incompletos de alumnos y representantes (Odoo nativo, no interfaz HTML).**
  Crear dos filtros/vistas guardadas en Odoo:
  1. *"Representantes con datos fiscales incompletos"* — res.partner con x_lyab_record=representante, company_id=4, y al menos uno de estos campos vacío: vat (cédula/RUC), street (dirección), phone (teléfono) o email (correo).
  2. *"Alumnos con datos incompletos"* — res.partner con x_lyab_record=alumno, company_id=4, y al menos uno vacío: x_lyab_fecha_nacimiento, x_lyab_curso o x_lyab_clase_nivel.
  Tati llena y corrige directamente en Odoo. Isaac supervisa.
  La interfaz HTML amigable (Fase 5) es tarea aparte y no bloquea esta revisión.
- Fechas de nacimiento: 9 alumnos con año 2026 (día/mes correctos). Tati confirma años; corregir solo el año, trazable. IDs: ALU-017, 022, 028, 031, 042, 089, 095, 121, 122.
- Fase 2b: datos fiscales de representantes (CI/RUC, razón social, dir, tel, correo) → campos NATIVOS; requiere validación de Isaac.
- Cambiar los links de Google (inscripción y vacacional) en mensajes del agente WhatsApp, campañas y bio por https://inscripcion.luzyartebernal.art/inscripcion — hacer cuando el formulario esté 100% aprobado.
- Vacacionales (2 veces al año): variante del mismo formulario, NO otro link de Google; activar en temporada.
- F38 Amelia (hermana menor activa sin ficha): Tati la registra a mano.
- Dashboard de reportería para Isaac: estadísticas por curso, nivel, cómo conoció, estado, e ingresos por tipo de pago; filtrable y exportable. Cubierto parcialmente por la Fase Final HTML.

## Cosmético
- Fechas sin año en la vista de Odoo 19: se resuelve en la interfaz HTML.
