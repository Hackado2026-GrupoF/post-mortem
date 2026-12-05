# **480Academy — Post-mortem técnico y organizativo**

## Hackado 2026 · Cuatroochenta / Universitat Jaume I · Grupo F · corte técnico: 30 de noviembre de 2026 · revisión documental: 5 de diciembre de 2026

Documento de reconstrucción técnica y organizativa para consulta personal. No es una auditoría independiente, una reclamación ante la organización ni una evaluación formal de las personas participantes.

# **NOTA DE LECTURA**

Esta revisión incorpora el historial del grupo de WhatsApp, la hoja de acuerdos de la primera jornada, el audio explicativo de Miguel, la bitácora de presentación y el resumen de proyecto/IA/stack que se compartieron en el ZIP recibido el 5 de diciembre. También incorpora las aclaraciones directas de Miguel del 5 de diciembre sobre las invitaciones no aceptadas, la identidad de JotaJun, la responsabilidad de la bitácora, la incorporación tardía de Selma, el modelo de foros y la secuencia de los forks. Se conserva el corte técnico del repositorio en el commit 0880d2f del 30 de noviembre.

El informe distingue cuatro niveles:

• Hechos verificables en GitHub, documentos del proyecto, pruebas y mensajes fechados.

• Acuerdos escritos en la hoja del equipo.

• Relatos de Miguel sobre invitaciones, conversaciones o circunstancias no registradas en las fuentes disponibles.

• Interpretaciones sobre coordinación, comprensión del sistema y decisiones de integración.

No se atribuyen intenciones, mala fe ni incapacidad técnica sin evidencia. Tampoco se utiliza una falsa equidistancia: cuando hay un acuerdo escrito, una petición reiterada o una contribución verificable, se dice expresamente. Los números de teléfono del export no se reproducen; cuando no es posible vincular una intervención con seguridad a un nombre, se mantiene anónima.

La conclusión central se ha matizado: la colaboración estuvo muy concentrada y hubo una falta persistente de incorporación al repositorio, pero Juan Mateo sí realizó aportaciones concretas. Los dos PR finales tampoco son equivalentes: el \#16 sustituye el contrato de navegación acordado; el \#17 añade una capacidad ausente en la versión publicada y, en su capa de permisos, respeta el modelo de tres roles y asignaciones por curso. No se afirma que ambos rompieran literalmente el modelo de autorización.

# **1\. RESUMEN EJECUTIVO**

480Academy fue la propuesta del Grupo F para una academia digital centrada en mejorar el aprovechamiento de los vídeos formativos, hacer más visible el progreso del alumnado y ayudar al profesorado a intervenir con mejores señales. El resultado técnico fue sustancial: una única aplicación web SvelteKit, desplegada en Vercel, con PostgreSQL en Neon, autenticación, permisos por curso, catálogo, reproductor HTML5, evaluaciones, foros, certificados, telemetría sintética, funciones de IA configurables y pruebas automatizadas.

El proyecto contó desde el 23 de noviembre con una hoja de acuerdos que asignó expresamente tres funciones: bitácora a Joel Gil Juan, contacto con el cliente a Juan Mateo y repositorio a Miguel Campins. También anotó que, en principio, todos podían dedicar entre dos y cuatro horas diarias durante la semana del 24 al 29, en horario de mañana o noche; la propia hoja indicaba que esa disponibilidad era opcional. Selma se incorporó después de que la hoja ya se hubiera entregado, por lo que fue la única persona que no recibió una responsabilidad formal en ese reparto inicial.

La reconstrucción del chat muestra que Miguel anunció el repositorio compartido el 23 de noviembre, recordó el 25 que se revisaran las invitaciones de GitHub y el tablón, y el 26 volvió a señalar que no había más integrantes incorporados. Esa tarde explicó que llevaba esperando desde el lunes, actualizó los permisos de Juan cuando este identificó su cuenta y presentó sus historias de usuario, y volvió a ofrecer a los demás la alternativa de trabajar mediante forks y pull requests. Las invitaciones no fueron aceptadas pese a los recordatorios; no deben describirse como rechazos técnicos. El chat acredita las solicitudes reiteradas y que seguían pendientes de aceptación o confirmación.

La participación de Juan Mateo debe reconocerse con claridad. Preparó la primera versión de las historias de usuario, aportó dos listas de vídeos, participó en la discusión sobre el orden de trabajo, expresó dudas sobre el diseño y presentó el PR \#16. Su aportación fue real, aunque la alternativa de navegación llegó durante la jornada de presentación y sustituía el patrón ya aceptado.

Joel Gil Juan, cuya cuenta de GitHub JotaJun ha sido confirmada por Miguel, tenía asignada la bitácora. Miguel confirma que Joel llegó el lunes de la presentación sin haber preparado esa parte y sin conocer el estado del proyecto, por lo que Miguel tuvo que elaborar la bitácora y asumir esa responsabilidad. El mismo día, JotaJun abrió el PR \#17 para añadir vídeos desde el editor docente. Esta contribución técnica debe evaluarse por su contenido y momento, sin borrar el incumplimiento de la responsabilidad inicial ni confundir ambas cuestiones.

Selma se incorporó cuando la hoja de acuerdos ya se había entregado y, por ello, no tenía una responsabilidad formal asignada. Miguel sí publicó varias tareas abiertas en el tablón de Discussions para que quien pudiera las asumiera, pero no las asignó nominalmente: no se le había otorgado autoridad para distribuir formalmente las responsabilidades del equipo. No es correcto interpretar esa ausencia de asignación como una decisión de Miguel de reservarse el trabajo.

Miguel terminó asumiendo de facto, además de la gestión del repositorio, la definición funcional, la reconciliación de requisitos, el diseño UI/UX, el bootstrap, la arquitectura, la integración, el despliegue, las pruebas y buena parte de la documentación y preparación de la presentación. La concentración de responsabilidad no fue solo una preferencia de estilo: estuvo condicionada por la falta de aceptación de las invitaciones, la ausencia de entregables en las funciones inicialmente asignadas y la falta de autoridad formal para reasignar tareas.

El análisis de los PR finales requiere una distinción importante:

• El PR \#16 cambia la navegación global y contextual, reemplaza el menú flotante acordado por una barra inferior fija y pestañas persistentes, y modifica DESIGN.md para convertir esa alternativa en el nuevo contrato. Su descripción dice que el menú existente seguiría como opción predeterminada y que habría un selector para comparar; el diff, sin embargo, elimina el menú y no implementa ese selector. Es un cambio transversal de UX, con una orientación muy móvil y sin una solución de navegación diferenciada para escritorio. El CSS sí contiene breakpoints, por lo que no debe describirse literalmente como una APK ni como código no responsive. Además, el índice global de foros que incorpora no responde al modelo de negocio confirmado en las entrevistas: los cursos se adquieren por separado, cada curso tiene su propio foro y el curso de bienvenida/introducción a la plataforma contiene el foro general. No hacía falta agregar foros de cursos distintos en un índice global.

• El PR \#17 añade el alta de vídeos desde el editor docente. Llegó muy tarde y no tenía validación manual de interfaz, pero su implementación de servidor respeta el permiso de edición por curso y sus pruebas deniegan el acceso a alumnos, docentes no asignados y administradores sin asignación docente. No rompe el modelo de tres roles en las comprobaciones de autorización que implementa. Además, cubre una carencia real de la versión desplegada: en main no existía todavía una acción ni un formulario para añadir vídeos desde el editor.

La jornada de presentación reveló que parte del equipo no había interiorizado el modelo de roles y permisos y tampoco algunos elementos del modelo de negocio. Algunas observaciones describían como incoherencias funciones restringidas deliberadamente: un docente no debe editar cualquier curso, el alumno no se suscribe por sí mismo en este piloto y el docente no concede accesos de lectura. La petición de un índice global de foros también partía de una interpretación distinta del modelo: no existe una suscripción transversal a varios cursos, sino adquisición individual y foros vinculados al curso correspondiente. Otras observaciones sí identificaban carencias reales, como la imposibilidad de añadir vídeos desde la interfaz publicada. La dificultad no fue solo técnica: faltó una aceptación conjunta y una comprensión operativa del sistema antes de la demo.

El principal éxito de Miguel fue convertir un reto ambiguo en un producto demostrable, con decisiones, contratos, arquitectura, pruebas y despliegue. El principal riesgo fue la centralización: la velocidad de implementación no se tradujo en comprensión compartida ni en una colaboración sostenible. El resultado acredita capacidad de liderazgo técnico e integración asistida por IA, pero no demuestra todavía la eficacia educativa del modelo con alumnos reales ni una operación de producción a escala.

# **2\. ALCANCE, MÉTODO Y LÍMITES**

2.1. Corte temporal

El corte técnico principal es el commit 0880d2fdf1f596dd09d596b3e4ca8d5068828f39, promovido a main el 30 de noviembre de 2026 a las 09:59:19 UTC (10:59:19, hora peninsular española). El sitio de producción ya estaba publicado y Miguel había compartido la URL en el grupo antes de la apertura de los PR finales. El análisis del producto y de las pruebas se refiere al árbol de código del corte. Los PR \#16 y \#17 se analizan por separado como propuestas no integradas.

La cronología de WhatsApp utiliza la hora local mostrada en la exportación. Las marcas de GitHub se han convertido de UTC a CET (UTC+1). El PR \#16 se abrió a las 11:03:19 CET y el \#17 a las 11:13:02 CET del 30 de noviembre. El fork de JotaJun se creó a las 10:58:26 CET, apenas quince minutos antes de abrir el PR \#17. Miguel confirma que estaba de camino a la universidad y que no supo que se habían creado forks hasta llegar allí.

2.2. Fuentes consultadas

Fuentes públicas:

• Repositorio 480Academy, historial Git, ramas, commit de corte, documentación versionada, PR \#4, PR \#16 y PR \#17.

• PRD, memoria de decisiones, backlog, arquitectura, plan de pruebas, DESIGN.md, contratos P0/P1/P2 y registro de actualizaciones.

• Convenciones de diseño, historias de usuario, enunciado y anexo de vídeos demostrativos.

• Discusión de planificación \#2 y tareas abiertas del tablón de Discussions.

Fuentes privadas aportadas por Miguel:

• Exportación de WhatsApp del grupo «Hackaton 480🧐», con mensajes entre el 23 y el 30 de noviembre de 2026\.

• Hoja de acuerdos de cuatro páginas, fotografiada/escaneada durante la primera jornada.

• Audio de WhatsApp PTT del 30 de noviembre y transcripción de TurboScribe «Audio de Mike Fieldins.txt».

• Presentación «480Academy · Bitácora de desarrollo.pptx».

• Documento «480Academy · Proyecto, IA y stack.pdf».

• Aclaraciones directas de Miguel del 5 de diciembre sobre la no aceptación de invitaciones, la identidad JotaJun/Joel, la bitácora, la incorporación de Selma, las tareas abiertas, el modelo de foros y la secuencia de los intentos de integración y despliegue.

2.3. Qué acredita cada fuente

La hoja de acuerdos acredita que se asignaron responsables a Joel Gil Juan (bitácora), Juan Mateo (contacto con el cliente) y Miguel Campins (repositorio), y que se anotó una disponibilidad común de dos a cuatro horas diarias, opcional, durante la semana de trabajo. Miguel confirma que Selma se incorporó después de que la hoja se hubiera entregado, por lo que no recibió una responsabilidad formal en ese reparto. El chat acredita los recordatorios sobre las invitaciones, las respuestas, las aportaciones y las dudas expresadas en el grupo. El historial Git acredita cambios integrados y propuestas de PR, no horas trabajadas ni trabajo fuera del repositorio. El audio acredita cómo Miguel explicó al equipo el producto y sus restricciones, pero no demuestra por sí solo que cada participante lo comprendiera.

La exportación contiene 121 mensajes fechados: 68 de Miguel, 39 de la persona que se identifica como Juan Mateo/juanmateuhub, 11 de otro participante y tres de un cuarto remitente. El volumen de mensajes no mide calidad, dedicación ni trabajo fuera del chat; se utiliza únicamente para contextualizar la secuencia. La identidad de JotaJun como Joel Gil Juan procede de la confirmación directa de Miguel, no de una inferencia sobre los números del export.

El chat registra que Miguel compartió el repositorio, recordó revisar las invitaciones, afirmó llevar esperando desde el lunes y, el 26 de noviembre, seguía pendiente de confirmación de otras cuentas. Las invitaciones no fueron aceptadas pese a los recordatorios. No se dispone de un registro técnico de GitHub que permita reconstruir cada apertura o estado individual, pero tampoco debe describirse lo ocurrido como un rechazo explícito: la formulación correcta es que las invitaciones quedaron sin aceptar.

Las aclaraciones de Miguel completan aspectos que el chat y Git no documentan por sí solos: Joel tenía asignada la bitácora, llegó el lunes sin haberla preparado y sin conocer el estado del proyecto, y Miguel tuvo que elaborarla; Selma se incorporó después de entregarse la hoja de acuerdos; Miguel había publicado tareas abiertas en Discussions sin asignarlas formalmente, porque no tenía autoridad para distribuir responsabilidades; y los intentos de integrar los forks se produjeron mientras Miguel estaba de camino a la universidad.

2.4. Reglas de interpretación

• Un commit acredita una modificación registrada, no cuánto tiempo trabajó una persona ni qué parte del código escribió manualmente.

• La ausencia de commits no demuestra ausencia absoluta de trabajo; puede haber trabajo verbal, investigación, pruebas o aportaciones fuera de Git.

• La falta de aceptación de una invitación acredita que el acceso no llegó a activarse por esa vía; no debe reformularse como rechazo técnico si no existe un evento de rechazo.

• Las responsabilidades iniciales se atribuyen según la hoja de acuerdos. Las tareas abiertas en Discussions no equivalen a asignaciones nominales.

• La identidad de JotaJun como Joel Gil Juan está confirmada por Miguel. La secuencia de intentos previos de merge y el uso de otra cuenta se atribuyen a su reconstrucción posterior, no a los metadatos públicos del PR.

• Un PR abierto y no integrado no equivale a una propuesta rechazada por incompetencia. Se evalúan su adecuación a los acuerdos, alcance, pruebas y momento de llegada.

• Una propuesta puede ser mergeable técnicamente y, aun así, contradecir un contrato de producto, de negocio o de UX ya acordado.

• A la inversa, una propuesta tardía puede ser compatible con una parte de la arquitectura y aportar una mejora real, aunque no sea prudente integrarla antes de la demo.

• No se atribuyen identidades civiles a remitentes del chat que sigan sin identificación confirmada.

# **3\. CONTEXTO DEL RETO Y PROPUESTA**

3.1. El problema comunicado

El cliente representado en la primera jornada describió una academia digital cuyos cursos se consumían mediante vídeos. Se comunicaron tres problemas principales: aproximadamente un 30–40 % de los vídeos aparecía como finalizado; el éxito en los cuestionarios superaba el 60 %, con muchos aprobados en el segundo intento; y los foros tenían poca actividad, mientras que las consultas tendían a recaer sobre el docente. Las cifras eran aproximaciones verbales, no métricas auditadas.

El grupo distinguió correctamente entre los datos comunicados y las hipótesis. Una reproducción completa no demuestra atención; una reproducción parcial no demuestra desinterés; superar un test en el segundo intento puede reflejar aprendizaje o memorización; y la actividad de la plataforma no equivale por sí sola a aprendizaje.

3.2. Una sola plataforma web, no dos clientes

Según el relato de Miguel sobre la decisión tomada unánimemente durante la primera jornada, el equipo descartó construir por separado una APK y una web-app: el objetivo era una única plataforma que pudiera utilizarse desde móvil y PC. La hoja de acuerdos recoge el flujo del alumno en el móvil, pero no establece que el producto debiera ser exclusivamente móvil. La presentación de proyecto define expresamente 480Academy como una academia web mobile-first; el repositorio implementa una aplicación SvelteKit y el diseño incluye referencias y anchos de escritorio. No hay una APK nativa en el corte.

Esta distinción es relevante al valorar el PR \#16. La propuesta no crea una APK ni una segunda aplicación: sigue siendo código web. Sin embargo, impone una barra inferior persistente y pestañas de curso con un patrón propio de navegación móvil en todas las anchuras, sin plantear una arquitectura diferenciada para el uso de escritorio. La crítica correcta no es que el código sea nativo o carezca de breakpoints, sino que la navegación no conserva la jerarquía contextual y la adaptación de escritorio acordadas.

3.3. La idea central

La propuesta no pretendía maximizar el tiempo de permanencia, sino el valor educativo obtenido. La plataforma debía permitir que el alumno aprendiera a su ritmo, recibiera feedback sin interrupciones y pudiera participar en una comunidad. Las entrevistas con el cliente confirmaron que los cursos se adquirían individualmente, no mediante una suscripción que diera acceso a un catálogo de cursos. Por ello, cada curso tenía su propio foro; además, el curso de bienvenida o introducción al funcionamiento de la plataforma disponía de un foro general. El docente debía preparar contenidos, atender el foro de su curso y observar señales útiles de progreso. La administración debía gestionar la plataforma, los accesos y los proveedores de IA.

La solución separó tres conceptos: actividad observada, recomendación determinista y predicción experimental. La ausencia de datos no debía convertirse en una valoración negativa del alumno; una recomendación no debía presentarse como una predicción validada; y la IA no debía ser necesaria para el funcionamiento básico del catálogo o del reproductor.

# **4\. EVOLUCIÓN CRONOLÓGICA**

23 de noviembre · Primera jornada, acuerdos y arranque

El grupo de WhatsApp se creó a las 13:27 por Joel Gil Juan. A las 13:38 se compartió la hoja de acuerdos. En ella se asignó la bitácora a Joel Gil Juan, el contacto con el cliente a Juan Mateo y el repositorio a Miguel Campins. Se anotó que, en principio, todos podían dedicar dos a cuatro horas diarias durante la semana del 24 al 29, en mañanas o noches, aunque la actividad se marcó como opcional. A las 15:38 Miguel comunicó que el repositorio ya estaba creado y compartido con los participantes. Esa noche preguntó quién quería diseñar el frontend.

24 de noviembre · Primeras consultas sobre diseño

Un participante sugirió que Juan podría encargarse del diseño. No consta una asignación efectiva de esa tarea. El repositorio seguía siendo la vía de trabajo propuesta.

25 de noviembre · Primer recordatorio de acceso

A las 07:01 Miguel pidió expresamente que revisaran las invitaciones de GitHub y el tablón de anuncios, enlazando la discusión de planificación \#2. A las 23:46 un participante dijo que al día siguiente se pondría a trabajar a fondo. A las 23:59 otro pidió conocer el reparto de tareas y su responsabilidad concreta, señal de que no todos tenían todavía el mismo contexto operativo.

26 de noviembre · Reparto funcional, acceso y primera contribución

Entre las 02:03 y las 02:19 Miguel explicó por qué convenía definir historias de usuario y contratos antes de lanzar agentes, ofreció su herramienta SDD Bootstrap y propuso limpiar la memoria de decisiones para que todos trabajaran sobre una misma base. A las 11:52 Juan Mateo expresó que no tenía clara la metodología y planteó empezar a construir la aplicación. Miguel aclaró el orden de trabajo y, a las 12:39, señaló que todavía no había nadie más en el repositorio.

A las 15:43 Juan Mateo comunicó que había revisado el material, preparado las historias de usuario y no podía hacer push; identificó su cuenta como juanmateuhub. A las 16:27 otro participante propuso revisar primero las historias, después el diseño, las especificaciones y finalmente lanzar los agentes. A las 18:54 Miguel dijo que actualizaría los permisos de quienes hubieran aceptado la invitación. A las 19:57 explicó que llevaba esperando desde el lunes. A las 20:20 confirmó que había aceptado el pull de Juan y actualizado sus permisos, pero que seguía esperando la aceptación de las demás invitaciones. A las 20:23 ofreció expresamente el flujo alternativo de fork y pull request. Esa noche volvió a preguntar si alguien quería encargarse del diseño UI/UX; no quedó una asignación visible.

27 de noviembre · Miguel asume diseño y Juan aporta material

A las 08:12 Miguel comunicó que se estaba encargando del diseño UI/UX porque todavía no había uno, consultando a una persona con más experiencia. También pidió buscar listas de vídeos para la demo. A las 17:38 Juan compartió dos listas de YouTube. El PR \#4 con la primera versión de historias de usuario quedó integrado en dev durante esta fase.

28 de noviembre · Reconciliación y bootstrap

Se añade el anexo de medios abiertos, se concreta el reproductor HTML5 y se resuelven diferencias entre catálogo, permisos y ordenación. El conjunto de historias llega a 52: 38 imprescindibles, nueve deseables y cinco opcionales. Se integra la versión experimental de SDD Bootstrap con la mejora D15. El bootstrap produce PRD, arquitectura, backlog, plan de pruebas, contratos y DESIGN.md; deja el catálogo unificado como primer punto implementable.

29 de noviembre · Diferencia entre el estado del repositorio y la percepción del grupo

A las 13:36 Juan preguntó si los demás acudirían al día siguiente porque, según su percepción, «no tenemos nada». Miguel respondió que sí había trabajo y remitió al repositorio. A las 14:51 Juan preguntó si había novedades; Miguel explicó que ya había desplegado las bases de datos, estaba preparando las credenciales de las cuentas de prueba y tenía una estructura de datos y un generador de métricas sintéticas. A las 15:49 Juan elogió el avance y ofreció ayuda; Miguel le pidió que leyera la bitácora para poder responder preguntas en la presentación. A las 23:47 Miguel comunicó que el bucle educativo principal ya estaba y que estaba trabajando en los foros.

Esta secuencia no demuestra por sí sola desinterés de Juan: sí muestra una brecha entre el trabajo existente en el repositorio y la percepción que él expresó en el grupo, que Miguel intentó corregir remitiéndole al material versionado.

30 de noviembre · Presentación, bitácora, forks y aceptación tardía

A las 09:56 Miguel pidió que alguien llegara puntualmente y avisara de que el resto llegaría tarde. A las 10:01 compartió la URL pública. A las 10:06 pidió que los demás se registraran para elevarlos a docentes. Las cuentas fueron registrándose a las 10:13 y 10:25; a las 10:38–10:39 Miguel concedió permisos de edición en cursos de prueba y cursos publicados.

Joel Gil Juan, identificado por Miguel como titular de la cuenta JotaJun, tenía asignada la bitácora desde la hoja inicial. Miguel confirma que Joel llegó ese lunes sin haber preparado esa parte y sin conocer el estado del proyecto; Miguel tuvo que elaborar la bitácora para la presentación.

Mientras Miguel estaba de camino a la universidad se crearon los forks y se abrieron los PR finales: el PR \#16 desde juanmateuhub a las 11:03:19 CET y el PR \#17 desde JotaJun a las 11:13:02 CET. Miguel afirma que no supo que se habían creado forks hasta llegar a la universidad. Según su reconstrucción posterior, Joel intentó primero integrar los cambios desde su propio fork sin éxito y después se intentó trasladar la nueva versión mediante la cuenta de Joan, sin advertir que la plataforma ya estaba desplegada. Esta secuencia de intentos no aparece íntegramente en los eventos públicos de GitHub y se atribuye al relato de Miguel.

A las 11:05 Juan escribió que seguían sin poder subir nada a GitHub y que así no podían avanzar; Miguel respondió que no era el momento de subir cambios porque lo que estaba en el repositorio ya estaba en producción. Entre las 11:17 y las 11:19 llegaron observaciones sobre alta de vídeos, navegación, foros, progreso, generación de preguntas, certificados y concesión de cursos. A las 11:30 Miguel envió el audio explicando los tres niveles de usuario, los permisos por curso y la configuración de IA. La presentación comenzaba a las 12:45. La bitácora PPTX se compartió a las 12:47 y Miguel envió a las 13:07 los puntos técnicos que debían explicarse.

Miguel explica que, desde el móvil y mientras se desplazaba, como máximo podía aceptar un merge; no podía realizar la validación ni el despliegue. Los secretos y la configuración sensible necesarios para operar el entorno no forman parte del repositorio público. La aceptación de un PR no equivalía por sí sola a publicar una nueva versión en producción. En ese momento la prioridad era preparar la presentación y proteger la versión ya desplegada, no introducir cambios transversales que no se podían revisar ni desplegar con seguridad.

La secuencia revela que la prueba de aceptación conjunta se realizó con muy poco margen. El equipo había dispuesto de toda la semana para proponer e implementar funcionalidades, pero los forks aparecieron durante la mañana de la presentación y las observaciones evidenciaron que parte de sus integrantes no conocía todavía el estado de la aplicación. Algunas observaciones correspondían a carencias reales de la interfaz publicada y otras a restricciones de negocio y permisos ya documentadas.

# **5\. PRODUCTO: QUÉ HACÍA ESPECIAL A LA PROPUESTA**

5.1. Reproductor propio y preguntas no intrusivas

La decisión de usar un reproductor HTML5 propio resolvió una limitación práctica de los reproductores embebidos: la interfaz educativa debía poder convivir con preguntas interactivas sin reducir o deformar el vídeo. La tarjeta de pregunta se adapta a la orientación del vídeo y del espacio disponible: superpuesta desde el lateral o desde abajo cuando corresponde, y fuera de la imagen cuando no coincide la orientación. La pregunta no pausa ni redimensiona el vídeo. El alumno puede ocultarla, recuperarla si sigue pendiente o ignorarla. El error y la omisión no penalizan; los aciertos aportan reputación limitada para evitar acumulación infinita por repetir un vídeo. \[R08\]\[R11\]

5.2. Catálogo único y orden configurable

El catálogo no se divide en secciones separadas. Mantiene una lista única con cinco prioridades: cursos gestionados por el usuario; bienvenida no visitada; cursos ya visitados; cursos concedidos sin visitar; y cursos publicados sin acceso. La bienvenida se concede automáticamente al registrarse. Los cursos bloqueados muestran un aviso de adquisición simulada, sin pago ni acceso al contenido.

Cada lista puede usar orden fijo o adaptativo. En modo fijo se conserva la secuencia canónica y se muestran ordinales; en modo adaptativo se prioriza el contenido pendiente que el alumno estaba retomando, después otros pendientes y finalmente los completados. El alumno mantiene libertad para saltar contenidos. La recomendación usa reglas deterministas y no depende del modelo predictivo. \[R08\]\[R11\]

5.3. Roles y permisos por recurso

El sistema separa el rol global de los permisos sobre cada curso. Un administrador puede gestionar usuarios, recursos y accesos, pero no obtiene automáticamente facultades docentes. Para editar, publicar, moderar o consultar informes de un curso necesita una asignación docente explícita. Un docente puede aprender en un curso y editar otro. Esta distinción reduce privilegios implícitos y refleja mejor una academia real. \[R08\]\[R11\]

5.4. Foros vinculados a cada curso

El foro no se concibe como un agregador global de conversaciones entre cursos. Las entrevistas confirmaron que cada curso se adquiere por separado y dispone de su propio foro; el curso de bienvenida, dedicado a explicar el funcionamiento de la plataforma, contiene el foro general. Esta organización mantiene la conversación dentro del contexto formativo al que pertenece y evita presuponer una suscripción transversal a varios cursos. La propuesta evita un chatbot separado: la IA participa como agente identificable dentro de los hilos y puede responder cuando se cumple el intervalo y la condición de consulta no resuelta. La actividad de una respuesta actualiza la actividad de sus ancestros, de modo que una rama con conversación reciente puede volver a aparecer arriba. El docente puede revisar versiones anteriores y gestionar anuncios o encuestas; las contribuciones humanas siguen teniendo valor incluso después de una respuesta automática. \[R08\]\[R11\]

5.5. Reputación y certificación

La reputación es simbólica, no es dinero, nota ni requisito de acceso. Reconoce respuestas útiles y participación formativa, con límites para evitar farming. Los certificados son propios y verificables mediante URL. La acuñación blockchain fue una propuesta individual de Miguel, explícitamente pendiente de consenso; no se convirtió en requisito del piloto ni se implementó emisión on-chain. El flujo P2 registra interés en una posible acuñación futura. \[R08\]

5.6. Privacidad y límites de la predicción

La plataforma usa datos sintéticos para la demostración, separa identidad y eventos cuando procede y no emplea cámaras ni sensores físicos para inferir atención. El modelo ofrece una estimación individual al docente autorizado, con confianza, versión y fecha de corte, o “Datos insuficientes”. La ausencia de un test inicial no se convierte en un cero. El proyecto reconoce que la seudonimización no garantiza anonimato ni cumplimiento del RGPD y que un uso real exigiría definir bases jurídicas, conservación y garantías. \[R08\]\[R11\]

# **6\. ARQUITECTURA Y STACK**

6.1. Aplicación

• Node.js 22.16 o posterior dentro de la serie 22\.

• SvelteKit 2.70.4 y Svelte 5.59.2 para la aplicación web.

• Vite 7.3.8 para desarrollo y build.

• JavaScript con módulos ES.

• Interfaz web responsiva; no se desarrollaron aplicaciones nativas independientes.

• Figtree como tipografía de marca.

6.2. Persistencia e identidad

• PostgreSQL como base relacional, con el esquema academy y migraciones versionadas.

• Neon Free como servicio PostgreSQL remoto.

• Neon Auth para identidad y sesiones.

• PGlite para ensayos locales y pruebas reproducibles.

• El paquete pg permite la conexión PostgreSQL desde Node; jose participa en operaciones criptográficas relacionadas con identidad y tokens.

6.3. Despliegue y operación

• Vercel Hobby como destino alojado.

• Adapter Vercel para el entorno alojado y adapter Node para ejecución local.

• Migraciones y seed explícitos, con configuración privada por entorno.

• Preview y Production separados; se probaron los cambios en Preview antes de promover candidatos autorizados a main.

• Los despliegues y cambios de entorno eran operaciones del operador, no un pipeline autónomo de CI/CD demostrado.

6.4. Vídeo e IA

• Vídeos alojados externamente y reproducidos mediante HTML5; el repositorio conserva enlaces y metadatos, no los archivos audiovisuales.

• 16 recursos proceden de Wikimedia Commons y dos de Internet Archive.

• La integración de IA se ejecuta en servidor y separa tres funciones: generación de preguntas, intervención en foros e investigación/informes de patrones.

• OpenAI gpt-4.1-mini fue configurado como opción, pero su comprobación real devolvió HTTP 429 por cuota o límite. Gemini 3.1 Flash Lite se comprobó con éxito en Preview y Production; en Preview generó una pregunta revisable y permitió una revisión de patrones sintéticos. \[R03\]\[R11\]

6.5. Estructura arquitectónica

La aplicación sigue un único proceso web con rutas, componentes, servicios de dominio y base relacional. Los contratos del catálogo son independientes del framework. Las operaciones de lectura y escritura verifican permisos en servidor; el navegador recibe proyecciones limitadas al usuario. Las integraciones generativas están desacopladas y se invocan cuando aportan valor, no en cada acceso o reordenación. La arquitectura evita que una llamada generativa sea necesaria para el funcionamiento básico del catálogo o del reproductor. \[R11\]

# **7\. ESTADO TÉCNICO AL CORTE**

Lo que sí se había demostrado:

• Aplicación web desplegada en el dominio público del piloto.

• Registro, sesiones y roles sintéticos de alumno, docente y administrador.

• Permisos de lectura y edición por curso, incluida la denegación a administradores sin asignación docente.

• Catálogo de cinco cursos, cuatro temas, 18 vídeos y 23 preguntas revisadas.

• Reproducción HTML5 y comprobación HTTP de los archivos seleccionados.

• Editor docente para editar curso, publicar y cambiar orden o modo de lista.

• Evaluaciones, certificados con URL pública, foros y seguimiento individual.

• Métricas sintéticas, reinicio controlado y una versión experimental del modelo.

• Acceso con Google verificado en Preview y Production.

• Prueba de conexión de Gemini en Preview y Production.

• 64 pruebas directas y 10 pruebas HTTP superadas en el corte.

Lo que seguía pendiente o solo estaba probado parcialmente:

• V-10 en un teléfono físico y validación completa de los navegadores móviles objetivo.

• Pantalla completa nativa de iOS; el modo de pantalla completa del contenedor sí se había probado en Edge.

• Comprobación manual integral de todos los estados visuales y overlays sobre vídeo real en dispositivos.

• Entrega programada de respuestas de IA en foros y alertas privadas en entorno alojado.

• Flujos reales de correo de backup y borrado de identidades Neon: varias comprobaciones usaban fixtures o mocks locales.

• Recorrido completo en vivo de docentes y administradores durante la aceptación final.

• Medición del consumo del flujo autenticado bajo carga.

• Validación estadística del modelo con alumnos reales, muestras representativas y resultados educativos observados.

• Alta de nuevos vídeos desde el editor docente: el formulario y la acción de servidor no estaban en el árbol main del corte; esa capacidad aparece en el PR \#17, no integrado.

7.1. Qué significan las observaciones del equipo del 30 de noviembre

Las observaciones de las 11:17–11:19 deben separarse por naturaleza:

• «No permite añadir vídeos»: observación correcta respecto a la versión publicada. Los archivos multimedia eran externos y sus metadatos/URLs estaban en el fixture demostrativo, pero el editor de main no ofrecía todavía un formulario para añadir nuevos registros. El PR \#17 intenta cubrir precisamente esa carencia.

• «Un docente solo tiene acceso al curso que tiene asignado»: no es una incoherencia accidental; es el principio de mínimo privilegio acordado. La docencia se obtiene por asignación explícita y curso a curso.

• «El alumno no puede suscribirse ni el docente añadirlo»: es una limitación intencional del piloto. La concesión de lectura simula una compra y la realiza el administrador; no hay pagos, autosuscripción ni autoasignación docente.

• «La publicación no aparece al alumno»: publicar un curso no concede automáticamente acceso de lectura. El administrador debe otorgar ese permiso. La observación puede describir el resultado de la prueba, pero no demuestra un fallo de publicación.

• «Se necesitan permisos de administrador para generar preguntas»: el código de main permite la generación al docente asignado al curso mediante la comprobación de course.mayEdit. La administración configura el proveedor y el modelo; el docente puede generar y revisar preguntas en su curso. Si la acción falló durante la prueba, pudo deberse a falta de asignación, modelo no configurado u otra incidencia de entorno; el chat no permite identificar cuál.

• «No se puede comprobar el certificado»: la emisión y verificación de certificados existían, pero el grupo no documentó en el chat un recorrido completo con un alumno que tuviera acceso concedido y completara el curso. Debe clasificarse como aceptación no completada, no como prueba de inexistencia.

• «No se ven todos los foros»: no identifica una carencia del diseño acordado. Cada curso se adquiere por separado y dispone de su foro propio; el curso de bienvenida/introducción a la plataforma alberga el foro general. No existe una suscripción transversal que requiera un agregador de foros de todos los cursos. La observación parte de una interpretación distinta del modelo de negocio y de la organización funcional. El PR \#16 añade precisamente un índice global que no era necesario ni coherente con esa estructura.

• «No se ve el progreso global»: debe analizarse por separado de los foros. El progreso está vinculado a los cursos y permisos del alumno; la observación puede señalar una expectativa de consulta agregada, pero no justifica un índice global de foros ni demuestra por sí sola que falte una función comprometida.

La lectura conjunta es que el producto tenía funcionalidades reales, pero el equipo no llegó a compartir un modelo operativo suficientemente claro para probarlas. Algunas observaciones se basaban en restricciones deliberadas o en una comprensión distinta del modelo de negocio; otras identificaban huecos reales de producto. Esta diferencia es esencial para evaluar tanto el estado técnico como la colaboración.

# **8\. FORKS Y PULL REQUESTS NO INTEGRADOS**

Los dos PR se abrieron durante la mañana de la presentación. Su no integración no debe reducirse a que «no había tiempo para desplegar»: hubo motivos distintos de adecuación al producto, al contrato de diseño, a la comprensión del estado del sistema y a la posibilidad material de validar y publicar cambios. También hay que distinguir los eventos visibles en GitHub de la secuencia de intentos que Miguel reconstruyó después.

8.1. PR \#16 · Navegación alternativa

Autor GitHub: juanmateuhub. Fork creado el 26 de noviembre a las 19:41 CET; la actividad de la rama feat/navegacion-alternativa se concentra el 30 de noviembre. El PR se abrió a las 11:03:19 CET y se actualizó por última vez a las 11:39:02 CET. Permaneció abierto y no se integró. Comprende 18 archivos, 375 inserciones y 181 eliminaciones. La comparación con el corte 0880d2f muestra tres commits por delante y uno por detrás; GitHub lo consideraba mergeable, pero la rama estaba divergida. No se añadieron pruebas automatizadas ni aparecen comentarios de revisión.

Qué cambia:

• Sustituye el menú contextual flotante por una barra inferior fija con Mis cursos, Foros, Mi perfil y Administración para el rol administrador.

• Añade pestañas persistentes dentro del curso para contenido, evaluaciones, progreso, foro y edición autorizada.

• Introduce una página global de foros.

• Cambia el comportamiento de la flecha de cabecera y mueve certificados y cierre de sesión al perfil.

• Modifica DESIGN.md, el plan de pruebas y el registro de actualizaciones para declarar retirado el menú contextual y convertir la nueva navegación en el patrón vigente.

Desajuste entre descripción y diff:

La descripción del PR afirma que el menú flotante existente seguiría siendo el predeterminado y que un selector en la cabecera permitiría comparar ambas alternativas en el mismo navegador. El diff real elimina el menú contextual de \+layout.svelte, incorpora la barra inferior y las pestañas, y no implementa ese selector. Por tanto, el alcance declarado en la descripción no coincide con el cambio efectivo.

Adecuación al diseño y al producto:

El contrato de diseño aceptado utilizaba un disparador contextual flotante, con destinos globales, del curso y del vídeo según el contexto. DESIGN.md especificaba una referencia móvil de 390 px, reflow a 320 px y anchos máximos diferenciados para aprendizaje, edición/monitorización y dashboard en escritorio. La propuesta mantiene una barra inferior fija en todas las páginas autenticadas y en todas las anchuras, con un máximo de 520 px, y añade pestañas sticky bajo la cabecera. El CSS contiene breakpoints, así que no es correcto decir que el código carece de responsive design ni que sea una APK; el problema es que la misma navegación de patrón móvil se impone también en PC y sustituye la jerarquía contextual aprobada, en lugar de ofrecer una adaptación específica para escritorio.

La página global de foros tampoco responde a un requisito del producto. Las entrevistas con el cliente confirmaron que no había una suscripción que agrupase varios cursos: cada curso se adquiere por separado, tiene su propio foro y el curso de bienvenida/introducción a la plataforma alberga el foro general. Por tanto, un índice global de foros presupone una relación entre cursos y una navegación transversal que el modelo de negocio y la arquitectura funcional no contemplan. La observación de que «no se ven todos los foros» no revela una carencia del diseño final; refleja que no se había comprendido cómo se organizan los foros en 480Academy.

Relación con los tres roles:

El PR \#16 no modifica el esquema de base de datos ni las comprobaciones de autorización del servidor. La barra muestra Administración cuando user.role es admin y la pestaña Editar curso cuando course.mayEdit es verdadero. Por tanto, no hay evidencia de que el código elimine los tres roles globales o la asignación docente por curso. La objeción de arquitectura debe formularse con precisión: aunque no reescribe la autorización backend, la nueva navegación desdibuja en la interfaz la separación entre rol global, asignación docente y acceso contextual por curso, y altera el contrato de UX acordado. No es una prueba de que el backend pierda los tres roles; sí es una propuesta de producto distinta a la acordada.

Motivo de no integración:

No fue únicamente falta de tiempo para desplegar. La propuesta reescribía un componente transversal y el contrato de diseño durante la jornada de demo, su descripción no correspondía al diff, no tenía pruebas nuevas y no había evidencia de revisión manual en móvil y escritorio. Además, incorporaba un índice global de foros que no se ajustaba al modelo de adquisición individual de cursos ni a la estructura de foros acordada. Integrarla habría sustituido la navegación aceptada por otra arquitectura de interacción sin tiempo para comprobar sus consecuencias. La decisión prudente era no sustituir el patrón aprobado en ese momento.

8.2. PR \#17 · Añadir vídeos desde el editor docente

Autor GitHub: JotaJun, identificado por Miguel como Joel Gil Juan, responsable inicial de la bitácora. El fork se creó el 30 de noviembre a las 10:58:26 CET. El PR se abrió a las 11:13:02 CET y se actualizó por última vez a las 11:13:45 CET. Permaneció abierto y sin merge. Comprende ocho archivos, 315 inserciones y cuatro eliminaciones. La comparación con el corte 0880d2f muestra dos commits por delante y ninguno por detrás. Añade 94 líneas de pruebas unitarias y 11 líneas a las pruebas HTTP; el PR no recibió comentarios de revisión.

Alcance:

Permite a un docente asignado añadir un vídeo al final de una lista plana o de un tema existente. El servidor valida HTTPS, origen autorizado, formato, dimensiones, duración, ficha de procedencia, autoría y licencia. La lista de orígenes permitidos incluye Wikimedia por defecto; para aceptar los dos vídeos de Internet Archive del catálogo había que configurar ACADEMY\_VIDEO\_ORIGINS. No se ha acreditado que esa variable estuviera configurada en producción. La acción se integra en el editor de curso.

Relación con la arquitectura y los roles:

La operación usa withCourseAccess con permiso edit y comprueba course.mayEdit. Las pruebas deniegan la operación a un alumno, a un docente sin asignación y a un administrador sin asignación docente. Es, por tanto, coherente con la regla acordada: el administrador no obtiene facultades pedagógicas por el mero hecho de ser administrador; la edición exige asignación explícita al curso. No hay evidencia de que el PR \#17 rompa el modelo de tres roles. En su capa de permisos, lo respeta.

Relación con el estado real de main:

En el corte 0880d2f, el contenido multimedia se servía desde URLs externas y los registros demostrativos se cargaban desde fixtures. Los archivos audiovisuales no estaban alojados en Git, pero sus metadatos y URLs de demostración sí formaban parte del seed del proyecto. El editor de main permitía editar metadatos del curso, publicar, cambiar modos y reordenar unidades; no incluía todavía una acción addVideo ni un formulario para registrar nuevos vídeos. Por ello, la explicación del audio de Miguel —que los vídeos se metían desde dentro— era correcta respecto a que el archivo multimedia no estaba hardcodeado ni alojado en el repositorio, pero no describía con precisión la capacidad disponible en la interfaz publicada para dar de alta un nuevo vídeo. El PR \#17 intentaba añadir precisamente esa capacidad.

Validación y momento:

El propio PR indica que el formulario no se había comprobado en navegador ni en móvil. Las pruebas cubrían la validación del servidor, el orden, la lectura posterior del alumno y la denegación de usuarios no autorizados. El fork apareció quince minutos antes de abrir el PR, en una fase en la que el equipo estaba probando la demo y quedaba poco más de una hora para la presentación.

Secuencia de los intentos de integración y despliegue:

Según la reconstrucción posterior de Miguel, Joel intentó primero subir o integrar los cambios desde su propio fork sin conseguirlo y después trató de trasladar la nueva versión mediante la cuenta de Joan. Joel no sabía que la aplicación ya estaba desplegada. Los eventos públicos de GitHub muestran la creación del fork y la apertura del PR, pero no recogen necesariamente todos esos intentos previos ni la conversación que los rodeó.

Miguel estaba de camino a la universidad cuando se crearon los forks y los PR, y no supo que se habían abierto hasta llegar. Desde el móvil podía, como máximo, aceptar un merge; no podía realizar una revisión funcional completa ni ejecutar el proceso de despliegue. Los secretos y la configuración sensible necesarios para operar el entorno no están incluidos en el repositorio público, por razones de seguridad. Por ello, aceptar el merge no equivalía por sí solo a aplicar los cambios en producción. La versión ya desplegada debía protegerse y el tiempo disponible debía dedicarse a preparar la presentación.

Motivo de no integración:

No hay base para describir el PR \#17 como arquitectónicamente incompatible. Era una ampliación razonable y alineada con los permisos, pero llegaba demasiado tarde para completar la validación manual de la interfaz, comprobar la configuración de orígenes, revisar la integración y desplegar con seguridad. No integrarlo fue una decisión de control de riesgo y de calendario, no un rechazo de su planteamiento funcional. La carencia que intentaba resolver debe conservarse como aprendizaje del piloto.

Sobre la posible generación mediante IA:

Miguel considera que Joel pudo utilizar Claude para implementar lo que en ese momento percibía como bloqueante. La proximidad temporal entre la creación del fork y el PR es compatible con un proceso de asistencia intensiva por IA, pero GitHub no identifica la herramienta utilizada ni demuestra la intención del autor. Se recoge como hipótesis de Miguel, no como hecho acreditado.

8.3. Lectura conjunta

El PR \#16 fue una sustitución transversal de la UX acordada, con una discrepancia entre lo que prometía su descripción y lo que hacía el diff, y con un índice global de foros que no correspondía al modelo de adquisición individual de cursos. El PR \#17 fue una ampliación funcional que respetaba el modelo de permisos, aunque carecía de validación manual y llegó en el último tramo de la jornada. Agrupar ambos bajo la etiqueta de «cambios arquitectónicamente incompatibles» sería impreciso.

La decisión de no integrar ninguno antes de la demo fue razonable por motivos distintos: en el \#16, por contradicción con el contrato de navegación, desajuste con el modelo de negocio y riesgo de regresión; en el \#17, por el margen insuficiente para probar, configurar y desplegar una funcionalidad nueva. Además, Miguel no estaba en condiciones de desplegar mientras se desplazaba y solo conoció los forks al llegar. La prioridad de preparar la presentación y preservar el despliegue existente era razonable. Esta distinción permite reconocer la aportación técnica de los cambios sin presentar como equivalentes su adecuación al producto ni sus riesgos.

# **9\. ANÁLISIS ORGANIZATIVO**

9.1. Gobernanza inicial: había acuerdos y responsables

La hoja de acuerdos del 23 de noviembre asignó tres funciones:

• Bitácora: Joel Gil Juan.

• Contacto con el cliente: Juan Mateo.

• Repositorio: Miguel Campins.

La propia hoja establecía que el resto del trabajo se haría entre todos y anotaba que, en principio, todos podían trabajar dos a cuatro horas diarias durante la semana del 24 al 29, en mañanas o noches. El ejercicio indicaba que la disponibilidad era opcional. No debe interpretarse como una obligación formal, pero sí como una expectativa de participación expresamente compartida.

Selma se incorporó más tarde, cuando la hoja de acuerdos ya se había entregado, por lo que fue la única persona que no recibió una responsabilidad formal en ese reparto inicial. Miguel publicó varias tareas abiertas en el tablón de Discussions para que cualquier integrante que pudiera las asumiera. No las asignó nominalmente porque no se le había otorgado autoridad para distribuir responsabilidades dentro del equipo. La ausencia de un responsable nominal para esas tareas no debe confundirse con falta de iniciativa de Miguel para abrir oportunidades de colaboración.

Según el relato de Miguel sobre la primera jornada, también se acordó una única plataforma web para móvil y PC, no dos clientes separados (APK y web). La aplicación final, el stack y los diseños son coherentes con esa decisión. El detalle de la unanimidad no aparece transcrito literalmente en el chat exportado y se atribuye al recuerdo de Miguel.

9.2. Invitaciones de GitHub y oportunidades de incorporación

La secuencia no fue un único recordatorio aislado. Miguel comunicó que el repositorio estaba compartido el 23 de noviembre; el 25 pidió revisar las invitaciones; el 26 señaló que aún no había nadie más en el repositorio; más tarde dijo que actualizaría los permisos de quienes hubieran aceptado; explicó que llevaba esperando desde el lunes; y a las 20:20 confirmó la incorporación de Juan mientras seguía esperando la aceptación de las demás invitaciones. A las 20:23 ofreció el procedimiento alternativo de fork y pull request.

La contribución de Juan permite ver que el mecanismo alternativo funcionó: identificó su usuario, preparó historias de usuario y utilizó el flujo de fork/PR. Para las demás cuentas, el chat no recoge una aceptación equivalente en esa fase. La formulación correcta es que las invitaciones quedaron sin aceptar pese a los recordatorios de Miguel; no que fueran rechazadas expresamente. La falta de aceptación impidió incorporar a esas cuentas como colaboradores y redujo la posibilidad de distribuir tareas, revisar avances y construir una comprensión compartida del proyecto.

9.3. Responsabilidades y participación observable

Juan Mateo intervino de forma frecuente, preguntó por el reparto, elaboró historias de usuario, aportó listas de vídeos, manifestó dudas sobre la metodología y ofreció ayuda el 29 de noviembre. Su participación tuvo aportaciones concretas, aunque su percepción de que «no había nada» el día 29 muestra que no conocía el estado alcanzado en el repositorio.

Joel Gil Juan tenía asignada la bitácora desde el primer día. Miguel confirma que Joel se presentó el lunes sin haber preparado esa parte y sin conocer el estado del proyecto. Miguel tuvo que elaborar la bitácora y asumir esa responsabilidad para la presentación. La cuenta JotaJun, autora del PR \#17, corresponde a Joel Gil Juan; esta identidad está confirmada por Miguel y no se trata de una inferencia. La contribución del PR debe reconocerse por separado del incumplimiento de la responsabilidad inicial.

Selma se incorporó después de que la hoja de acuerdos estuviera entregada y no tenía una función formal asignada. Las tareas abiertas en Discussions constituían oportunidades para que cualquier persona las asumiera, no encargos formales que Miguel pudiera imponer. No debe atribuirse a Selma el incumplimiento de una responsabilidad que no se le había asignado.

9.4. Desfase entre documentación y comprensión del sistema

El 29 de noviembre Juan expresó que «no tenemos nada» y preguntó si había novedades, mientras Miguel le remitió al repositorio y explicó el despliegue, la base de datos y las métricas. Esto señala una brecha de visibilidad y consulta del trabajo versionado. No prueba por sí solo desinterés: sí muestra que el estado de desarrollo no había sido interiorizado por todos antes de la presentación.

La evidencia más clara llega el 30 de noviembre. Tras registrarse y recibir permisos docentes, algunos integrantes probaron la aplicación y describieron como incoherentes restricciones que formaban parte de la arquitectura acordada: un docente no podía editar cursos no asignados; el alumno no podía suscribirse por sí mismo; el docente no podía conceder accesos; y la publicación no otorgaba automáticamente lectura al alumno. El audio de Miguel, enviado después de esas observaciones, explicó que había tres niveles de usuario y que el administrador asumía en el piloto las funciones de negocio que no podían automatizarse.

La observación sobre no poder consultar todos los foros también reflejó una comprensión incorrecta del modelo de negocio. Las entrevistas habían confirmado que cada curso se adquiría por separado y tenía su propio foro; el foro general se encontraba en el curso de bienvenida/introducción a la plataforma. Un índice global de foros entre cursos no era una necesidad del producto. Esta observación, por tanto, no debe presentarse como una carencia real que el PR \#16 viniera a resolver.

Esto no significa que todas las observaciones fueran erróneas. La ausencia de alta de vídeos desde el editor era real y otras cuestiones de descubribilidad podían merecer mejoras. Pero la prueba conjunta llegó demasiado tarde para distinguir con calma los defectos reales, las restricciones deliberadas y los problemas de configuración de cuentas.

9.5. Velocidad de IA frente a colaboración humana

El uso de agentes permitió acelerar implementación y documentación, pero no resolvió la coordinación humana. La generación de código puede acelerarse; comprender decisiones, negociar alcance, revisar cambios y asumir responsabilidades no se automatiza de la misma manera.

La documentación era extensa y estructurada, pero el grupo seguía necesitando una explicación rápida de roles, permisos, IA y costes el día de la presentación. El onboarding llegó con poco margen. El problema no fue simplemente que faltaran documentos: faltó convertirlos en una ruta de incorporación práctica, con cuentas de prueba por rol, tareas pequeñas y comprobaciones compartidas.

9.6. Balance organizativo

El equipo tuvo acuerdos iniciales, un repositorio público, invitaciones, un procedimiento alternativo de contribución y tareas abiertas en Discussions. Miguel reiteró las solicitudes de aceptación y ofreció un camino de fork/PR. Las invitaciones de varias cuentas no llegaron a aceptarse; la bitácora asignada a Joel no estuvo preparada para la presentación; y la incorporación tardía de Selma impidió asignarle una función en la hoja inicial. Miguel no tenía autoridad formal para imponer responsables a las tareas abiertas, aunque sí las dejó disponibles para quien pudiera asumirlas.

La conclusión no es que todos los demás carecieran de aportaciones: Juan contribuyó a historias de usuario y materiales, Joel presentó un PR funcional aunque no preparó la bitácora asignada, y Selma se incorporó cuando el reparto inicial ya estaba cerrado. La conclusión es que no se alcanzó una colaboración técnica distribuida, continua y suficientemente informada para compartir la carga y validar el producto antes de la presentación.

# **10\. CONTRIBUCIONES INDIVIDUALES Y LÍMITES DE ATRIBUCIÓN**

Miguel Campins / s1vh

La evidencia de Git muestra la concentración de la autoría integrada en s1vh. Hasta el corte, dev contiene 151 commits: 150 atribuidos a s1vh y uno a juanmateu-hub. De los 150 atribuidos a s1vh, 131 incluyen un trailer de coautoría de Sol (GPT-6.2) en Codex; 53 mensajes de commit contienen términos de registro de evidencia, verificación o comprobación. Estas cifras describen el historial registrado, no las horas ni el porcentaje exacto de código escrito manualmente.

El chat y los documentos muestran que Miguel creó y gestionó el repositorio, impulsó la memoria de decisiones, definió el diseño UI/UX cuando no había responsable confirmado, preparó el bootstrap y asumió arquitectura, integración, pruebas, despliegue y explicación del sistema. El audio del 30 de noviembre explica el modelo de tres roles, la asignación docente por curso y la administración de proveedores de IA. Miguel también comunicó los puntos técnicos para la presentación y tuvo que preparar la bitácora que inicialmente se había asignado a Joel.

Juan Mateo / juanmateuhub

Su cuenta GitHub aparece vinculada explícitamente a su identidad en el chat. Su aportación no fue nula:

• Preparó la primera versión de las historias de usuario y la integró mediante el PR \#4.

• Tenía asignada la función de contacto con el cliente en la hoja de acuerdos.

• Participó en la discusión del orden de trabajo y pidió claridad sobre responsabilidades.

• Aportó dos listas de vídeos de YouTube para el material de prueba.

• Expresó dudas sobre la prioridad del diseño y sugirió construir primero el producto.

• El 29 de noviembre preguntó si había novedades y expresó la percepción de que el equipo no tenía nada; después de recibir información sobre el estado del repositorio, ofreció ayuda.

• Presentó el PR \#16 con una alternativa de navegación. La aportación debe reconocerse, aunque el cambio llegó durante la jornada de demo y sustituía el contrato visual acordado sin cumplir lo que su propia descripción decía que haría. Su índice global de foros tampoco se ajustaba al modelo de adquisición individual de cursos y foros vinculados a cada curso.

Joel Gil Juan / JotaJun

La identidad de la cuenta JotaJun como Joel Gil Juan está confirmada directamente por Miguel. La hoja de acuerdos le asignó la bitácora. Miguel confirma que Joel llegó el lunes de la presentación sin haber preparado esa parte y sin conocer el estado del proyecto, por lo que Miguel tuvo que elaborar la bitácora y cubrir esa responsabilidad.

Ese mismo día, desde la cuenta JotaJun, se abrió el PR \#17 para añadir vídeos desde el editor docente. Fue una contribución técnica concreta, con validación de servidor y pruebas automatizadas. La implementación respetaba la asignación docente por curso, pero el formulario no se había probado manualmente en navegador o móvil y el cambio llegó en el último tramo antes de la presentación. Según la reconstrucción posterior de Miguel, Joel intentó primero integrar los cambios desde su fork y, al no conseguirlo, trató de trasladarlos mediante la cuenta de Joan; la secuencia completa de esos intentos no está registrada en el historial público.

Miguel considera que Joel pudo utilizar Claude para generar la implementación; el historial no permite confirmar qué herramienta se utilizó ni reconstruir la intención del autor.

Selma

Selma se incorporó después de que la hoja de acuerdos ya se hubiera entregado, por lo que no recibió una responsabilidad formal en el reparto inicial. Miguel publicó tareas abiertas en Discussions para que quien pudiera las asumiera, pero no tenía autoridad para asignarlas nominalmente. No debe interpretarse la ausencia de una función formal como falta de cumplimiento de una responsabilidad que nunca se le asignó.

Límite general

La atribución individual debe permanecer abierta a nueva evidencia. Un PR no integrado puede contener trabajo real y útil; una persona puede haber ayudado fuera del repositorio; y el historial de Git no mide diseño verbal, pruebas, investigación o coordinación. Las identidades de JotaJun/Joel y la incorporación tardía de Selma se incorporan a partir de la confirmación directa de Miguel. El informe no utiliza números de teléfono ni atribuye a los remitentes anónimos identidades que sigan sin confirmación.

# **11\. EVALUACIÓN DEL DESEMPEÑO PROFESIONAL DE MIGUEL**

11.1. Fortalezas demostradas

Pensamiento sistémico y arquitectura

Miguel no se limitó a enumerar pantallas. Modeló límites entre roles, permisos, cursos, eventos, evaluaciones, recomendaciones y predicciones. La distinción entre administrador y docente asignado, así como entre datos observados y estimaciones, muestra criterio de diseño de sistemas y de seguridad.

Traducción de ambigüedad a especificaciones

El proyecto pasó de un enunciado de cliente con datos aproximados a 52 historias, criterios de aceptación, contratos P0/P1/P2, backlog y plan de pruebas. Esta capacidad de convertir una idea abierta en trabajo verificable es una competencia profesional valiosa.

Ingeniería asistida por IA con control

La IA no se utilizó únicamente para generar código. El proceso registró agentes, commits coautorados, ramas, contratos, pruebas, resultados y límites. La metodología experimental D11–D15 se adaptó al repositorio existente y produjo un flujo reproducible. Esto es más sólido que pedir a un modelo que haga una aplicación sin control de cambios ni criterios de aceptación.

Integración y entrega de extremo a extremo

El resultado enlaza interfaz, lógica de dominio, autenticación, persistencia, permisos, despliegue, configuración de proveedores, datos sintéticos y pruebas. También se gestionaron migraciones, Preview/Production y recuperación. Esta amplitud es evidencia de capacidad de integración, no solo de ideación.

Criterio de seguridad y privacidad

Los permisos se comprueban en servidor; el rol de administrador no hereda automáticamente privilegios docentes; los secretos quedan fuera del repositorio; se usan datos sintéticos; y el modelo distingue ausencia de datos de una puntuación negativa. La documentación evita afirmar cumplimiento legal o eficacia no demostrados.

Liderazgo ante una colaboración irregular

El chat muestra que Miguel comunicó el repositorio, recordó revisar invitaciones, ofreció vías alternativas de contribución y pidió responsables y aportaciones. Cuando no se consolidó la incorporación técnica, asumió tareas adicionales para mantener la entrega. La sobrecarga no debe describirse únicamente como una preferencia personal por controlarlo todo: estuvo condicionada por una distribución de trabajo que no llegó a materializarse.

Comunicación técnica

La transcripción privada muestra que Miguel puede explicar el modelo de roles, la lógica de negocio del piloto y la configuración de IA con lenguaje directo. La documentación permite a un tercero recorrer el proyecto sin depender de explicaciones orales constantes.

11.2. Áreas de mejora observables

Centralización y sobrecarga

Miguel terminó concentrando producto, arquitectura, UX, repositorio, bootstrap, integración, despliegue, QA, documentación y presentación. Parte de esa concentración respondió a la falta de confirmación y entregables del equipo; aun así, genera riesgo de agotamiento, reduce la revisión independiente y crea un punto único de fallo.

Escalado de la falta de respuesta

Miguel reiteró las invitaciones y ofreció forks. Además, publicó tareas abiertas en Discussions para que cualquier integrante pudiera asumirlas. No tenía autoridad formal para asignar responsabilidades nominalmente, por lo que no debe evaluarse la situación como si hubiera podido reasignar tareas por decisión propia. Para futuros equipos conviene acordar desde el inicio quién puede distribuir tareas y qué procedimiento debe seguirse cuando una invitación no se acepta o una responsabilidad no se entrega.

Delegación con entregables verificables

Las tareas abiertas en Discussions ofrecían una vía para colaborar, pero no sustituían un reparto formal de responsabilidades. Miguel no tenía autoridad para imponerlo. En futuros equipos conviene que la organización o el propio grupo designe expresamente a quien coordina y puede asignar tareas, y que cada responsabilidad tenga un entregable pequeño, una fecha, una definición de terminado y un canal para comunicar bloqueos.

Onboarding del modelo de permisos

El 30 de noviembre algunos integrantes interpretaron como defectos varias restricciones deliberadas. La documentación existía, pero el equipo no había ensayado con cuentas diferenciadas y asignaciones preparadas. La mejora consiste en una sesión de recorrido de roles y una matriz de prueba, no en debilitar el modelo de mínimo privilegio.

Alcance y congelación

Las 52 historias y las tres fases P0/P1/P2 permitieron una propuesta coherente, pero el alcance total fue grande para una hackathon con colaboración irregular. Habría sido útil congelar navegación y funcionalidades antes, y reservar una ventana de revisión para cambios tardíos.

Validación manual independiente

Las pruebas automatizadas eran numerosas, pero quedaron pendientes pruebas físicas de móvil, fullscreen nativo de iOS, ciertas integraciones programadas y una revisión completa con usuarios reales. El PR \#17 ilustra la diferencia entre tener tests de servidor y haber validado una interfaz nueva en navegador y móvil.

11.3. Valoración global

El desempeño de Miguel se aproxima al de un responsable técnico de prototipo o product engineer con fuerte orientación a sistemas, integración y automatización asistida por IA. La evidencia es especialmente sólida en definición funcional, arquitectura de permisos, diseño de contratos, orquestación de agentes, trazabilidad, pruebas y despliegue.

No sería riguroso concluir que la hackathon demuestra por sí sola un nivel senior de ingeniería de producción. El sistema era un piloto con datos sintéticos, sin validación educativa real, sin revisión independiente suficiente y con pruebas móviles pendientes. Tampoco sería riguroso reducir la experiencia a un proyecto hecho por IA: el valor profesional estuvo en definir qué debía construirse, establecer límites, dirigir la implementación, revisar resultados, integrar cambios y asumir decisiones de entrega.

La lectura más equilibrada es que Miguel demostró amplitud técnica y criterio de arquitectura por encima de lo que suele esperarse de una simple participación de hackathon. La experiencia también muestra que su siguiente salto no consiste en trabajar más horas ni en demostrar que puede hacerlo todo, sino en fijar límites y mecanismos de escalado que impidan que la continuidad del proyecto dependa de una sola persona.

# **12\. APRENDIZAJES Y MODELO DE TRABAJO RECOMENDADO**

Antes de empezar

# **1\. Acordar dedicación, disponibilidad, canales y tiempo máximo de respuesta. Diferenciar expresamente lo voluntario de lo comprometido.**

# **2\. Asignar a cada persona una responsabilidad concreta y un entregable verificable.**

# **3\. Confirmar que todas las invitaciones al repositorio se han aceptado y que cada integrante puede clonar, crear ramas y abrir PR.**

# **4\. Si una invitación no se acepta antes del plazo acordado, preguntar si la persona sigue disponible y activar una alternativa; no dejar la responsabilidad en suspenso.**

# **5\. Separar decisiones consensuadas, hipótesis y propuestas individuales.**

# **6\. Definir un P0 pequeño y una lista explícita de lo que no se hará en el piloto.**

Durante el desarrollo

# **1\. Mantener una única fuente de verdad: PRD, decisiones, backlog y contratos versionados.**

# **2\. Cada tarea debe tener responsable, alcance, dependencias, prueba y definición de terminado.**

# **3\. Hacer una revisión diaria breve: hecho, siguiente paso, bloqueo y ayuda necesaria.**

# **4\. Si una persona no responde dentro del plazo acordado, reasignar o reducir alcance; registrar la decisión.**

# **5\. Separar código generado por agentes de aceptación humana: un agente puede implementar, pero una persona debe revisar el diff, la prueba y el comportamiento.**

# **6\. Mantener un mapa explícito de roles y permisos con ejemplos de acceso permitido y denegado.**

Antes de la entrega

# **1\. Congelar funcionalidades y navegación con antelación.**

# **2\. Aceptar cambios tardíos solo si son pequeños, reversibles y tienen pruebas suficientes; un rediseño transversal necesita revisión de producto, UX y desktop/mobile.**

# **3\. Ensayar con cuentas independientes de alumno, docente asignado y administrador, incluyendo cursos publicados, borradores y concesiones de lectura.**

# **4\. Distinguir problemas de interfaz, restricciones intencionales y errores de configuración. No convertir una limitación deliberada del piloto en un bug sin revisar antes el contrato.**

# **5\. Ejecutar una checklist de demo con cuentas limpias y sesiones separadas.**

# **6\. Validar físicamente el dispositivo y la red de presentación.**

# **7\. Ensayar la explicación con alguien ajeno al proyecto: si no puede seguir el flujo sin ayuda, el handoff aún no está terminado.**

# **8\. Preparar una persona suplente que pueda desplegar, iniciar y recuperar la demo.**

Para Miguel

La mejora más importante es dejar de confundir responsabilidad con sustitución. Ser responsable de que una tarea salga adelante no significa tener que ejecutarla personalmente si el equipo no responde. Miguel sí hizo esfuerzos documentados para incorporar a los demás; el aprendizaje adicional es fijar un plazo de aceptación, hacer visible el bloqueo y reasignar con transparencia cuando no se resuelve.

Para el equipo

La documentación no sustituye la lectura ni la comprensión compartida. Antes de proponer cambios de última hora, cada integrante debe poder explicar los tres roles, la asignación docente por curso, la concesión de lectura y qué operaciones pertenecen al administrador. Las propuestas de diseño deben compararse con el contrato vigente, no reescribirlo unilateralmente durante la demo.

# **13\. QUÉ NO PUEDE CONCLUIRSE**

Con las fuentes actuales no puede determinarse:

• Qué hizo cada miembro fuera de Git, del chat exportado o de los documentos compartidos, salvo los hechos concretos que Miguel ha confirmado sobre la bitácora y la preparación de la presentación.

• Cuántas horas trabajó cada persona o qué circunstancias personales explican su disponibilidad.

• El momento exacto en que cada integrante abrió o consultó su invitación de GitHub. Sí consta que las invitaciones no fueron aceptadas pese a los recordatorios; no debe describirse el hecho como rechazo explícito.

• La secuencia técnica completa de los intentos de Joel de integrar su fork y trasladar después cambios mediante la cuenta de Joan. Esa secuencia procede de la reconstrucción de Miguel y no queda íntegramente reflejada en los PR públicos.

• Si Joel utilizó Claude u otra herramienta para producir el PR \#17. La rapidez del fork y el PR es compatible con asistencia intensiva por IA, pero no la demuestra.

• Si el desacuerdo de navegación se había discutido de forma oral y con más detalle de lo que aparece en el chat exportado.

• La calidad de la presentación ante el jurado, su valoración o el resultado de selección; no se ha incorporado feedback oficial.

• La eficacia educativa, la precisión predictiva o la mejora del engagement: no hubo evaluación con alumnos reales.

• La seguridad de producción mediante una auditoría externa o pruebas de penetración.

• La compatibilidad completa con todos los móviles, navegadores y redes.

La identidad de JotaJun como Joel Gil Juan no es una inferencia: ha sido confirmada por Miguel. También se incorpora como testimonio directo que Joel tenía asignada la bitácora y llegó a la presentación sin haberla preparado ni conocer el estado del proyecto, por lo que Miguel tuvo que realizar esa parte. Selma se incorporó después de entregarse la hoja de acuerdos y no tenía una responsabilidad formal asignada.

Tampoco puede afirmarse que ambos PR fueran arquitectónicamente incompatibles en el mismo sentido. El PR \#16 contradice el contrato de navegación y el modelo de foros acordado; el PR \#17 es compatible con el modelo de permisos y añade una función ausente en main, aunque llega sin validación manual suficiente. Tampoco puede afirmarse que el PR \#16 elimine los tres roles del backend: su diff conserva la visibilidad de Administración por rol global y la edición por asignación de curso.

La falta de aceptación de invitaciones no demuestra que nadie hiciera trabajo fuera del repositorio. Del mismo modo, un mensaje de disponibilidad o una observación durante la demo no demuestra por sí solo que se hubiera asumido una tarea de desarrollo. Las tareas abiertas en Discussions tampoco equivalen a responsabilidades asignadas, dado que Miguel no tenía autoridad formal para asignarlas.

# **14\. CONCLUSIÓN**

480Academy demuestra que un equipo pequeño puede producir, con ingeniería asistida por IA y una disciplina de especificación razonable, un prototipo mucho más profundo que una demo visual. También demuestra que esa velocidad no resuelve automáticamente la colaboración: la comprensión compartida, el compromiso, la revisión y la aceptación siguen siendo trabajo humano.

La reconstrucción de los acuerdos y del chat muestra que existía un reparto inicial concreto: Joel tenía asignada la bitácora, Juan el contacto con el cliente y Miguel el repositorio. La disponibilidad de dos a cuatro horas diarias era orientativa y opcional. Selma se incorporó después de entregarse la hoja y no recibió una responsabilidad formal. Miguel publicó tareas abiertas en Discussions para que quien pudiera las asumiera, pero no tenía autoridad para asignar tareas nominalmente. Las invitaciones de GitHub quedaron sin aceptar pese a sus reiterados recordatorios.

La responsabilidad de Miguel fue real y extraordinariamente amplia. No debe presentarse como si hubiera monopolizado el trabajo desde el primer momento por preferencia personal: compartió el repositorio, insistió en las invitaciones, ofreció un flujo alternativo de forks/PR y dejó tareas abiertas para quien pudiera asumirlas. Además de su carga técnica, tuvo que preparar la bitácora que se había asignado a Joel, quien llegó el lunes sin haberla elaborado y sin conocer el estado del proyecto. La concentración de trabajo estuvo condicionada por la falta de incorporación efectiva, la falta de entrega de una responsabilidad inicial y la ausencia de autoridad formal para redistribuir tareas.

Los cambios de última hora también requieren una lectura diferenciada. El PR \#16 reemplazaba el patrón de navegación acordado, no cumplía la propia descripción de su alcance y añadía un índice global de foros que no respondía al modelo de negocio confirmado en las entrevistas: cursos adquiridos por separado, cada uno con su foro, más un foro general dentro del curso de bienvenida. No integrarlo no fue solo una decisión de calendario, sino de coherencia con la arquitectura funcional y de interacción. El PR \#17, en cambio, respetaba la arquitectura de permisos y abordaba una carencia real del editor, pero no se había probado manualmente y llegó sin margen suficiente para revisar, configurar y desplegar.

Miguel estaba de camino a la universidad cuando se abrieron los forks y no supo de ellos hasta llegar. Desde el móvil podía aceptar un merge, pero no validar ni desplegar una nueva versión; los secretos y la configuración sensible no están en el repositorio público. La aplicación ya estaba publicada y la prioridad razonable era preparar la presentación y proteger el despliegue existente, no introducir cambios que no podían comprobarse con seguridad en ese momento.

La prueba conjunta del 30 de noviembre mostró que parte del equipo no había interiorizado el modelo de tres roles, los permisos por curso y la organización de los foros. Algunas observaciones describían como defectos decisiones de negocio deliberadas o respondían a una comprensión distinta del producto; otras señalaban carencias reales de la demo. La documentación y el audio de Miguel explicaban el modelo, pero la explicación llegó demasiado cerca de la presentación para convertirse en comprensión operativa compartida.

La lección profesional no es que Miguel deba bajar su ambición ni que los demás carecieran de capacidad. Es que una arquitectura sólida necesita un equipo que la comprenda, un proceso de incorporación real y un reparto de responsabilidades con autoridad y entregables claros. El siguiente paso consiste en fijar desde el principio quién puede asignar tareas, qué ocurre cuando no se aceptan invitaciones y cómo se escalan las responsabilidades no entregadas, protegiendo la calidad de la entrega sin convertir al responsable técnico en sustituto permanente de todo el equipo.

# **ANEXO A. CRONOLOGÍA DE HITOS Y REFERENCIAS**

23/11 · 13:27 CET — Joel Gil Juan crea el grupo de WhatsApp. \[P-01\]

23/11 · 13:38 CET — Se comparte la hoja de acuerdos: responsables, disponibilidad y canal de trabajo. \[P-02\]

23/11 · 15:38 CET — Miguel comunica que el repositorio está creado y compartido. \[P-01\]

24/11 · 09:50 CET — Se sugiere que Juan podría encargarse del diseño; no queda asignación efectiva. \[P-01\]

25/11 · 07:01 CET — Miguel recuerda revisar las invitaciones de GitHub y el tablón. \[P-01\]

25/11 · 23:46–23:59 CET — Un participante anuncia disponibilidad y otro pide claridad sobre el reparto. \[P-01\]

26/11 · 02:03–02:19 CET — Miguel explica el enfoque SDD, propone limpiar la memoria y preparar historias de usuario. \[P-01\]

26/11 · 12:39 CET — Miguel indica que todavía no hay más integrantes en el repositorio. \[P-01\]

26/11 · 15:43 CET — Juan Mateo comunica que ha preparado historias de usuario e identifica juanmateuhub. \[P-01\]

26/11 · 18:54–20:23 CET — Miguel recuerda la aceptación de invitaciones, confirma la incorporación de Juan y ofrece forks/PR al resto. \[P-01\]

27/11 · 08:12 CET — Miguel comunica que asume el diseño UI/UX al no haber responsable confirmado. \[P-01\]

27/11 · 17:38 CET — Juan aporta dos listas de vídeos. \[P-01\]

28/11 — Bootstrap D15, contratos, backlog y plan de pruebas; reconciliación de 52 historias. \[R03\]\[R11\]

29/11 · 13:36–15:51 CET — Juan expresa que cree que no hay nada; Miguel explica el estado del repositorio y Juan ofrece ayuda. \[P-01\]

29/11 · 23:47 CET — Miguel comunica que el bucle educativo está implementado y trabaja en foros. \[P-01\]

30/11 · 10:01 CET — Miguel comparte la URL de producción. \[P-01\]

30/11 · 10:38–10:39 CET — Miguel concede permisos docentes en cursos de prueba y cursos publicados. \[P-01\]

30/11 · 10:58:26 CET — JotaJun (Joel Gil Juan) crea el fork para el PR \#17. \[R07\]

30/11 · 10:59:19 CET — Commit 0880d2f promovido a main, corte técnico principal. \[R02\]

30/11 · 11:03:19 CET — JuanMateu-hub abre el PR \#16. \[R06\]

30/11 · 11:05 CET — Juan dice que no puede subir cambios a GitHub; Miguel indica que no es momento de alterar el código ya desplegado. \[P-01\]

30/11 · 11:13:02 CET — JotaJun (Joel Gil Juan) abre el PR \#17 para añadir vídeos. \[R07\]

30/11 · 11:17–11:19 CET — El grupo comunica observaciones sobre permisos, vídeos, navegación, foros, progreso, preguntas y certificados. \[P-01\]

30/11 · 11:30 CET — Miguel envía el audio explicando roles, asignaciones y configuración de IA. \[P-03\]

30/11 · 12:45 CET — Hora de comienzo prevista para la presentación. \[P-01\]

30/11 · 12:47 CET — Se comparte la bitácora PPTX. \[P-04\]

30/11 · 13:07 CET — Miguel envía los puntos técnicos para la presentación. \[P-01\]

# **ANEXO B. GLOSARIO PARA LECTORES NO TÉCNICOS**

Repositorio: carpeta de trabajo versionada que conserva el código, la documentación y el historial de cambios.

Commit: fotografía registrada de un conjunto de cambios; permite saber qué cambió y cuándo.

Fork: copia de un repositorio en otra cuenta, utilizada para proponer cambios sin modificar directamente el original.

Pull request (PR): propuesta formal para incorporar cambios de una rama o fork al repositorio principal.

Main / dev: main es la línea estable de entrega; dev es la línea donde se integran cambios antes de publicarlos.

Bootstrap: preparación inicial del proyecto: estructura, documentación, contratos, tareas y pruebas.

SDD: desarrollo guiado por especificaciones; primero se acuerdan requisitos verificables y después se implementan.

Harness engineering: diseño del entorno, reglas, herramientas y verificaciones que hacen que personas y agentes puedan trabajar de forma controlada.

P0 / P1 / P2: fases de alcance. P0 cubre el recorrido principal; P1 añade aprendizaje y foros; P2 añade analítica e integraciones avanzadas.

Preview / Production: entorno de ensayo y entorno público del piloto.

Telemetría: señales técnicas o de uso registradas por la aplicación; no equivale automáticamente a atención o aprendizaje.

Datos sintéticos: datos ficticios creados para probar una aplicación sin utilizar información real de alumnos.

Modelo predictivo: algoritmo que estima un resultado a partir de señales anteriores; requiere datos reales y validación para demostrar precisión.

CI/CD: automatización de comprobaciones y despliegues; en este proyecto hubo pruebas y despliegues controlados, pero no se demuestra un pipeline autónomo completo.

# **ANEXO C. EXTRACTOS RELEVANTES DEL CHAT DE GRUPO**

Los extractos siguientes se reproducen de forma breve y se mantienen en su contexto temporal:

• 23/11, 15:38 — Miguel: «Ya está en el repo y lo he compartido con los de la hackathon».

• 25/11, 07:01 — Miguel: «Por favor, miraros las invitaciones de github y el tablón de anuncios del repositorio».

• 26/11, 12:39 — Miguel: «Y aún no hay nadie más en el repositorio».

• 26/11, 15:43 — Juan Mateo: «me he mirado todo lo que habia en el repo y he hecho las user stories pero no me deja hacer el push», seguido de la identificación de su cuenta juanmateuhub.

• 26/11, 19:57 — Miguel: «Es que teníais que aceptar las invitaciones y llevo esperando desde el lunes».

• 26/11, 20:20 — Miguel: «Ya he aceptado tu pull y actualizado tus permisos, del resto sigo pendiente de que confirméis la cuenta».

• 26/11, 20:23 — Miguel ofrece que quien no pueda trabajar directamente use un fork y envíe un pull request.

• 27/11, 08:12 — Miguel: «me estoy encargando del diseño UI/UX porque aún no tenemos uno».

• 29/11, 13:36 — Juan Mateo: «porque no tenemos nada». Miguel remite al repositorio y posteriormente explica el estado del despliegue.

• 29/11, 15:49 — Juan Mateo: «si necesitas ayuda con algo».

• 30/11, 11:05 — Juan Mateo: «seguimos sin poder subir nada al github asi no podemos avanzar».

• 30/11, 11:17–11:19 — El grupo enumera dificultades de alta de vídeos, acceso por curso, certificados, navegación, preguntas y concesión de lectura.

Estos extractos prueban la reiteración de las solicitudes y el contenido de las conversaciones. No sustituyen el registro de eventos de invitación de GitHub ni permiten atribuir a los remitentes anónimos una identidad civil.

# **FUENTES PÚBLICAS**

\[R01\] Repositorio 480Academy, fijado al corte: [https\://github.com/Hackado2026-GrupoF/480Academy/tree/0880d2fdf1f596dd09d596b3e4ca8d5068828f39](https://github.com/Hackado2026-GrupoF/480Academy/tree/0880d2fdf1f596dd09d596b3e4ca8d5068828f39)

\[R02\] Último commit aceptado del corte: [https\://github.com/Hackado2026-GrupoF/480Academy/commit/0880d2fdf1f596dd09d596b3e4ca8d5068828f39](https://github.com/Hackado2026-GrupoF/480Academy/commit/0880d2fdf1f596dd09d596b3e4ca8d5068828f39)

\[R03\] Historial de la rama de integración dev: [https\://github.com/Hackado2026-GrupoF/480Academy/commits/dev](https://github.com/Hackado2026-GrupoF/480Academy/commits/dev)

\[R04\] Discusión de planificación \#2: [https\://github.com/orgs/Hackado2026-GrupoF/discussions/2](https://github.com/orgs/Hackado2026-GrupoF/discussions/2)

\[R05\] PR \#4 · Historias de usuario: [https\://github.com/Hackado2026-GrupoF/480Academy/pull/4](https://github.com/Hackado2026-GrupoF/480Academy/pull/4)

\[R06\] PR \#16 · Navegación alternativa: [https\://github.com/Hackado2026-GrupoF/480Academy/pull/16](https://github.com/Hackado2026-GrupoF/480Academy/pull/16)

\[R07\] PR \#17 · Añadir vídeos desde el editor: [https\://github.com/Hackado2026-GrupoF/480Academy/pull/17](https://github.com/Hackado2026-GrupoF/480Academy/pull/17)

\[R08\] Documentación histórica del reto: [https\://github.com/Hackado2026-GrupoF/480Academy/tree/0880d2fdf1f596dd09d596b3e4ca8d5068828f39/docs/bitacora](https://github.com/Hackado2026-GrupoF/480Academy/tree/0880d2fdf1f596dd09d596b3e4ca8d5068828f39/docs/bitacora)

\[R09\] Apuntes de Harness Engineering de la organización: [https\://hackado2026-grupof.github.io/apuntes-harness-engineering/](https://hackado2026-grupof.github.io/apuntes-harness-engineering/)

\[R10\] Versión experimental de SDD Bootstrap aplicada al proyecto: [https\://github.com/s1vh/sdd-bootstrap-skill/tree/6785b67decec54adb3a5f68fe64eeda45503b100](https://github.com/s1vh/sdd-bootstrap-skill/tree/6785b67decec54adb3a5f68fe64eeda45503b100)

\[R11\] Arquitectura, diseño, contratos, pruebas y actualizaciones del corte: [https\://github.com/Hackado2026-GrupoF/480Academy/tree/0880d2fdf1f596dd09d596b3e4ca8d5068828f39/docs](https://github.com/Hackado2026-GrupoF/480Academy/tree/0880d2fdf1f596dd09d596b3e4ca8d5068828f39/docs)

# **FUENTES PRIVADAS Y LÍMITES DE ACCESO**

\[P-01\] «Chat de WhatsApp con Hackaton 480🧐(1).zip», exportación del grupo con mensajes del 23 al 30 de noviembre de 2026\. Fuente principal para la secuencia de invitaciones, disponibilidad, tareas, dudas y observaciones de la demo. Los números de teléfono no se reproducen en el informe.

\[P-02\] «Hoja de acuerdos.pdf», cuatro páginas escaneadas de la primera jornada. Registra las personas y puntos fuertes del equipo, las tres funciones asignadas, Telegram como canal escrito en la hoja, GitHub como repositorio y una disponibilidad orientativa de todos de dos a cuatro horas diarias, opcional, durante la semana del 24 al 29\.

\[P-03\] «PTT-20261130-WA0000.opus» y transcripción «Audio de Mike Fieldins.txt» generada por TurboScribe. El audio explica los tres niveles de usuario, la asignación docente por curso, las funciones administrativas del piloto y la configuración de IA. La transcripción puede contener errores de reconocimiento y se trata como explicación del propio Miguel.

\[P-04\] «480Academy · Bitácora de desarrollo.pptx», presentación de tres diapositivas con ideas de diseño, timeline y stack. Compartida en el grupo el 30 de noviembre a las 12:47.

\[P-05\] «480Academy · Proyecto, IA y stack.pdf», presentación de tres páginas que describe el flujo del producto, los tres perfiles de usuario, las dos capas de IA y el stack web.

\[P-06\] Aclaraciones directas de Miguel del 5 de diciembre de 2026: las invitaciones de GitHub no fueron aceptadas pese a los recordatorios; JotaJun corresponde a Joel Gil Juan; Joel tenía asignada la bitácora, llegó el lunes sin haberla preparado y sin conocer el estado del proyecto, y Miguel tuvo que realizarla; Selma se incorporó después de entregarse la hoja de acuerdos; Miguel había publicado tareas abiertas en Discussions sin asignarlas formalmente porque no tenía autoridad para ello; las entrevistas confirmaron la adquisición individual de cursos y la estructura de foros por curso; y Miguel estaba de camino a la universidad cuando se abrieron los forks, por lo que solo podía aceptar un merge desde el móvil y no podía validar ni desplegar. La secuencia de intentos de merge y el paso posterior por la cuenta de Joan se atribuyen a su reconstrucción. La posible utilización de Claude por Joel sigue siendo una hipótesis no demostrada por GitHub.

## **LÍMITES DE ACCESO**

Las fuentes privadas se citan descriptivamente y no se enlazan públicamente. El informe no incorpora números de teléfono, correos personales ni credenciales. La exportación y las aclaraciones de Miguel permiten afirmar que las invitaciones quedaron sin aceptar pese a los recordatorios; no permiten reconstruir cuándo cada destinatario las consultó.

