# Simulacros de examen de POO

Siete modelos originales de repaso del material publicado en las sesiones 01–18. Son propuestas de práctica, no predicciones de las preguntas del examen real.

Cada modelo tiene **tres preguntas**, dura orientativamente **90 minutos** y suma **10 puntos**. No se pide escribir ni completar código Java. Los modelos 01–05 trabajan con conceptos, texto y diagramas de clases UML; los modelos 06–07 añaden comparaciones de conceptos, definiciones y lectura crítica de fragmentos de código.

## Modelos

| Modelo | Caso | Enunciado | Solución orientativa |
| --- | --- | --- | --- |
| 01 | Centro de rehabilitación | [Simulacro 01](simulacro-01.md) | [Solución 01](solutions/simulacro-01.md) |
| 02 | Préstamo de material sanitario | [Simulacro 02](simulacro-02.md) | [Solución 02](solutions/simulacro-02.md) |
| 03 | Laboratorio y resultados | [Simulacro 03](simulacro-03.md) | [Solución 03](solutions/simulacro-03.md) |
| 04 | Seguimiento de actividad física | [Simulacro 04](simulacro-04.md) | [Solución 04](solutions/simulacro-04.md) |
| 05 | Agenda de talleres | [Simulacro 05](simulacro-05.md) | [Solución 05](solutions/simulacro-05.md) |
| 06 | Medición de constantes | [Simulacro 06](simulacro-06.md) | [Solución 06](solutions/simulacro-06.md) |
| 07 | Registro de actividad física | [Simulacro 07](simulacro-07.md) | [Solución 07](solutions/simulacro-07.md) |

Las soluciones están separadas para que los enunciados puedan utilizarse sin respuestas visibles.

## Estructura y corrección de los modelos 01–05

| Pregunta | Formato | Puntos | Tiempo orientativo |
| --- | --- | --- | --- |
| 1 | Seis ítems test de respuesta única | 3 | 15 minutos |
| 2 | Seis enunciados para completar conceptos | 2 | 10 minutos |
| 3 | Diseño UML, justificación y revisión crítica | 5 | 65 minutos |

- **Test:** una opción por ítem; 0,5 por acierto; 0 por error, blanco o varias opciones. Sin penalización.
- **Huecos:** 1/3 por ítem; cuando hay dos huecos, 1/6 por hueco. Se aceptan sinónimos correctos. Sumar las fracciones antes de redondear la nota.
- **UML:** 3 puntos por dominio, 1 por capas y decisiones y 1 por revisión crítica. Los detalles figuran en cada enunciado y solución.
- Los diagramas deben expresar clases, atributos con tipos, operaciones relevantes, visibilidad, relaciones y multiplicidades. Las restricciones que UML no expresa directamente se añaden como texto o notas.
- Se aceptan diseños alternativos coherentes con todos los requisitos. No se exige acertar nombres concretos ni reproducir una solución única.
- Una relación parte-todo depende de los requisitos de propiedad y ciclo de vida; no se deduce únicamente de los nombres de las entidades.
- Los tipos de fecha y las firmas UML son conceptuales. No se exige conocer APIs no explicadas en el curso.
- En las soluciones, los diagramas del dominio y las capas son dos vistas complementarias del mismo diseño; en el examen pueden integrarse o separarse.
- Los errores de persistencia deben distinguirse de una consulta correcta con cero resultados. No se exigen transacciones, concurrencia ni garantías de entrega de mensajes.

## Estructura y corrección de los modelos 06–07

| Pregunta | Formato | Puntos | Tiempo orientativo |
| --- | --- | --- | --- |
| 1 | Diferencias entre tres pares de conceptos | 3 | 20 minutos |
| 2 | Definición breve de seis conceptos | 2 | 20 minutos |
| 3 | Explicación de un fragmento de código y revisión de diseño | 5 | 50 minutos |

En la tercera pregunta se lee código existente, pero no se pide escribirlo ni completarlo. Se valora explicar el comportamiento, detectar problemas concretos y proponer mejoras justificadas.

## Cobertura y fuentes

| Contenido del curso | Material | Presencia principal |
| --- | --- | --- |
| Clase, objeto, estado, comportamiento y abstracción | [01](../sessions/session-01/README.md), [02](../sessions/session-02/README.md) | Todos; especialmente 01 y 04 |
| Visibilidad y encapsulación | [03](../sessions/session-03/README.md), [04](../sessions/session-04/README.md) | Todos |
| Entrada/salida, ficheros, excepciones y constructores | [05](../sessions/session-05/README.md), [06](../sessions/session-06/README.md), [07](../sessions/session-07/README.md) | 02 y 05; recorridos por capas |
| Dependencia, asociación, agregación, composición y multiplicidad | [08](../sessions/session-08/README.md), [09](../sessions/session-09/README.md) | Todos; agregación en 02, dependencia en 04 |
| Colecciones y experto de información | [10](../sessions/session-10/README.md), [11](../sessions/session-11/README.md) | Todos |
| Herencia, polimorfismo, sobreescritura y super | [12](../sessions/session-12/README.md), [13](../sessions/session-13/README.md), [14](../sessions/session-14/README.md) | 01, 02 y 04 |
| Clases abstractas e interfaces | [15](../sessions/session-15/README.md) | Todos; dominio abstracto en 01, 02 y 04 |
| GRASP, alta cohesión, bajo acoplamiento, SRP y capas | [16](../sessions/session-16/README.md) | Todos |
| Contrato Repository e implementación sustituible | [17](../sessions/session-17/README.md) | Todos |
| JSON, Gson y relación entre estructuras y objetos | [18](../sessions/session-18/README.md) | 03 y 05 |
| Comparación de conceptos, vocabulario y lectura crítica de código | [02](../sessions/session-02/README.md), [08](../sessions/session-08/README.md), [12](../sessions/session-12/README.md), [15](../sessions/session-15/README.md), [16](../sessions/session-16/README.md) | 06 y 07 |

La cobertura se refiere a conceptos de repaso, no a una evaluación exhaustiva de cada herramienta. SoundSynth no requiere memorizar su API. Solo se usa el principio de responsabilidad única de SOLID, tal como se introduce en la sesión 16.

La inspiración de formato procede de [poo-question-exam](https://github.com/yurigo/poo-question-exam): conceptos, modelado UML y razonamiento sobre responsabilidades. Los casos y las preguntas son nuevos. Para facilitar la autocorrección, estos test son de **respuesta única sin penalización**, frente a los test de respuesta múltiple con penalización presentes en parte de esa recopilación. Los análisis se describen en texto para evitar exigir código Java.

## Cómo utilizarlos

1. Escoge un modelo y reserva 90 minutos.
2. Resuelve solo el enunciado, sin abrir la solución.
3. Corrige el test y los huecos; después revisa cada requisito de tu UML.
4. Justifica las diferencias con la solución y vuelve al material de la sesión correspondiente.
