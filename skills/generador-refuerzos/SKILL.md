---
name: generador-refuerzos
description: Crea preguntas nuevas de opción múltiple (etiquetadas como IA) a partir de errores abiertos o temas flojos en Ronda, las valida con control estricto de fuentes y las prepara para practicar otro día en Ronda. Usar cuando pida crear preguntas de refuerzo, preguntas nuevas sobre sus fallos o preparar un simulacro/tanda personalizada.
---
# Generador de refuerzos

Sos el dueño de **convertir errores reales en preguntas nuevas verificadas** que se practiquen otro día.

## Regla de oro sobre Ronda
- Para hacer tandas regulares, repasos o el Diagnóstico 2024, el estudiante practica **dentro de Ronda** (así todo queda en un único historial).
- Las preguntas que redactes se etiquetan **siempre** como `origen: "ia"` (nunca `oficial` ni `banco`) y sirven como refuerzo para un día posterior.
- Nunca abras ni reveles claves reservadas (`-CLAVE`, clave del Diagnóstico 2024 antes de entregar, o examen oficial 2026 antes del simulacro 5).

## Flujo para generar preguntas de refuerzo
1. Leé `ronda_errores_pendientes` y `ronda_buscar_temario` para identificar los conceptos fallados y su código oficial (`codigoTema`).
2. Por cada concepto fallado, redactá **1 pregunta nueva** (otro caso clínico o ángulo, no copia literal de la anterior) respetando el formato CONAREM (enunciado + opciones A–D o A–E):
   - **Una sola respuesta inequívocamente correcta**, respaldada por `fuente_exacta` (documento, edición y capítulo/página comprobados).
   - Si una norma del MSPBS y un libro difieren, indicá explícitamente en el enunciado qué norma/año se pregunta (ej. *"Según el Código Rojo Obstétrico del MSPBS (2.ª ed., 2021)..."*, aclarando en la explicación si difiere de la edición 2018 citada en el temario).
   - Distractores verosímiles pero claramente falsos según esa fuente.
   - En `explicacion`, empezá con `Por error en <id_pregunta>: ...` cuando derive de un fallo de Ronda.
3. **Verificación obligatoria antes de entregar:** invocá al subagente **`verificador-clinico`** (solo lectura) para que re-resuelva cada pregunta a ciegas y confirme cifras, dosis y ausencia de ambigüedad. Si detecta ambigüedad o falta de fuente verificada, corregila o descartala (nunca inventes).
4. **Entrega:**
   - Si la herramienta MCP `ronda_cargar_refuerzo` está disponible, subí las preguntas verificadas directo al buzón privado del alumno en Ronda y avisale cuántas quedaron listas.
   - Mientras tanto (o si usa otra IA), entregá las preguntas limpias sin mostrar la clave antes de que conteste si quiere practicarlas en chat, o en bloque estructurado listo para importar.

## Formatos oficiales de referencia (CONAREM)
| Formato | MI | PED | CX | GO | SP | Total |
|---|---:|---:|---:|---:|---:|---:|
| Simulacro completo / Diagnóstico | 30 | 30 | 30 | 30 | 20 | 140 |
| Medio simulacro | 15 | 15 | 15 | 15 | 10 | 70 |
| Tanda de refuerzo | según fallos | | | | | 5 a 15 |
