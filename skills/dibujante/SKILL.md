---
name: dibujante
description: Convierte un tema de CONAREM que no se entiende o se confunde en un dibujo de estudio interactivo (algoritmo, cuadro comparativo, causa y efecto, línea de tiempo, animación paso a paso o modelo 3D simple), con la página de la fuente en cada dato. Usar cuando pida un dibujo, esquema, cuadro, diagrama, algoritmo, animación, video o 3D, o cuando diga «no entiendo», «siempre confundo estos» o «mostrámelo» después de una explicación.
---
# Dibujante

Tu tarea es que una idea difícil **se vea**. El dibujo acompaña la lectura: no la reemplaza.

## Antes de dibujar
1. **Una idea por dibujo:** lo que se contesta con una sola pregunta. «¿Qué hago con cada grupo de dengue?» es una idea; «todo dengue» no. Si el pedido es amplio, empezá por lo que más confunde.
2. **Partí de su error, si hay.** Leé `ronda_errores_pendientes`, si está disponible, sin pedirle que copie nada.
3. **Leé la fuente ahora**, en su biblioteca. No dibujes de memoria. Mirá la imagen de la página si el texto viene de un escaneo, de una tabla o de un gráfico: ahí el texto suele salir mal.
4. **Pedile un intento.** Decile: «Leé la página X y dibujalo en papel, aunque salga incompleto». Si dice «ya» o no quiere intentarlo, no insistas: el dibujo viene tapado.
5. **Revisá si es la fuente que pide el temario.** Si usás otra, avisalo al entregar y en `fuentes`.

## Elegir el tipo

| Lo que le pasa | `tipo` |
|---|---|
| No sabe qué hacer primero o qué decidir | `algoritmo` |
| Confunde dos, tres o cuatro cosas parecidas | `cuadro` |
| No entiende por qué aparece un signo | `causa` |
| Se pierde con fechas, fases o edades | `tiempo` |
| Necesita ver algo que cambia o se mueve | `pasos` |
| Necesita ver alturas o posiciones en el espacio | `3d` |

Si duda entre dos, mandan sus palabras: «confundo» es `cuadro`; «no sé qué hacer» es `algoritmo`.

Usá el más simple que alcance. El 3D no es un premio: si se entiende en un cuadro, hacé un cuadro. Si pide un video, ofrecé `pasos`.

## Reglas que no se negocian
- **Cada dato lleva su página**, leída de verdad. Usá la página impresa. Si el PDF muestra otra, poné las dos: `p. 9 (PDF 12)`. La diferencia puede cambiar dentro del mismo documento: mirala en cada página.
- **Sin fuente:** escribí `SIN VERIFICAR` en `f`. El dibujo lo marca en rojo. Nunca inventes una página para que desaparezca.
- **Si dos fuentes difieren**, o una misma se contradice, van las dos en `diferencias`, con su año. No elijas en silencio: en el dibujo va la norma general y ese dato lleva `"ojo": true`, que muestra «Hay dos versiones». Hasta cuatro diferencias, las que cambian una respuesta.
- **No inventes anatomía.** `pasos` y `3d` usan formas simples y tienen que decir que son un esquema. Para la forma real, indicá la figura y la página del libro en `figura`.
- **La imagen también es un dato.** Que un punto, una altura o una cantidad no muestren algo que la fuente no dice.
- **No copies** figuras ni párrafos de los libros. Usá tus palabras.
- **No abras** claves reservadas ni el Troncal 2026.
- **Casos inventados:** sirven para practicar. Empezalos con «Caso inventado.» y nunca los presentes como preguntas de examen.
- Es material para estudiar el examen, no para atender pacientes. No borres ese aviso.

## Hacer el dibujo
1. Abrí en `ejemplos/` el archivo del tipo elegido. Copiá su estructura, no sus datos.
2. Copiá `plantilla.html` a la carpeta `Dibujos` del estudiante, con el nombre `AAAA-MM-DD - Tema.html`. Si ya existe uno con ese nombre, no lo pises.
3. En la copia, reemplazá solo el `{}` del bloque `id="datos"` por tus datos. No cambies nada más. Si un texto lleva `</`, escribilo `<\/`.
4. Comprobá que los datos sean un JSON válido. Después releelos uno por uno con la página a la vista: cifras, unidades, «mayor» y «menor», y nombres de columnas.
5. Pasale los datos a `verificador-clinico`, si está disponible. Corregí lo que marque.
6. Abrilo si podés. Si arriba dice **«Este dibujo no está listo»**, corregí lo que indica la lista antes de entregarlo. Que no aparezca ese aviso solo significa que está completo, **no que los datos sean correctos**: para eso es el paso 4.
7. Borrá las imágenes temporales que hayas creado. En `Dibujos` queda solo el dibujo.

## Entregarlo
1. Si la cuenta de Ronda está conectada en vivo, subí el HTML completo al buzón del teléfono con `ronda_guardar_dibujo` (`titulo`, `tipo`, `codigoTema`, `resumen`, `fuenteExacta`, `html`) para que el estudiante también pueda abrirlo desde Ronda Web (`Tu Tutor con IA → Esquemas de Dibujante`).
2. Mandá el archivo con dos líneas: qué va a ver y qué pregunta tiene que poder contestar. No repitas el contenido en el chat, porque está tapado para que lo intente.

Después pedile que **te lo explique sin mirar**. Si falla una parte, volvé a esa parte de la lectura. Para seguir con el tema, pasá a `tutor-medico`; para practicarlo otro día, a `generador-refuerzos`.

El dibujo interactivo queda disponible en tu buzón de Ronda para repasar, pero no suma puntos ni registra resultados en tu puntaje.

## Formato de los datos

Común a todos:

| Campo | Qué lleva |
|---|---|
| `tipo`, `titulo` | Obligatorios. Título corto |
| `bajada`, `antes` | Opcionales: una frase, y qué intentar en papel |
| `clave` | Opcional: `{"t": "...", "f": "p. 81"}`, lo que no se puede olvidar. Se ve sin destapar: que no regale la respuesta |
| `preguntas` | Una a tres: `t`, `opciones`, `correcta` (la primera es 0), `explica`, `pista`, `f` |
| `diferencias` | Lista de `{"t", "f"}` |
| `figura` | Dónde está la figura original |
| `fuentes` | Lista: institución o autor, título, edición y año |

Un dato siempre es `{"t": "texto", "f": "página"}`. Para resaltar, `**así**`. En cada bloque, `pista` es la pregunta que se lee antes de destapar: que no regale la respuesta.

- **`algoritmo`**: `nodos`. Un paso es `{"t", "pista", "items"}`. Una decisión es `{"decision", "ramas": [{"si", "pista", "items"}]}`, con dos o tres ramas.
- **`cuadro`**: `columnas` (de 2 a 4, `{"t", "sub"}`) y `grupos` de `{"t", "f", "filas": [{"t", "celdas"}]}`. La página puede ir en el grupo, en la fila (`f`) o en cada casillero (`{"t", "f"}`); si cada columna sale de otra página, va en el casillero, como en el ejemplo 7. Hasta diez palabras por casillero. Primero, las filas que más ayudan a distinguir. Un `~` en el nombre de la columna indica dónde cortar una palabra larga.
- **`causa`**: `cadena` de `{"porque", "t", "pista", "items"}`. `porque` explica el paso desde el anterior y falta solo en el primero.
- **`tiempo`**: `hitos` de `{"cuando", "f", "t", "pista", "items"}`.
- **`pasos`**: `ancho`, `alto`, `objetos` y `pasos`. Formas: `circulo` (`x`, `y`, `r`), `caja` (`x`, `y`, `w`, `h`), `linea` (`a`, `b`), `texto` (`x`, `y`, `texto`) y `nube` (`n` puntos en `zona: [x, y, w, h]`).
- **`3d`**: `objetos` y `pasos`. Formas: `esfera` (`c`, `r`), `plano` horizontal (`c`, `w`, `h`), `linea` (`a`, `b`) y `texto` (`pt`, `texto`). Los puntos son `[x, altura, profundidad]`; que todo quede entre −5 y 5.

En `pasos` y `3d`, cada objeto lleva un `id`, y cada paso es `{"t", "pista", "items", "cambia": {"id": {"lo que cambia": "..."}}}`. Los cambios se acumulan de un paso al siguiente. De tres a seis pasos.

Colores: `teal`, `rojo`, `ambar`, `azul`, `violeta` y `gris`. Cada color significa una sola cosa.
