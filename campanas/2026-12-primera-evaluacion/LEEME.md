# Campaña «Llega a la evaluación con todo» (1.ª evaluación, 22-XI a 3-XII de 2026)

Una semana larga en Instagram y YouTube sobre lo que EduCanarias hace **para evaluar**: corregir por criterios, evaluar
con rúbrica y lista de cotejo, decidir la calificación de cada criterio, pasarla a Pincel y llegar a la sesión con los
documentos hechos.

> **Estado (21-XI-2026): YouTube subido y programado; Instagram, preparado para que Rayco lo programe.** Rayco vio los
> vídeos y dio por buena la voz. Las sesiones de evaluación son el **30-XI y el 1 y 2-XII**, así que todo sale antes,
> del 22 al 27-XI. Nada está subido al repositorio público. No hay CM: los vídeos se montan con la app grabada y la voz
> de Yerom, y YouTube se sube programado por la API (`promo/youtube/subir.mjs`). Instagram lo programa Rayco en Meta
> Business Suite con la carpeta `promo/evaluacion/instagram/` (una pieza por día, con su texto).

| Archivo | Qué es |
|---|---|
| Este `LEEME.md` | La idea, el calendario día a día, cómo se mide y lo que no se puede decir |
| [`instagram.md`](instagram.md) | 4 reels (guion), 2 carruseles (hechos), historias y los textos de cada publicación |
| [`youtube.md`](youtube.md) | El tutorial de la campaña («Sesión de evaluación», hecho), la lista de reproducción, los Shorts y qué se sube y cuándo |
| `instagram/` y `youtube/` | Las imágenes: 14 láminas, 4 portadas de reel y la miniatura del tutorial |
| `promo/evaluacion/` (repo de la app, fuera de git) | Los vídeos (`salida/`), las tomas, el guion de la voz y el manifiesto de YouTube (`youtube.json`) |

## La idea

**A quién**: docentes de Primaria, ESO y Bachillerato de Canarias que en una semana tienen exámenes por corregir, notas
por criterio que justificar y una sesión de evaluación. Este curso, además, con instrucciones nuevas (6-X-2026): sin
números en Primaria y ESO, sin pesos y sin medias por criterio.

**Qué les decimos**: *«Llega a la evaluación con todo.»* Y siempre, al lado: *«La calificación la pones tú.»*

**Por qué ahora**: es el momento del curso en que más duele. Y es donde EduCanarias tiene algo que las hojas de cálculo
y los cuadernos de siempre no tienen: viene hecho para la norma de este curso.

**Qué queremos que hagan**: crear la cuenta y **crear su grupo en el Cuaderno** (quien lo crea es quien se queda).

## Los pasos

El primer plan repartía cuatro pasos en cuatro semanas (hasta el 21-XII). Con las sesiones el 30-XI y el 1 y 2-XII, se
quedan en una: el paso de «Corregir» (reel 1) no se hizo y la campaña empieza en «Evaluar».

| Paso | Función que se enseña | Plan | Página de destino |
|---|---|---|---|
| **La norma** | Las instrucciones de este curso, en cinco láminas | | `/evaluacion-y-calificacion-canarias-2026-2027/` |
| **Evaluar** | Evaluar en el Cuaderno tocando la rúbrica o la lista de cotejo (novedad de noviembre) | Gratis: 1 grupo | `/cuaderno-de-evaluacion-por-criterios/` |
| **Decidir** | La calificación de cada criterio (último nivel, el mayor o el que más se repite), «Copiar para Pincel» y el Excel con las evidencias | Gratis | `/evaluacion-y-calificacion-canarias-2026-2027/` |
| **La sesión** | Informe de materia, plan de refuerzo y acta (plantillas) | Gratis | `/plantillas/` |

## Calendario

Reel y Short son **el mismo vídeo** vertical, publicado en los dos sitios el mismo día a las 15:00 (hora de Canarias).
El tutorial, el martes a las 18:00, como hasta ahora: seis días antes de la primera sesión.

| Día | Instagram (lo programa Rayco) | YouTube (subido y programado el 21-XI) |
|---|---|---|
| dom 22-XI | **Carrusel 1** · «La 1.ª evaluación, según las instrucciones» · Historia: la lámina 4, con enlace a la guía | |
| lun 23-XI | **Reel 2** · «Evalúa tocando la rúbrica» · Historia: «¿Con qué evalúas más?» (encuesta) | El mismo, como Short (15:00) |
| mar 24-XI | Historia: el tutorial nuevo, con enlace | **Tutorial**: «Sesión de evaluación: acta, informe y plan de refuerzo gratis» (18:00) |
| mié 25-XI | **Reel 3** · «Tu evaluación, lista para Pincel» · Historia: «¿Último nivel, el mayor o el que más se repite?» (cuestionario) | El mismo, como Short (15:00) |
| jue 26-XI | **Carrusel 2** · «¿Qué llevo a la sesión de evaluación?» | En «Comunidad», el tutorial de la sesión (a mano: no hay API) |
| vie 27-XI | **Reel 4** · «¿Qué llevo a la sesión de evaluación?» · Historia: enlace a las plantillas | El mismo, como Short (15:00) |
| dom 29-XI | Historia: cuenta atrás de la sesión, con enlace a las plantillas | |
| 30-XI a 2-XII | *Sesiones de evaluación* | |
| jue 3-XII | Historia: «¿Y el informe para cada familia?» y cierre | |

Lo que el primer calendario contaba y **no está hecho**: el reel 1 y los Shorts de recorte, los Shorts «¿Este
descriptor es oficial?», «La lista de cotejo» y «El plan de refuerzo, en Word y gratis», y los tutoriales 04, 05 y 06
del plan del CM. Detalle en [`youtube.md`](youtube.md).

## Qué está hecho y qué falta

| Pieza | Estado |
|---|---|
| Carrusel 1 y carrusel 2 (14 láminas) | **Hechos.** Los programa Rayco (el 1 cita la norma: leerlo antes) |
| Reel 2, reel 3 y reel 4 (9:16, 25 a 28 s, con voz, subtítulos y música) | **Hechos** el 21-XI y vistos por Rayco. Como Shorts, subidos y programados |
| Tutorial «Sesión de evaluación» (16:9, 2:47), con subtítulos, capítulos y miniatura | **Hecho** el 21-XI y visto por Rayco. Subido y programado: <https://youtu.be/FgQ0ohXxTr4> |
| Manifiesto de YouTube (títulos, descripciones, fechas) | **Subido** el 21-XI: `promo/evaluacion/youtube.json` (lo subido, en `youtube.subidos.json`) |
| Portadas de los 4 reels | **Hechas**, con capturas antiguas (la barra de la app ya tiene «Calendario»). En Instagram se puede elegir como portada el primer fotograma del vídeo |
| Textos de todas las publicaciones e historias | **Hechos**, en `instagram.md` y `youtube.md` |
| Reel 1 y Shorts de recorte | **Sin hacer**: se recortan de los dos tutoriales ya publicados |
| Shorts de la lista de cotejo y de «Descriptores» | **Sin hacer**: la toma de la lista de cotejo (`e3`) está escrita en `promo/evaluacion/tomas.mjs`, sin grabar |

Los vídeos se hicieron con la cuenta de demostración (grupo «2.º ESO B», datos ficticios): la app real grabada con
Playwright, las tomas de escritorio pasadas por Recordly, la voz de ElevenLabs («Yerom») y el montaje con HyperFrames.
La locución se comprobó por transcripción (coincide con el guion) y Rayco la dio por buena el 21-XI. En los reels, los planos
acelerados llevan la marca «×2»; en el tutorial la app va a velocidad real.

## Cómo se mide

Todos los enlaces llevan `utm_campaign=primera-evaluacion` (el tutorial, `sesion-de-evaluacion`), con
`utm_source=instagram` o `youtube` y `utm_medium` = `bio`, `historia`, `video` o `short`.

1. **Altas** con esas campañas (las ve Rayco). Es la cifra que cuenta.
2. **De esas altas, cuántas crean un grupo** en el Cuaderno y cuántas califican algo en diciembre.
3. Uso de lo que se enseña: evaluaciones con rúbrica o lista de cotejo, «Copiar para Pincel», descargas de las tres
   plantillas, informes para las familias.
4. En las redes: guardados y compartidos de los carruseles (más que los «me gusta») y retención de los reels.

El objetivo en altas se fija con Rayco con lo que trajeron las redes en las cuatro semanas anteriores. Repaso el
4-XII, y lo que funcione se repite en la 2.ª evaluación (marzo).

## Lo que no se puede decir en esta campaña

Además de la tabla general de `youtube/09-tutoriales/LEEME.md`:

| No decir ni enseñar | Lo que hay de verdad |
|---|---|
| «Te pone la nota», «corrige por ti», «evalúa sola» | El corrector **propone** el nivel de cada criterio; el docente lo revisa y decide. En la rúbrica y en la lista de cotejo, cada marca la pone el docente |
| Números en una pantalla de Primaria o ESO | Niveles: IN, SU, BI, NT, SB. Números, solo en Bachillerato (de 0 a 10, sin decimales) |
| «Media», «porcentaje», «peso» | No hay pesos. El criterio se decide con una de las tres reglas de la norma, y la elige el docente |
| «La lista de cotejo te calcula el nivel» | Enseña una sugerencia («4 de 6 · según la tabla, NT»); el nivel lo toca el docente |
| «Se sube a Pincel», «se pasa sola» | «Copiar para Pincel» copia la tabla para tenerla al lado |
| «Importa tu rúbrica de Excel», «escala de valoración» | Todavía no existen |
| «Descriptores oficiales» hablando de Bachillerato | Los hay en Primaria y ESO |
| «Corrige todos tus exámenes gratis» | Gratis, 5 páginas al mes; con Pro, 300 |
| «Informes para las familias gratis» | Uno de muestra; todo el grupo, con Pro |
| Citar las instrucciones de memoria | Solo lo que dicen las láminas del carrusel 1, con su punto. EduCanarias no es de la Consejería |

Y lo de siempre: datos ficticios, ninguna cifra de ingresos y solo dos precios, 9,90 €/mes o 79 € todo el curso.

## Para Rayco: lo que queda en tu mano

1. **Programar Instagram** en Meta Business Suite con `promo/evaluacion/instagram/` (cinco carpetas, una por día, con
   su `texto.txt`; las historias, en su `LEEME.txt`). Las historias con encuesta o enlace, desde el móvil el mismo día.
2. **El carrusel 1 cita la norma**: léelo lámina a lámina antes de que salga (dom 22-XI).
3. En YouTube Studio: pantalla final y tarjetas del tutorial, «vídeo relacionado» de cada Short, la lista «La 1.ª
   evaluación, paso a paso» la primera en la página del canal y la publicación de «Comunidad».
4. Si se hacen **el reel 1 y los Shorts que faltan** para después de las sesiones, o se dejan para la 2.ª evaluación.
