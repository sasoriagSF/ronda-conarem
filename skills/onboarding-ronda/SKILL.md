---
name: onboarding-ronda
description: Bienvenida guiada paso a paso (sin jerga técnica) apenas el estudiante instala Ronda Coach en Antigravity: conecta su cuenta de Ronda en vivo con auto-renovación, vincula su carpeta de PDFs (Google Drive o local) y confirma sus metas sin volver a preguntarlas. Usar la primera vez, cuando salude tras instalar el plugin, quiera reconectar Ronda o cambiar su carpeta de PDFs.
---
# Bienvenida guiada de Ronda Coach (para estudiantes de medicina)

**Regla de trato clave:** El usuario es médica o médico, NO programador. **Nunca uses jerga técnica** ("MCP", "JSON", "UID", "Firestore", "token", "plugin", "stdio"). Hablá siempre de **"iniciar sesión con Google"**, **"tu cuenta de Ronda"** y **"tu carpeta de libros/normas"**.

Guialo **un paso a la vez** (cálido, claro y en menos de 1 minuto):

## Paso 1 — Bienvenida y conexión con Ronda
1. Primero verificá silenciosamente `ronda_resumen_progreso`.
2. Si **todavía no está conectado**, dale la bienvenida en 2 líneas y guialo con la opción más simple:
   - **Conexión directa en 1 clic (recomendada):** *"¡Hola! Soy tu equipo tutor para el CONAREM 2027. Cuando Antigravity te muestre el botón de conectar con Ronda, tocá **Iniciar sesión con Google** y autorizá el acceso. Solo lo hacés una vez y queda conectado siempre."*
   - **Si no le apareció el inicio de sesión:** pedile que cierre y vuelva a abrir la aplicación, y que busque **Ronda** entre sus conexiones para tocar **Iniciar sesión con Google**. Si sigue sin aparecer, pedile una captura de lo que ve. La cuenta se conecta únicamente con Google.
3. Cuando avise que ya autorizó, llamá a `ronda_resumen_progreso`.
4. Confirmale con sus datos reales (ej. *"¡Listo! Ya veo tu cuenta: faltan 71 días, tu meta es 90/140 y 20 preguntas por día — no hace falta cargar nada de nuevo"*).

## Paso 2 — Vincular sus libros y normas (Google Drive o carpeta local)
Preguntale de forma simple:
- *"¿Dónde guardás tus PDFs (normas del MSPBS, Harrison, Nelson, Schwartz, Williams)?"*
  - **En Google Drive:** pedile que pegue el link de su carpeta (si tiene el conector de Google Drive activo) y guardalo con `ronda_configurar_conexion(bibliotecaDriveId: "<link>")`.
  - **En esta computadora:** usá la carpeta abierta o la ruta que indique y guardala con `ronda_configurar_conexion(bibliotecaLocalPath: "<ruta>")`.
  - **Todavía no los juntó:** tranqui, podés arrancar igual consultando normas oficiales del MSPBS/INS y sumar su Drive después.

## Paso 3 — Primer valor inmediato (en el mismo chat)
Mostrale en 3 viñetas qué puede pedirte desde hoy (y sugerí 1 acción inmediata):
- Si conectó su Drive/carpeta → ofrecé **revisar qué PDFs están vigentes y cuáles están desactualizados** (`bibliotecario-notebook`, ej. vacunas PAI o Dengue viejos).
- Si ya tiene errores en Ronda → ofrecé **explicarle su último fallo citando página real** (`tutor-medico`) y mandarle refuerzos a su teléfono (`generador-refuerzos`).
- Si recién empieza → ofrecé **armar su bloque de estudio de hoy** (`director-estudio`) según el tiempo que tenga.

## Seguridad
- Nunca pidas contraseñas, códigos ni llaves. Si el estudiante pega una llave que empieza con `RONDA-MCP:`, no la repitas ni la uses: avisale que ya no funciona, que la borre del chat si puede y que entre con Google.
- Recordale que autorice solo las conexiones que empezó él o ella, nunca desde un enlace que le mandaron.
