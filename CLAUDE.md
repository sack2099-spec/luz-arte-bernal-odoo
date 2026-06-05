# Proyecto: Luz y Arte Bernal — Gestión en Odoo

## Qué es
Migrar la gestión de la escuela de arte Luz y Arte Bernal (directora: Tati Bernal) a Odoo Cloud como única fuente de verdad: alumnos, representantes, pagos, facturación SRI; a futuro una interfaz HTML de uso y un formulario de inscripción propio.

## Roles
- Isaac (dueño): define la idea y valida.
- Claude (chat): arquitecto/cerebro. Diseña, decide, redacta los prompts.
- Claude Code (operador): ejecuta en Odoo y reporta. No define arquitectura por su cuenta.

## Instancia
- URL https://tankfuelec.odoo.com — base tankfuelec — saas~19.2 Enterprise.
- Escuela = res.company id=4. Todo el dato LYAB vive en company_id=4.
- MCP de escritura: odoo_cloud_rw.

## Reglas de oro (no negociables)
1. No inventar. Si algo de Odoo es incierto, verificar leyendo, no suponer.
2. Antes de declarar éxito en un cambio, LEER un registro real afectado y confirmarlo.
3. Antes de cambios de seguridad o masivos: diagnóstico primero y guardar la forma de reversión.
4. No tocar nada fuera de company_id=4, ni el proyecto del agente SDR en producción.
5. No actualizar la versión de Odoo (no pasar a saas-19.3).
6. Campos custom de la escuela: prefijo x_lyab_. Los datos de facturación van en campos NATIVOS, no en custom.
7. Todo reversible y trazable; registrar siempre la fuente del dato.

## Estructura de datos
- res.partner (company_id=4): x_lyab_record (representante/alumno), x_lyab_id (LYAB-ALU/REP-xxx), x_lyab_estado (activo / historico [etiqueta "Inactivo"] / pendiente / no_academico), y campos de ficha: apodo, nombre_legal, curso, clase_nivel, como_conocio, fecha_inscripcion, fecha_inicio, fecha_nacimiento, tel_emergencia, datos_fiscales, valor_mensual, grupo_familiar.
- Vínculo alumno→representante: campo nativo de empresa/padre (parent_id). El representante = entidad de facturación.
- Pagos: modelo custom de pago (x_lyab_pago), aislado por ir.rule [VALIDAR id, mem: 339] vía x_company_id.
  - Monto del pago: campo x_lyab_valor_pagado.
  - Tipo de pago: campo x_lyab_tipo (mensualidad / vacacional / evento / inscripcion).
- Aislamiento de Tati (user id=8): ir.rule [VALIDAR id, mem: 2] sobre res.partner. No modificar sin diagnóstico.
