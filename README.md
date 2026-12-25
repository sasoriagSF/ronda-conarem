# Ronda · CONAREM Coach

Tu tutor personal para preparar el examen de residencias médicas **CONAREM 2027 (Paraguay)**, conectado en vivo con tu app **[Ronda](https://ronda-conarem-2027.web.app)** y tus propios libros y normas en Google Drive o en tu computadora.

> **Aviso académico:** Todo el material es exclusivamente para estudiar para el examen CONAREM. No es una guía para atender pacientes.

---

## Qué hace por vos

* **Te guía desde el primer minuto (`onboarding-ronda`):** conecta tu cuenta de Ronda y tu carpeta de PDFs en menos de 1 minuto, sin repetir preguntas.
* **Organiza tu día y tu semana (`director-estudio`):** arma tu bloque de estudio según el tiempo real que tengas hoy, prioriza repasos vencidos y cuida tu calendario `CONAREM`.
* **Explica tus fallos citando página real (`tutor-medico`):** lee directo lo que fallaste en Ronda (sin que copies nada) y contrasta las normas del MSPBS contra tus libros base (*Harrison, Nelson, Schwartz, Williams*).
* **Convierte temas difíciles en dibujos interactivos (`dibujante`):** algoritmos, cuadros comparativos, causa-efecto, líneas de tiempo, animaciones y 3D simple con página verificada y comprobación activa.
* **Prepara tu lectura en NotebookLM (`cuaderno-lectura`):** elige los 1 a 5 archivos exactos y las páginas prioritarias de tu biblioteca según tus errores de Ronda.
* **Crea refuerzos verificados directo a tu teléfono (`generador-refuerzos` + `verificador-clinico`):** convierte tus errores en preguntas nuevas revisadas por un auditor independiente y las manda a tu app Ronda para practicar otro día.
* **Detecta en qué estás fallando (`analista-progreso`):** agrupa tus errores por motivo (base, confusión, lectura, norma o duda) y compara tu avance contra tu meta de puntaje (`90/140`).
* **Ordena tus PDFs (`bibliotecario-notebook`):** revisa tu Drive o carpeta local y detecta duplicados y ediciones viejas frente al temario CONAREM 2027.
* **Vigila novedades oficiales (`vigia-ins`):** revisa `https://ins.gov.py/conarem-2027/` por cambios en fechas, reglamento, requisitos y bibliografía.

---

## Cómo empezar (en menos de 1 minuto)
1. Abrí **Antigravity** y escribí:
   > *"¡Hola! Recién instalé Ronda Coach, guiame paso a paso para arrancar"*
2. Cuando Antigravity te pida conectar con Ronda, tocá **Iniciar sesión con Google** y autorizá la conexión *(OAuth 2.1 nativo; si tu app no lo muestra, podés copiar tu llave privada desde Ronda → Tu Tutor con IA y anularla cuando quieras)*.
3. Indicá dónde guardás tus libros y normas (link de tu carpeta en **Google Drive** o carpeta local). Tus PDFs son privados y nunca se suben a Ronda.

---

## Instalación
```bash
agy plugin install https://github.com/sasoriagSF/ronda-conarem
```
No requiere instalar Node.js ni configurar nada local: se conecta de forma segura al servicio oficial de Ronda (`https://ronda-conarem-2027.web.app/mcp`), respetando estrictamente la privacidad de cada estudiante.

---

## Licencia
[MIT](./LICENSE)
