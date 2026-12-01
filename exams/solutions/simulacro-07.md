# Solución orientativa — Simulacro 07

[Enunciado](../simulacro-07.md) · [Criterios comunes](../README.md)

Las respuestas son orientativas. Se aceptan otras explicaciones correctas, claras y coherentes con el material del curso.

## Pregunta 1 — Diferenciar conceptos (3 puntos)

1. **Herencia y composición:** la herencia expresa una relación «es un tipo de» y permite especializar una clase general. La composición es una relación parte-todo fuerte: en el modelo, la vida de las partes depende de la del todo.
2. **Agregación y composición:** ambas representan relaciones parte-todo; en la agregación las partes pueden existir independientemente del todo, mientras que en la composición dependen de su ciclo de vida.
3. **Alta cohesión y bajo acoplamiento:** la cohesión trata de que las responsabilidades de una clase encajen entre sí; el acoplamiento trata de cuánto depende una clase de otras. Son criterios relacionados, pero no significan lo mismo.

Cada pareja vale 1 punto: 0,5 por describir ambos conceptos y 0,5 por señalar la diferencia. Una respuesta parcial puede obtener la mitad de la puntuación si describe bien solo un concepto.

## Pregunta 2 — Definiciones (2 puntos)

1. **Polimorfismo:** posibilidad de utilizar objetos de tipos concretos diferentes a través de un tipo común, obteniendo el comportamiento correspondiente al objeto real.
2. **Cardinalidad o multiplicidad:** indica cuántas instancias pueden participar en un extremo de una relación UML.
3. **Composición:** relación parte-todo fuerte en la que las partes no tienen, dentro del modelo, un ciclo de vida independiente del todo.
4. **Controller:** objeto que recibe un evento del sistema y coordina la respuesta, delegando el trabajo en las capas u objetos adecuados.
5. **Principio de responsabilidad única:** criterio según el cual una clase debe tener una responsabilidad bien definida y un motivo principal para cambiar.
6. **Dependencia:** relación de uso entre elementos, normalmente para una colaboración puntual y sin una referencia estructural permanente.

Cada definición vale 1/3 de punto. Se aceptan ejemplos breves si expresan correctamente la idea.

## Pregunta 3 — Explicar código y revisar el diseño (5 puntos)

1. `main` crea un registro, una actividad de caminar de 30 minutos y una de correr de 10 minutos, y añade ambas al registro. `puntos()` devuelve 3 para caminar y 2 para correr, así que `totalPuntos()` suma ambos valores y se muestra `5.0`. (1,5 puntos: creación y registro, 0,5; cálculo de cada actividad, 0,5; suma y resultado, 0,5).
2. Para `"caminar"`, se multiplican los minutos por 0,1; para `"correr"`, por 0,2. Para cualquier otro texto se devuelve 0, que puede confundirse con una actividad válida que no haya obtenido puntos. (1 punto: reglas, 0,5; resultado no contemplado, 0,5).
3. Dos mejoras posibles:
   - El texto `tipo` determina el comportamiento mediante condiciones. Se podría representar `Actividad` como clase abstracta y crear subclases con su propio cálculo sobrescrito; así se aprovechan herencia y polimorfismo, y añadir una modalidad nueva no obliga a modificar una cadena de condiciones. (1,25 puntos)
   - Los atributos públicos permiten valores inconsistentes y que cualquier objeto los cambie sin control. Encapsularlos y validar el tipo y los minutos mediante operaciones adecuadas protege el estado. (1,25 puntos)

También se acepta señalar que un tipo desconocido debe rechazarse o tratarse explícitamente, en lugar de devolver silenciosamente cero. No se exige escribir las clases propuestas.

## Criterio de corrección

- **Diferencias: 3 puntos.** 1 por cada pareja: descripción de los dos conceptos y distinción entre ellos.
- **Definiciones: 2 puntos.** 1/3 por cada término correctamente definido.
- **Código y diseño: 5 puntos.** Explicación de la ejecución: 1,5; reglas y tipo no contemplado: 1; dos problemas con mejora justificada: 2,5, a partes iguales.

Se concede puntuación parcial cuando la respuesta contiene una parte correcta identificable. No se exige una solución única para las mejoras.

## Material de apoyo

Sesiones de referencia: [08](../../sessions/session-08/README.md), [12](../../sessions/session-12/README.md), [15](../../sessions/session-15/README.md) y [16](../../sessions/session-16/README.md).
