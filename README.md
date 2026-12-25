# Ronda · CONAREM Coach (Plugin para Google Antigravity)

Equipo modular de preparación para el examen de residencias médicas **CONAREM 2027 (Paraguay)**, conectado en vivo con la app web/móvil **[Ronda](https://ronda-conarem-2027.web.app)** mediante un servidor MCP remoto en Google Cloud Run (`https://ronda-conarem-2027.web.app/mcp`).

> **Aviso académico:** Todo el material generado por este plugin es exclusivamente para la preparación del examen CONAREM. No constituye una guía para la atención de pacientes.

---

## Qué incluye este plugin

### 7 roles especializados (Skills)
| Skill | Responsabilidad |
|---|---|
| `onboarding-ronda` | Bienvenida guiada paso a paso (sin jerga técnica): conecta tu cuenta de Ronda y vincula tus PDFs de Google Drive o carpeta local. |
| `director-estudio` | Arma tu sesión diaria según minutos disponibles, repasos vencidos y replanifica semanas; gestiona el calendario `CONAREM`. |
| `tutor-medico` | Explica fallos de Ronda o temas nuevos contrastando norma oficial del MSPBS vs. libro base, con citas verificadas por página. |
| `generador-refuerzos` | Crea preguntas `ia` verificadas a partir de tus errores abiertos y las envía directo a tu buzón en Ronda para practicar otro día. |
| `analista-progreso` | Detecta patrones reales de error (`conocimiento`, `confusion`, `lectura`, `norma`, `duda`) y compara simulacros contra metas (90/140). |
| `bibliotecario-notebook` | Audita tu biblioteca privada (Google Drive o local), detecta duplicados y ediciones viejas, y arma prompts listos para NotebookLM. |
| `vigia-ins` | Monitorea `https://ins.gov.py/conarem-2027/` por novedades oficiales de fechas, reglamento, requisitos y bibliografía. |

### Subagente auditor independiente (`agents/verificador-clinico.md`)
* Subagente de **solo lectura** que re-resuelve a ciegas cada pregunta de refuerzo (`origen: "ia"`) y verifica cifras, dosis y citas de página antes de subirla a tu cuenta de Ronda.

### Servidor MCP remoto (cero instalación local)
* Declarado en `mcp_config.json` vía **Streamable HTTP**: `https://ronda-conarem-2027.web.app/mcp`.
* **No requiere Node.js** ni scripts locales en la computadora del estudiante.
* Respeta estrictamente la privacidad por usuario: cada estudiante accede únicamente a su propia cuenta privada en Cloud Firestore (con renovación automática de sesión).

---

## Instalación

### Opción 1 — Desde Antigravity CLI
```bash
agy plugin install https://github.com/sasoriagSF/ronda-conarem
```

### Opción 2 — Instalación manual
Cloná o descargá este repositorio dentro de tu carpeta de plugins de Antigravity:
- **macOS / Linux:** `~/.gemini/config/plugins/ronda-conarem/`
- **Windows:** `%USERPROFILE%\.gemini\config\plugins\ronda-conarem\`

---

## Primeros pasos (en menos de 1 minuto)
1. Abrí **Antigravity** y escribí:
   > *"¡Hola! Recién instalé Ronda Coach, guiame paso a paso para arrancar"*
2. En **[Ronda](https://ronda-conarem-2027.web.app)** tocá tu inicial arriba a la derecha → **Tu Tutor con IA** → **Copiar llave de conexión** y pegala en el chat.
3. Indicá dónde guardás tus libros y normas (link de tu carpeta en **Google Drive** o carpeta local). Tus PDFs son privados (**BYO-Docs**) y nunca se suben a Ronda.

---

## Licencia
[MIT](./LICENSE)
