# Solución orientativa — Simulacro 06

[Enunciado](../simulacro-06.md) · [Criterios comunes](../README.md)

Las respuestas son orientativas. Se aceptan otras explicaciones correctas, claras y coherentes con el material del curso.

## Pregunta 1 — Diferenciar conceptos (3 puntos)

1. **Clase y objeto:** una clase define un tipo, con los datos y operaciones que pueden tener sus instancias. Un objeto es una instancia concreta de esa clase, con su propio estado.
2. **Abstracción y clase abstracta:** la abstracción es el proceso de seleccionar lo relevante para un problema. Una clase abstracta es un mecanismo de Java que representa una base no instanciable directamente y puede reunir estado o comportamiento compartido.
3. **Dependencia y asociación:** una dependencia representa que una clase utiliza temporalmente a otra, sin mantener necesariamente un vínculo estable. Una asociación representa un vínculo estructural entre objetos y puede indicar roles y multiplicidades.

Cada pareja vale 1 punto: 0,5 por describir ambos conceptos y 0,5 por señalar la diferencia. Una respuesta parcial puede obtener la mitad de la puntuación si describe bien solo un concepto.

## Pregunta 2 — Definiciones (2 puntos)

1. **Encapsulación:** proteger el estado interno de un objeto y controlar el acceso o los cambios mediante las operaciones que ofrece.
2. **Cardinalidad o multiplicidad:** indica cuántas instancias pueden participar en un extremo de una relación UML.
3. **Dependencia:** relación de uso entre elementos, normalmente para una colaboración puntual y sin una referencia estructural permanente.
4. **Herencia:** relación en la que una clase más específica hereda características de otra más general y puede añadir o especializar su comportamiento.
5. **Cohesión:** grado en que las responsabilidades de una clase están relacionadas y contribuyen a un propósito claro.
6. **Experto de información:** criterio GRASP que asigna una responsabilidad al objeto que dispone de los datos necesarios para cumplirla.

Cada definición vale 1/3 de punto. Se aceptan ejemplos breves si expresan correctamente la idea.

## Pregunta 3 — Explicar código y revisar el diseño (5 puntos)

1. `Medicion` representa una lectura y `RegistroMediciones` mantiene una colección de lecturas y calcula su promedio. `main` crea un registro, añade dos mediciones (4 y 6) y muestra `5.0`: el método suma los valores y divide entre dos. (2 puntos: clases y responsabilidades, 0,75; recorrido y cálculo, 0,75; resultado, 0,5).
2. Si la colección está vacía, `mediciones.size()` vale cero y se divide cero entre cero; el resultado de tipo `double` es `NaN`, no un promedio válido. El método podría comprobar el caso vacío y definir un comportamiento claro, por ejemplo comunicar que no hay datos. (1 punto)
3. Dos mejoras posibles:
   - `Medicion.valor` es público, por lo que cualquier objeto puede cambiar la lectura sin control. Encapsularlo y controlar las lecturas inválidas protege el estado de cada medición. (1 punto)
   - `RegistroMediciones.mediciones` también es pública, así que se puede modificar la colección sin pasar por `agregar`. Mantenerla encapsulada y ofrecer operaciones controladas conserva las reglas del registro. El promedio sí es coherente con experto de información, porque el registro conoce sus mediciones. (1 punto)

Se aceptan otras mejoras justificadas. No se exige setters ni una operación por cada atributo: se valora proteger invariantes, no crear métodos mecánicamente.

## Criterio de corrección

- **Diferencias: 3 puntos.** 1 por cada pareja: descripción de los dos conceptos y distinción entre ellos.
- **Definiciones: 2 puntos.** 1/3 por cada término correctamente definido.
- **Código y diseño: 5 puntos.** Explicación de las clases, ejecución y resultado: 2; caso vacío: 1; dos problemas con mejora justificada: 2, a partes iguales.

Se concede puntuación parcial cuando la respuesta contiene una parte correcta identificable. No se exige una solución única para las mejoras.

## Material de apoyo

Sesiones de referencia: [02](../../sessions/session-02/README.md), [03](../../sessions/session-03/README.md), [08](../../sessions/session-08/README.md), [12](../../sessions/session-12/README.md) y [16](../../sessions/session-16/README.md).
