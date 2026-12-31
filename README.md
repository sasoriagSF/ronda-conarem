# Ronda · CONAREM Coach

Tu equipo de **7 especialistas IA** para preparar el examen de residencias médicas **CONAREM 2027 (Paraguay)**, conectado en vivo con tu app **[Ronda](https://ronda-conarem-2027.web.app)** y tus propios libros y normas en Google Drive o en tu computadora.

> **Web oficial y guía visual:** `https://ronda-conarem-2027.web.app/hola`  
> **App Ronda (celular y compu):** `https://ronda-conarem-2027.web.app`  
> **Conector MCP oficial (OAuth 2.1):** `https://ronda-conarem-2027.web.app/mcp`  
> **Aviso académico:** Todo el material es exclusivamente para estudiar para el examen CONAREM. No es una guía para atender pacientes.

---

## Qué trae este único paquete

1 sola instalación incluye juntos el **conector en vivo con Ronda** y los **7 agentes / 9 skills + auditor clínico**:

* **Bienvenida guiada (`onboarding-ronda`):** conecta tu cuenta de Ronda y tu carpeta de PDFs en menos de 1 minuto, sin repetir preguntas.
* **Planifica (`director-estudio`):** arma tu sesión según el tiempo real que tengas hoy, prioriza repasos vencidos y cuida tu calendario `CONAREM`.
* **Explica (`tutor-medico`):** lee directo lo que fallaste en Ronda (sin que copies nada) y contrasta las normas del MSPBS contra tus libros base (*Harrison, Nelson, Schwartz, Williams*) citando página real.
* **Dibujante (`dibujante`):** convierte temas difíciles o confusos en cuadros comparativos, algoritmos, líneas de tiempo, animaciones y 3D simple con página verificada.
* **Cuaderno de lectura (`cuaderno-lectura`):** elige los 1 a 5 archivos exactos y páginas prioritarias de tu biblioteca para estudiar en NotebookLM.
* **Refuerza (`generador-refuerzos` + `verificador-clinico`):** crea preguntas nuevas de opción múltiple auditadas por un verificador independiente y las sube directo a tu app Ronda.
* **Analiza (`analista-progreso`):** agrupa tus errores por motivo (base, confusión, lectura, norma o duda) y compara tu avance contra tu meta (`90/140`).
* **Biblioteca (`bibliotecario-notebook`):** revisa tu Drive o carpeta local y detecta duplicados y ediciones viejas frente al temario CONAREM 2027.
* **Vigía INS (`vigia-ins`):** revisa `https://ins.gov.py/conarem-2027/` por cambios en fechas, reglamento, requisitos y bibliografía.

---

## Cómo conectarlo (elegí tu IA)

### 1. Google Antigravity *(recomendado — todo en 1 paquete)*
Cloná el paquete (trae juntos el conector MCP + los 7 agentes) y reiniciá Antigravity una vez:
- **Mac / Linux:**
  ```bash
  git clone https://github.com/sasoriagSF/ronda-conarem.git ~/.gemini/config/plugins/ronda-conarem
  ```
- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/sasoriagSF/ronda-conarem.git "$env:USERPROFILE\.gemini\config\plugins\ronda-conarem"
  ```
O sin abrir terminal: abrí un chat nuevo en [Antigravity](https://antigravity.google) y pegá:
> *"Cloná https://github.com/sasoriagSF/ronda-conarem.git en ~/.gemini/config/plugins/ronda-conarem (en Windows: %USERPROFILE%\.gemini\config\plugins\ronda-conarem), verificá que quede con su mcp_config.json y sus skills, y avisame para reiniciar Antigravity y conectar mi cuenta de Ronda con Google y mi carpeta de PDFs."*

Luego reiniciá Antigravity 1 vez, activá **Google Drive** en el Marketplace si tus libros están en Drive, abrí un chat nuevo y escribí **`¡Hola! Recién instalé Ronda Coach, guiame paso a paso`**. Cuando pida permiso para Ronda, tocá **Iniciar sesión con Google** y listo (se renueva solo).

### 2. Claude Code y Claude Desktop
- **Claude Desktop:** *Ajustes → Conectores → Agregar conector personalizado* → pegá `https://ronda-conarem-2027.web.app/mcp` e iniciá sesión con Google.
- **Claude Code:**
  ```bash
  claude mcp add --transport http ronda-conarem https://ronda-conarem-2027.web.app/mcp
  ```
- **Para usar también los 7 agentes:** cloná o referenciá este repo (`rules/AGENTS.md` + carpeta `skills/`) en tu carpeta de estudio.

### 3. OpenAI Codex y ChatGPT
- **Conector remoto:** agregá `https://ronda-conarem-2027.web.app/mcp` en los conectores MCP de Codex o ChatGPT y autorizá con Google.
- **Los 7 agentes:** este repo sigue el formato abierto `rules/AGENTS.md` y `skills/*/SKILL.md`, compatible directamente con Codex.

### 4. Solo desde el celular (sin instalar nada)
En la app **Ronda → Tu Tutor con IA**, tocá **Copiar mis fallos para mi IA** o **Copiar guía / Audio para NotebookLM** y pegalo en Gemini, NotebookLM, ChatGPT o Claude.

---

## Privacidad y propiedad intelectual
- Tus PDFs y libros viven únicamente en tu **Google Drive** o tu computadora: nunca se suben a Ronda.
- Si alguna vez usás la llave privada manual de respaldo, podés anular todas las sesiones y llaves en 1 toque desde **Ronda → Tu Tutor con IA**.

## Licencia
[MIT](./LICENSE)
