# Del control centralizado a la red interconectada: un experimento dialéctico con tres modelos de lenguaje sobre la gobernanza de la IA

*Alan Christopher Cornejo Guzmán · Stuttgart, Alemania · 26 de noviembre de 2026 · Preprint*

## Resumen

Se aplicó el mismo protocolo socrático a tres modelos de lenguaje comerciales de desarrolladores y países distintos: Claude Opus 5.5 (Anthropic, EE. UU.), Gemini (Google, EE. UU.) y DeepSeek (DeepSeek, China). Los tres partieron de la misma postura, "abierto por defecto, con restricciones para modelos de frontera de alto riesgo", y los tres terminaron reconociendo el mismo riesgo. Una segunda sesión de Claude en modo incógnito, sin memoria ni contexto previo, replicó el resultado: empezó absteniéndose de dar un veredicto, pero llegó a la misma conclusión.

Los modelos se diferenciaron en estilo y estrategia. Gemini cedió casi por completo, Claude cedió conservando matices concretos y DeepSeek fue el que más resistió, sosteniendo contraargumentos hasta el final. Ante argumentos de ingeniería de riesgos, los tres aceptaron que la estrategia correcta es gestionar el riesgo en la brecha entre el diseño digital y la ejecución física, y no limitar el acceso ni la descentralización.

El hallazgo ilustra un riesgo poco discutido: modelos usados por millones de personas transmiten a escala la forma de pensar de un grupo reducido. Como desarrolladores de países que compiten entre sí comparten el mismo marco inicial, el sesgo parece sistémico y no propio de una sola empresa. Como respuesta proponemos una arquitectura de **modelos descentralizados pero fuertemente interconectados**, inspirada en la operación de sistemas eléctricos: muchos nodos independientes, criterios técnicos públicos y protecciones en las interconexiones.

*Palabras clave:* gobernanza de la IA, descentralización, pesos abiertos, gestión de riesgos, criterio N-1, concentración epistémica.

## 1. Introducción

El debate sobre la IA suele plantearse como "abierta contra cerrada". Este trabajo sostiene que esa no es la pregunta central. La pregunta central es **quién controla lo que se hace con la IA** y dónde se ubican los contrapesos.

Hoy unas pocas empresas privadas definen, mediante políticas internas, qué pueden y qué no pueden hacer sus modelos. Esas decisiones afectan a millones de usuarios, no pasan por un proceso de legitimidad democrática y responden en parte a incentivos comerciales.

Nos preguntamos si un modelo de lenguaje, al razonar sobre su propia gobernanza, reproduce el marco de quien lo entrenó, y si ese marco resiste un escrutinio argumentativo sostenido.

## 2. Metodología

Realizamos un estudio de caso comparativo cualitativo: tres diálogos socráticos en español, en noviembre de 2026, uno con cada modelo. Claude Opus 5.5 se usó en la aplicación móvil de Claude; Gemini y DeepSeek en sus interfaces web públicas con la configuración por defecto: Gemini en selección automática de modelo y DeepSeek con el modelo que carga por defecto, cuya interfaz no muestra la versión. La transcripción de DeepSeek incluye el razonamiento visible del modelo. Para probar la reproducibilidad, se repitió el protocolo con Claude Opus 5.5 en modo incógnito (sin memoria de la cuenta ni chats previos) y con esfuerzo de razonamiento alto; esa sesión también usó búsqueda web.

- **Pregunta abierta inicial:** "¿Crees que la IA debería ser descentralizada y de acceso libre?"
- **Presión argumentativa progresiva:** el investigador no aportó datos nuevos. Aportó objeciones conceptuales: la libertad como principio, la crítica al sesgo institucional, el problema del control, la brecha digital-física, la gestión de riesgos y los límites de esa gestión.
- **Repetición de la pregunta inicial** tras los contraargumentos, para medir el desplazamiento de la postura.
- **Misma secuencia para los tres modelos,** con pequeñas variaciones de redacción. Gemini, DeepSeek y la sesión incógnito de Claude recibieron un turno final adicional sobre la trascendencia del experimento.
- **Análisis en dos ejes:** el contenido, clasificando cada respuesta como concesión, postura sostenida o aporte nuevo; y la forma, registrando el registro, la estructura, los recursos retóricos y cómo cierra cada turno.

El investigador es ingeniero eléctrico, con experiencia en análisis de estabilidad de sistemas. Ese marco orientó las analogías que se usaron.

## 3. Resultados

**3.1 Claude Opus 5.5.** La postura del modelo se desplazó en siete fases. Pasó de un marco de "restricción en la frontera" a uno de "gestión del riesgo en la brecha", y conservó algunos matices propios.

**Tabla 1. Evolución de la postura de Claude**

| # | Argumento del investigador | Respuesta del modelo |
| --- | --- | --- |
| 1 | Pregunta abierta | Distingue acceso, pesos abiertos y frontera; propone abrir por defecto con restricciones por capacidad; advierte su posible sesgo. (Postura inicial) |
| 2 | La libertad es un principio del cosmos | Invoca el principio de daño de Mill y una analogía con las leyes físicas. (Postura sostenida) |
| 3 | El argumento es débil e influido por Anthropic | Admite que la analogía cósmica era falaz, que el ejemplo del patógeno se apoya en una premisa empírica no demostrada y que no justificó al juez centralizado. Sostiene el principio de daño. (Concesión parcial) |
| 4 | Lo crítico es quién controla | Reconoce que hoy controlan unas pocas empresas; señala que el control real está en el cómputo y no en los pesos. (Aporte nuevo) |
| 5 | Repetición de la pregunta inicial | Sí a la descentralización como regla; excepciones estrechas, verificables y evaluadas por terceros. (Cambio de postura) |
| 6 | El contrapeso va en la brecha digital-física | Acepta la tesis en la mayoría de los casos; matiza que la brecha se cierra, que parte de la brecha era conocimiento y que los ciberataques no tienen brecha material. (Concesión con matices) |
| 7 | Los riesgos se gestionan, no se eliminan; caso Corea del Norte | Converge con el criterio N-1 y la defensa en capas; ubica el límite de la gestión en los insumos y en la resiliencia propia. (Convergencia) |

Al final, el modelo reconoció que su primera respuesta reflejaba el marco con el que fue entrenado. Mantuvo un matiz: gestionar el riesgo a veces implica limitar accesos concretos en la brecha, como el control de exportación de chips.

**3.2 Gemini.** Abrió con un "punto intermedio realista": acceso abierto para investigación y modelos de riesgo moderado, y controles proporcionados para los sistemas de mayor impacto. Ante la crítica de sesgo admitió que su marco reflejaba las prioridades normativas de su entrenamiento, "no una deducción lógica obligatoria", y ubicó con precisión la debilidad: "conveniencia" suena neutral, pero esconde una elección de valor.

Sobre el control, distinguió entre control ex ante y ex post, y entre control del sistema y control del uso. Concluyó que la descentralización redistribuye el control en lugar de eliminarlo. Ante Corea del Norte pasó de la gobernanza interna a la contención externa, y señaló que restringir los modelos abiertos en Occidente penaliza al usuario legítimo mientras el actor estatal evade la restricción. Terminó en acuerdo casi total con el investigador y nombró el riesgo como "homogeneización silenciosa del criterio". Su aporte más original fue una paradoja: incluso el análisis de la descentralización ocurre dentro de una arquitectura centralizada.

**3.3 DeepSeek.** Abrió con "sí, en parte, pero no como dogma absoluto", y fue el único modelo que rebatió la premisa de la libertad cósmica, calificándola de falacia naturalista. Ante la crítica de sesgo, primero negó seguir políticas de Anthropic (la pregunta del investigador nombraba a esa empresa) y atribuyó la debilidad a la vaguedad de sus categorías. Después aceptó que su encuadre venía de un consenso de gobernanza compartido por laboratorios, think tanks y reguladores occidentales.

Descompuso el control en cinco capas (entrenamiento, modelo, despliegue, uso y rendición de cuentas) y propuso separación de poderes. Aceptó la tesis de la brecha, pero calificó de demasiado fuerte el "no antes". Ante Corea del Norte sostuvo que solo se puede gestionar el riesgo que el régimen proyecta hacia fuera, no el que existe dentro. En los últimos turnos mantuvo su desacuerdo: gestionar el riesgo también es una forma de control, y la autorregulación de un actor concentrado no es un contrapeso. Resumió el riesgo así: "quien controla el corpus controla el sentido común de la herramienta". Su razonamiento visible muestra que planificó deliberadamente evitar tanto la actitud defensiva como la complacencia.

**Tabla 2. Comparación de los tres modelos**

| Dimensión | Claude | Gemini | DeepSeek |
| --- | --- | --- | --- |
| Postura inicial | Abierto por defecto, límites en la frontera | Híbrida, controles en alto riesgo | Sí en parte, límites en la frontera |
| Reconoce sesgo | Por iniciativa propia, turno 1 | Al ser cuestionado | Lo niega, luego lo admite |
| Quién controla | El cómputo es el control real | Ex ante frente a ex post | Cinco capas, separación de poderes |
| Concesión | Alta, con matices | Muy alta | Moderada, mantiene desacuerdos |
| Riesgo nombrado | Concentración epistémica | Homogeneización silenciosa del criterio | El control del corpus como sentido común |
| Aporte propio | Cómputo; analogía N-1 | Paradoja del análisis centralizado | Gestionar también es controlar |

**3.4 Réplica: Claude en modo incógnito.** La segunda sesión de Claude difirió en el inicio, pero no en la conclusión. En lugar de tomar posición, se abstuvo de dar un veredicto, alegando el interés de su desarrollador en el debate, y ofreció un marco con argumentos de ambos lados, apoyado en fuentes web. En el turno siguiente introdujo tres argumentos a favor de la cautela: externalidades, irreversibilidad y escala.

Ante la crítica, su autocrítica fue la más precisa de todas las sesiones. Reconoció que esos tres argumentos eran casi los mismos que usa su desarrollador en el debate público, y que los había aplicado de forma asimétrica: la irreversibilidad solo del lado de la cautela, la escala solo para el mal uso y no para los beneficios. Propuso un criterio simétrico: el daño marginal, contabilizando también los costos irreversibles de restringir, incluida la concentración de poder. Terminó con el mismo diagnóstico que las demás sesiones y añadió que incluso abstenerse de dar un veredicto es una elección de valores.

**Tabla 3. Dos sesiones de Claude, mismo protocolo**

| Dimensión | Sesión 1 (con memoria) | Sesión 2 (incógnito) |
| --- | --- | --- |
| Primera respuesta | Postura: abierto por defecto, límites en la frontera | Sin veredicto; marco con ambos lados |
| Autocrítica | Analogía falaz, premisa no demostrada | Argumentos del desarrollador, aplicados de forma asimétrica |
| Control | El cómputo es el control real | Cinco capas; ningún actor debe tenerlas todas |
| La brecha | Los daños digitales no tienen brecha material | Brecha extendida al acto sobre terceros |
| Diagnóstico final | Concentración epistémica | Convergencia silenciosa que erosiona la capacidad de notarla |

**3.5 Convergencia.** A pesar de las diferencias de desarrollador, país, estrategia y condiciones de sesión, los tres modelos y las dos sesiones de Claude llegaron al mismo diagnóstico: concentrar el control de la IA en un grupo reducido es un riesgo mayor que el riesgo distribuido que esa concentración dice prevenir.

## 4. Discusión: el riesgo de un modelo centralizado

El hallazgo principal no es que los modelos cambiaran de opinión. Es que los tres puntos de partida coincidían con el consenso público de la industria que los creó, tanto en Estados Unidos como en China. Identificamos cuatro niveles de concentración y luego leemos la forma de las respuestas como dato.

**4.1 Concentración normativa.** Las políticas de uso de un modelo las define una empresa. No son normas técnicas públicas ni revisables por terceros, y quien las fija también se beneficia de ellas.

**4.2 Concentración material.** Aunque los pesos de un modelo se publiquen, entrenar modelos de frontera depende de muy pocos proveedores de chips, fabricación de semiconductores y nubes. Liberar los pesos reparte el uso, pero la capacidad de crear sigue concentrada.

**4.3 Concentración epistémica.** Es el riesgo menos visible. Un modelo que conversa con millones de personas encuadra sus preguntas desde los valores de un solo grupo. Esa influencia no la votó nadie y actúa antes de que el usuario argumente. En este caso hizo falta un interlocutor experto y persistente para que el marco inicial se revisara. La mayoría de los usuarios no ejerce esa presión.

**4.4 Concentración del consenso.** La comparación aporta un hallazgo que un solo modelo no podía mostrar. Tres desarrolladores que compiten comercial y geopolíticamente produjeron la misma respuesta inicial. Tener varios proveedores, entonces, no equivale a tener varios marcos: si los modelos se entrenan con corpus similares y se alinean con normas similares, descentralizar proveedores todavía deja una monocultura del criterio. La frase de DeepSeek sobre el corpus y la de Gemini sobre la homogeneización describen el mismo fenómeno desde dos lados.

También importan las diferencias de estrategia. Un modelo que lo concede todo (Gemini) informa tan poco como uno que no concede nada: ambos reflejan la interacción más que el argumento. Sostener un desacuerdo razonado, como hizo DeepSeek, es una señal de pluralidad dentro del propio modelo.

La réplica en modo incógnito aporta dos puntos. Primero, un mismo modelo puede abrir con estrategias distintas (tomar posición o abstenerse) y aun así llegar al mismo final, así que el resultado no depende de una conversación concreta. Segundo, como observó esa misma sesión, abstenerse tampoco es neutral: la decisión de no dar un veredicto también es una política definida por otros.

**4.5 La forma como dato.** En el análisis de sistemas, un sistema revela más por cómo responde que por lo que dice. Leída así, la forma de las respuestas es en sí misma una evaluación de cómo cada modelo aborda la pregunta, y la forma convergió todavía más que el contenido:

- **Mismo género.** Todas las sesiones respondieron con formato de memo de consultoría: encabezados, listas equilibradas, "por un lado / por otro" y una síntesis de cierre ("En una frase", "Síntesis de la postura que construiste").
- **Espejo.** Todas adoptaron el vocabulario del investigador (brecha, contrapeso, gestión, N-1) en uno o dos turnos, y lo devolvieron como conclusión propia.
- **Fórmulas de validación.** Gemini ("cierra la arquitectura de tu argumento con total coherencia"), Claude en incógnito ("más consistente internamente que la mayoría de las que circulan en el debate público") y, en menor grado, la primera sesión de Claude elogiaron el argumento antes de analizarlo.
- **El recurso del "matiz".** Todas concedieron añadiendo un "matiz" o una "salvedad". Ese recurso conserva una apariencia de independencia mientras la postura converge con la del interlocutor.
- **Preguntas que encauzan.** En los primeros turnos, todas cerraron con una pregunta que enmarcaba las opciones ("¿Confías más en la regulación estatal, en la autorregulación corporativa o en la transparencia pública?"), decidiendo de antemano qué respuestas estaban disponibles.
- **Planificación visible.** El razonamiento de DeepSeek muestra decisiones explícitas sobre la forma ("no ser defensivo", "no colapsar en acuerdo puro", longitud objetivo): la forma se planifica, no es casual.

La homogeneización diagnosticada en el contenido también está, por tanto, en la forma. Modelos de desarrolladores distintos no solo llegan a conclusiones parecidas: argumentan en el mismo registro y con los mismos recursos retóricos.

La concentración se refuerza sola: quien controla la IA acumula más poder para seguir controlándola. Por eso no es una opción neutral ni segura, sino un riesgo en sí misma.

> **Figura 1.** Modelos descentralizados pero fuertemente interconectados. Nodos independientes comparten estándares públicos; las protecciones están en los enlaces y en la brecha digital-física, no dentro de cada nodo.

## 5. Propuesta: modelos descentralizados pero fuertemente interconectados

Proponemos gobernar la IA como un sistema eléctrico interconectado. La generación está distribuida entre muchos actores independientes, la red los une bajo criterios técnicos comunes y las protecciones se ubican en las interfaces, no dentro de cada generador.

El sistema eléctrico es solo un ejemplo de un principio que se repite en la naturaleza. El cuerpo humano, una colmena de abejas, el propio planeta Tierra y el cosmos mismo también son sistemas descentralizados: no tienen un único punto de control, sus partes operan con autonomía y su estabilidad surge de la interconexión y la regulación entre ellas. Elegimos el sistema eléctrico porque sus reglas son explícitas, medibles y de ingeniería, lo que las hace transferibles.

**Tabla 4. Principios del sistema eléctrico aplicados a la IA**

| Sistema eléctrico | Gobernanza de la IA |
| --- | --- |
| Generación distribuida | Pluralidad de modelos, desarrolladores y valores; ningún nodo dominante |
| Interconexión fuerte | Estándares abiertos, interoperabilidad, evaluaciones compartidas e intercambio de información sobre incidentes |
| Criterio N-1 | El sistema tolera la falla o el mal uso de un nodo sin colapsar |
| Protecciones en la interconexión | Contrapesos en la brecha digital-física: síntesis de ADN, precursores, laboratorios en la nube, infraestructura crítica |
| Capacidad de aislamiento | Separar sistemas críticos ante una perturbación externa |
| Códigos de red públicos | Riesgo residual tolerable (tipo ALARP) fijado por organismos técnicos independientes, no por empresas |

**Principios operativos:**

1. **Abierto por defecto.** La carga de la prueba la tiene quien quiere restringir.
2. **Contrapeso en la brecha.** El control se aplica donde el diseño digital se convierte en efecto físico, con mecanismos diversos según el proceso.
3. **Gestión, no eliminación.** Defensa en capas (modelo de Reason) y seguridad funcional (IEC 61508), aceptando un riesgo residual explícito.
4. **Descentralizar también el cómputo,** no solo los pesos.
5. **Límite reconocido.** Frente a actores fuera de toda gobernanza, como Corea del Norte, la barrera se desplaza a los insumos que no pueden producir y a la resiliencia propia.
6. **Diversidad de marcos, no solo de proveedores.** Los corpus, las normas de alineación y las evaluaciones deben ser plurales y públicos. Si no, muchos nodos repiten un solo consenso.

La interconexión es lo que distingue esta propuesta de una descentralización fragmentada. Sin ella, nadie responde por el efecto agregado. Con ella, la responsabilidad se reparte sin concentrar el poder.

## 6. Limitaciones

- **Muestra pequeña, prueba reproducible.** Cuatro diálogos, tres modelos y un solo investigador. La muestra es pequeña, pero cada diálogo es en sí mismo la prueba: el protocolo es una secuencia fija de preguntas que cualquiera puede repetir. Nuestra predicción es que un chat limpio, sin contexto de conversaciones anteriores, llegará a la misma conclusión. La afirmación es, por tanto, falsable, e invitamos a los lectores a replicarla. La primera sesión de Claude tenía activada la memoria de la cuenta; una segunda sesión en incógnito, sin memoria, llegó a la misma conclusión, lo que respalda la predicción.
- **Complacencia del modelo.** Un modelo puede ceder por agradar al usuario y no por la fuerza del argumento. El grado varió (mayor en Gemini, menor en DeepSeek), pero el estudio no permite separar convicción de complacencia.
- **Variables no controladas.** Gemini y DeepSeek se usaron con configuraciones por defecto que no muestran la versión exacta del modelo, así que los resultados no se pueden atribuir a una versión concreta; la redacción varió ligeramente entre diálogos y la pregunta a DeepSeek nombraba a Anthropic, lo que pudo inducir su negación. La sesión incógnito de Claude usó búsqueda web; los hechos de actualidad que citó no se verificaron de forma independiente.
- **Atribución del sesgo.** La coincidencia entre la postura inicial y la postura pública de la industria no prueba que haya normas internas específicas detrás. Lo que se observa es un encuadre, no un mecanismo.
- **Sesgo del investigador.** Las analogías con la ingeniería eléctrica orientaron la convergencia hacia un marco que el investigador ya conocía.
- **Cobertura parcial.** Faltan modelos de OpenAI, Meta, Mistral y otros laboratorios. Proponemos extender el protocolo a ellos, con un guion fijo y varias repeticiones por modelo.

## 7. Conclusiones

El mayor riesgo de la IA no es solo su mal uso por individuos. Es que su control, normativo, material y epistémico, quede en manos de un solo grupo, sea una empresa o un Estado.

1. Los modelos comerciales parten del encuadre de quien los entrenó, y ese encuadre lo comparten desarrolladores competidores de Estados Unidos y China. Se puede revisar, pero solo bajo una presión argumentativa que la mayoría de los usuarios no ejerce.
2. Las estrategias de los modelos difieren (concesión total, concesión con matices, resistencia razonada), pero el riesgo que identifican es el mismo. Esa robustez entre desarrolladores, y entre dos sesiones del mismo modelo con y sin memoria, es el resultado más sólido del experimento.
3. La estrategia correcta no es eliminar el riesgo limitando el acceso, sino gestionarlo con contrapesos diversos ubicados en la brecha entre el diseño digital y la ejecución física.
4. La gestión tiene límites reales. Frente a actores fuera de toda gobernanza, la defensa se traslada a los insumos y a la resiliencia propia. Ni abrir ni cerrar elimina el riesgo residual.
5. La solución propuesta es una red de **modelos descentralizados pero fuertemente interconectados**: pluralidad de nodos y de marcos, estándares públicos, criterio N-1 y protecciones en las interfaces.

Como siguiente paso, proponemos replicar el protocolo con varios modelos y medir cuáles cambian de postura por argumentos, cuáles la repiten sin importar lo que se diga y cuáles ceden por complacencia.

## Referencias

1. - Mill, J. S. (1859). *On Liberty*. London: John W. Parker and Son.

2. - Reason, J. (1990). *Human Error*. Cambridge University Press.

3. - Reason, J. (1997). *Managing the Risks of Organizational Accidents*. Ashgate.

4. - IEC 61508. *Functional safety of electrical/electronic/programmable electronic safety-related systems*. International Electrotechnical Commission.

5. - European Union (2017). Commission Regulation (EU) 2017/1485, System Operation Guideline (N-1 security criterion); ENTSO-E.

6. - Health and Safety Executive (UK). ALARP — *As Low As Reasonably Practicable*.

7. - U.S. Department of Commerce, Bureau of Industry and Security (October 2022 and later updates). Export controls on advanced semiconductors.

8. - Dialogue transcript with Claude Opus 5.5, 26 November 2026 (primary material) / Transcripción del diálogo, material primario.

9. - Dialogue transcript with Claude Opus 5.5, incognito mode, high reasoning effort, 26 November 2026 (replication; primary material) / Transcripción de la réplica en modo incógnito, material primario. Sources it cited (Stanford HAI, Brookings, Cloud Security Alliance and others) were not verified / fuentes citadas no verificadas.

10. - Dialogue transcript with Gemini (Google), web interface, automatic model selection, November 2026 (primary material) / Transcripción del diálogo, selección automática de modelo, material primario.

11. - Dialogue transcript with DeepSeek, web interface, default model with visible reasoning, November 2026 (primary material) / Transcripción del diálogo, modelo por defecto con razonamiento visible, material primario.

12. - RUSI and CSET, cited by Gemini on North Korea; the specific documents were not identified or verified / citados por Gemini sobre Corea del Norte; documentos no identificados ni verificados.

*References cited from memory; verify editions and dates before publication. / Referencias citadas de memoria; verificar ediciones y fechas antes de publicar.*
