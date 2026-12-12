# YouTube · «Llega a la evaluación con todo»

El tutorial de la campaña, una lista de reproducción que ordena lo que ya hay y los Shorts (los reels 2, 3 y 4). El
calendario está en [`LEEME.md`](LEEME.md).

> **Estado (21-XI-2026): subidos y programados.** Rayco vio los vídeos y pidió adelantarlos: las sesiones de
> evaluación son el 30-XI y el 1 y 2-XII. Se subieron con
> `node promo/youtube/subir.mjs subir promo/evaluacion/youtube.json` (repo de la app); quedan privados hasta su hora.

## Qué cambió al mirar el canal

El primer borrador daba por nuevo el tutorial «Evalúa con tu rúbrica en el Cuaderno». El 21-XI ya estaban publicados
«Evalúa con tu rúbrica y tu lista de cotejo en el Cuaderno», «Primeros pasos», el de la programación didáctica, el del
calendario y los Shorts «Corrige 4 exámenes con el móvil» y «¿Quién es quién?».

| | Antes | Ahora |
|---|---|---|
| Tutorial de la campaña | «Evalúa con tu rúbrica en el Cuaderno» (1-XII) | **«Sesión de evaluación: acta, informe y plan de refuerzo»** (guion 02 de `youtube/09-tutoriales`), el martes 24-XI |
| Tutoriales 04, 05 y 06 del plan | 4, 9 y 15-XII | Sin hacer: no hay CM. Salen de este calendario |
| Quién graba y sube | El CM | Claude: app grabada, voz de Yerom y subida programada por la API |

## Lo que se sube y cuándo

Todo queda **privado y programado**: YouTube lo publica solo a su hora. Horas de Canarias.

| Cuándo | Qué | Archivo (`promo/evaluacion/salida/`) | Listas |
|---|---|---|---|
| lun 23-XI · 15:00 | Short «Evalúa tocando la rúbrica» (28 s) · <https://youtu.be/5jPl5by7vhY> | `EduCanarias-Reel-2-Evalua-tocando-la-rubrica.mp4` | Cuaderno del docente |
| mar 24-XI · 18:00 | **Tutorial** «Sesión de evaluación: acta, informe y plan de refuerzo gratis» (2:47), con miniatura, subtítulos y capítulos · <https://youtu.be/FgQ0ohXxTr4> | `EduCanarias-Tutorial-Sesion-de-evaluacion-16x9.mp4` | Documentos y plantillas · Corrección y evaluación |
| mié 25-XI · 15:00 | Short «Tu evaluación, lista para Pincel» (26 s) · <https://youtu.be/VegBJUTixi0> | `EduCanarias-Reel-3-Lista-para-Pincel.mp4` | Cuaderno del docente |
| vie 27-XI · 15:00 | Short «¿Qué llevo a la sesión de evaluación?» (25 s) · <https://youtu.be/_VHsXKjyuBQ> | `EduCanarias-Reel-4-Que-llevo-a-la-sesion.mp4` | Documentos y plantillas |

Los cuatro están además en la lista «La 1.ª evaluación, paso a paso» (pública, `PLHMW4ksCIDn8`, creada el 21-XI), con
los tres tutoriales ya publicados delante.

Lo que la API no hace y queda para Rayco, en YouTube Studio: la pantalla final y las tarjetas del tutorial, el «vídeo
relacionado» de cada Short, poner la lista la primera en la página del canal y la publicación de «Comunidad».

## Lista de reproducción «La 1.ª evaluación, paso a paso»

Se pone la primera en la página del canal hasta el 4-XII (a mano, en Studio). Orden:

1. Corregir exámenes por criterios con una foto (publicado)
2. Evalúa con tu rúbrica y tu lista de cotejo en el Cuaderno (publicado)
3. Cuaderno del profesor por criterios: notas, Pincel, Excel e informes (publicado)
4. **Sesión de evaluación: acta, informe y plan de refuerzo gratis** (24-XI)
5. Los tres Shorts de la campaña

Descripción de la lista:

```text
Todo lo que necesitas para la 1.ª evaluación en Canarias, en orden: corregir por criterios, evaluar con rúbrica y lista de cotejo, decidir la calificación de cada criterio, pasarla a Pincel y llegar a la sesión con el informe, el acta y el plan de refuerzo. Con las instrucciones de evaluación de 2026-27. EduCanarias es una herramienta independiente.
```

---

## Tutorial · Sesión de evaluación: acta, informe y plan de refuerzo

| | |
|---|---|
| **Serie y lista** | 5 · Documentos y plantillas (rosa). También en «Corrección y evaluación» y en la lista de la campaña |
| **Título** | `Sesión de evaluación: acta, informe y plan de refuerzo gratis` |
| **Miniatura** | «Llega a la *evaluación* con todo», con los tres Word que descarga la app · `youtube/miniatura-sesion-de-evaluacion.jpg` |
| **Duración** | 2:47 |
| **Plan** | Gratis: las plantillas, «Copiar para Pincel» y el Excel |
| **Publicar** | martes 24-XI, 18:00 |
| **`utm_campaign`** | `sesion-de-evaluacion` |
| **Pantalla final** | «Cuaderno del profesor por criterios» y «Evalúa con tu rúbrica y tu lista de cotejo» (a mano, en Studio) |

### Cómo quedó el guion

Sale del guion 02 de `youtube/09-tutoriales`, con tres cambios por lo que hay de verdad en la app:

- **Sin la línea de la copia al cerrar la evaluación**: la sesión de la cuenta de demostración es el 21-XII y la copia
  aún no existe; no se enseña lo que no se ve.
- **«Los datos de tu centro ya vienen puestos» pasa a «puedes poner ya tu centro, tu materia y tu grupo, o dejarlo en
  blanco»**: la cuenta de demostración no tiene centro en el perfil; vienen puestos el curso y el nombre.
- **El Word se enseña como hojas** (el documento que descarga la app, pasado a imagen), con el rótulo «El Word
  descargado»: en la grabación no hay Word abierto.

| Tiempo | Pantalla | Voz |
|---|---|---|
| 0:00 | Cabecera: «Llega a la sesión de evaluación con todo» | «Se acerca la sesión de evaluación. Hay que llevar las calificaciones, el informe de tu materia y, para quien no llega, un plan de refuerzo. Te enseño dónde está todo en EduCanarias. Y todo lo de este vídeo es gratis.» |
| 0:13 | Cuaderno → «2.º ESO B» → «Evaluación» | «Paso 1, las calificaciones. Si llevas el Cuaderno, ya las tienes: en la pestaña "Evaluación" está el nivel de cada criterio, alumno a alumno. Cada criterio se califica con la regla que has elegido tú. En Primaria y en la ESO, con niveles: sin números.» |
| 0:31 | «Copiar para Pincel» y «Descargar Excel» | «Con "Copiar para Pincel" copias la tabla, y la tienes al lado mientras pasas las calificaciones a Pincel. O te descargas el Excel, con una hoja por evaluación y las evidencias de cada criterio.» |
| 0:44 | Biblioteca → «Documentos» → «Evaluación» → informe de materia | «Paso 2, los documentos. En la Biblioteca, en "Documentos", filtras por "Evaluación" y ahí están las plantillas. El informe de materia lo prepara cada docente antes de la sesión: lo trabajado, cómo va el grupo con los criterios y qué medidas propones.» |
| 1:02 | «Descárgalo»: centro, materia y grupo → «Descargar Word» → las hojas | «Puedes poner ya tu centro, tu materia y tu grupo, o dejarlo en blanco. Lo que escribes aquí no sale de tu navegador. Pulso "Descargar Word", y listo. Este es el Word, con mis datos en la cabecera. Es una plantilla en blanco: la rellenas tú.» |
| 1:21 | «Acta de acuerdos de la sesión de evaluación»: qué incluye y el aviso | «Si llevas la tutoría, tienes el acta de acuerdos de la sesión. Recoge el seguimiento de los acuerdos de la sesión anterior y deja sitio para los nuevos, con responsable y plazo. Un aviso: no sustituye al acta oficial de la evaluación final, que se firma en Pincel Ekade.» |
| 1:46 | «Plan de refuerzo y recuperación individualizado»: qué incluye y la norma | «Y el plan de refuerzo. Las instrucciones de evaluación piden uno para el alumnado que no supera los criterios de una evaluación o tiene la materia pendiente. Esta plantilla trae lo que piden. Los criterios no alcanzados, las medidas, los instrumentos, el plazo y quién acompaña. Y debajo tienes la norma en la que se apoya, con el enlace al documento oficial.» |
| 2:12 | «Etapa» → «Descargar Word» → las hojas | «Eliges la etapa y lo descargas. Rellénalo en Word con lo de cada alumno. Los nombres no pasan por EduCanarias.» |
| 2:26 | «Compartir» → «Enlace copiado…» | «Y si le sirve a tu departamento, pulsa "Compartir": se copia un enlace a la plantilla en blanco.» |
| 2:33 | Cierre: «La calificación la pones tú» | «Las tres plantillas, "Copiar para Pincel" y el Excel son gratis con tu cuenta. Empieza gratis en educanarias.app. Y recuerda: la calificación la pones tú. ¡Hasta la próxima!» |

La frase sobre la norma del plan de refuerzo es la del guion 02, tal cual.

### Capítulos

```text
0:00 Qué llevar a la sesión de evaluación
0:13 Las calificaciones, listas para Pincel
0:44 El informe de materia
1:21 El acta de acuerdos, si llevas la tutoría
1:46 El plan de refuerzo y recuperación
2:26 Compártela con tu departamento
```

### Descripción

```text
Qué llevar a la sesión de evaluación y dónde está cada cosa: las calificaciones criterio a criterio, el informe de tu materia, el acta de acuerdos y el plan de refuerzo. Todo lo que sale en el vídeo es gratis.

▶ Pruébalo gratis (sin tarjeta): https://educanarias.app/?utm_source=youtube&utm_medium=video&utm_campaign=sesion-de-evaluacion

En este vídeo:
[capítulos]

Las plantillas, en Word y gratis:
· Informe de materia: https://educanarias.app/plantillas/informe-de-materia-sesion-de-evaluacion/
· Acta de acuerdos de la sesión: https://educanarias.app/plantillas/acta-de-la-sesion-de-evaluacion/
· Plan de refuerzo y recuperación: https://educanarias.app/plantillas/plan-de-refuerzo-y-recuperacion/
· Todas las plantillas: https://educanarias.app/plantillas/

Te puede servir:
· Evaluación y calificación en Canarias, curso 2026-27: https://educanarias.app/evaluacion-y-calificacion-canarias-2026-2027/
· El Cuaderno por criterios: https://educanarias.app/cuaderno-de-evaluacion-por-criterios/

«Copiar para Pincel» copia la tabla para tenerla al lado mientras pasas las calificaciones: no las sube a Pincel. El acta de acuerdos no sustituye al acta oficial de la evaluación final. Las plantillas son documentos de Word en blanco: las rellenas tú, y lo que escribes no pasa por EduCanarias.

En Primaria y ESO se califica con niveles (IN, SU, BI, NT, SB); en Bachillerato, de 0 a 10. Los datos del vídeo son ficticios y la app va a velocidad real. La calificación la pone siempre el docente.

EduCanarias es el asistente para docentes de Canarias: programaciones didácticas, situaciones de aprendizaje, pruebas, rúbricas y corrección con los criterios oficiales del currículo canario. Tú revisas y decides.
EduCanarias es una herramienta independiente.

Instagram: https://www.instagram.com/educanarias.app
Telegram: https://t.me/educanarias_app

#DocentesCanarios #LOMLOE #SesiónDeEvaluación
```

En el manifiesto, todas las URL llevan los mismos `utm` del enlace principal.

### Cuidado con

- **«Copiar para Pincel» copia la tabla; no la sube a Pincel.** No decir «se pasa sola», «se sincroniza» ni «se importa».
- Lo que dice la voz sobre la norma (plan de refuerzo), tal cual está en el guion. Si se cambia, que lo revise Rayco.
- Las plantillas son Word en blanco **sin IA**. No decir que «las rellena la IA».
- El acta de acuerdos **no es el acta oficial** de la evaluación final: se dice en el vídeo y en la descripción.
- El Excel y la tabla de Pincel llevan nombres: son los del grupo ficticio.

---

## Shorts de la campaña

Son los reels 2, 3 y 4 (guion en [`instagram.md`](instagram.md)), el mismo día que en Instagram.

| Día | Short | Estado |
|---|---|---|
| lun 23-XI | Evalúa tocando la rúbrica | **Hecho** (reel 2), programado |
| mié 25-XI | Tu evaluación, lista para Pincel | **Hecho** (reel 3), programado |
| vie 27-XI | ¿Qué llevo a la sesión de evaluación? | **Hecho** (reel 4), programado |
| sin fecha | Corrige por criterios con una foto | Sin hacer (reel 1: recorte de «Del examen a las notas») |
| sin fecha | ¿Este descriptor es oficial? | Sin hacer (habría que grabar «Descriptores» en una actividad sin rúbrica) |
| sin fecha | La lista de cotejo: tú marcas, tú decides el nivel | Sin hacer (toma `e3` escrita, sin grabar) |
| sin fecha | ¿Cómo decides la nota de cada criterio? | Sin hacer (recorte de «El Cuaderno de principio a fin», 2:09) |
| sin fecha | El plan de refuerzo, en Word y gratis | Sin hacer (se puede recortar del tutorial nuevo, 1:46) |
| sin fecha | Informes para las familias, uno por alumno | Sin hacer (recorte de «El Cuaderno de principio a fin», 3:21) |

Título y descripción de cada uno, con la plantilla de siempre:

```text
[El título del Short]. Empieza gratis: https://educanarias.app/?utm_source=youtube&utm_medium=short&utm_campaign=primera-evaluacion
#DocentesCanarios #Canarias #LOMLOE
```

El del reel 4 enlaza `/plantillas/` en vez de la portada. En «Vídeo relacionado» (a mano, en Studio): para los reels 2 y
3, el tutorial de la rúbrica o el del Cuaderno; para el reel 4, el de la sesión de evaluación.

## Pestaña «Comunidad»

No tiene API: la publica Rayco.

| Día | Publicación |
|---|---|
| dom 22-XI | Las láminas 2 a 6 del carrusel 1, con «¿Cuál de las cinco te ha cambiado más la forma de evaluar?» |
| jue 26-XI | El tutorial de la sesión de evaluación enlazado: «¿Tienes la sesión la semana que viene? Esto es lo que hay que llevar» |
