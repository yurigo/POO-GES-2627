# Simulacro 01 — Centro de rehabilitación

**Duración orientativa: 90 minutos. Puntuación: 10 puntos.**

Nombre: ____________________ Fecha: ____________________

Responde sin escribir código Java. Puedes usar texto y diagramas UML dibujados a mano o con una herramienta. Las firmas de operaciones en UML no cuentan como código Java. No se evalúa memorizar APIs.

## Pregunta 1 — Test conceptual (3 puntos)

Marca **una sola opción** por ítem. Cada acierto suma 0,5 puntos; errores, respuestas en blanco o con varias opciones marcadas suman 0 puntos. No hay penalización.

1. La encapsulación…

   - a. obliga a crear un setter para cada atributo.
   - b. permite controlar los cambios del estado mediante operaciones.
   - c. impide que un objeto cambie de estado.
   - d. exige que todos los métodos sean privados.

2. Una referencia de tipo Sesion puede referenciar una SesionGrupal que hereda de Sesion. Al invocar un método sobrescrito…

   - a. siempre se ejecuta la versión de Sesion.
   - b. se pierde el estado específico de SesionGrupal.
   - c. se ejecuta la versión del tipo real del objeto.
   - d. es necesario comprobar antes el nombre de la clase.

3. Una clase abstracta…

   - a. puede contener atributos, constructor y métodos implementados.
   - b. se instancia directamente igual que una clase concreta.
   - c. solo puede declarar métodos sin implementación.
   - d. debe tener siempre algún atributo público.

4. El experto de información propone…

   - a. poner todos los cálculos en el Controller.
   - b. que la vista acceda a todos los atributos.
   - c. eliminar las relaciones entre objetos.
   - d. asignar una responsabilidad a quien dispone de los datos necesarios.

5. Si un gestor trabaja con un contrato Repository…

   - a. debe conocer el nombre y formato de cada fichero.
   - b. puede sustituirse la implementación de persistencia respetando el contrato.
   - c. ya no pueden producirse errores de lectura.
   - d. los objetos se guardan automáticamente sin implementación.

6. En UML, la multiplicidad 0..* significa…

   - a. exactamente cero objetos.
   - b. al menos un objeto.
   - c. cero o más objetos.
   - d. como máximo un objeto.

## Pregunta 2 — Completar conceptos (2 puntos)

Completa cada enunciado con el concepto adecuado. Cada ítem vale 1/3 de punto; en los que hay dos huecos, cada hueco vale 1/6. Se aceptan sinónimos conceptualmente equivalentes. No es necesario usar un banco de palabras.

1. La definición de un tipo de objetos es una ______; una instancia concreta es un ______.

2. Seleccionar los detalles relevantes para un problema se llama ______.

3. En UML, + indica visibilidad ______ y - indica visibilidad ______.

4. Una colección de tamaño dinámico trabajada en clase es ______.

5. La relación parte-todo con dependencia del ciclo de vida se llama ______.

6. Un contrato que distintas clases pueden implementar se expresa mediante una ______.

## Pregunta 3 — Diseño UML y justificación (5 puntos)

### Enunciado

Un centro registra pacientes con identificador y nombre. Cada paciente puede tener cero o muchas sesiones; cada sesión pertenece a un único paciente. De una sesión se conocen código y duración en minutos. Existen sesiones individuales (con precio fijo) y grupales (con tarifa por minuto). No existen sesiones genéricas: cada sesión es de uno de esos dos tipos. Cada sesión calcula su importe según su modalidad.

Cada sesión posee exactamente un informe, con fecha y observaciones. En este modelo el informe nace con la sesión, no se comparte ni se transfiere y se elimina cuando se elimina la sesión.

El personal puede registrar sesiones y consultar el importe total de las sesiones de un paciente desde una vista de consola. Los datos se guardan inicialmente en un fichero, pero debe poder cambiarse la persistencia sin modificar las reglas de cálculo.

### A. Modelo de dominio (3 puntos)

Representa pacientes, sesiones, modalidades e informes, con atributos tipados, visibilidad, relaciones y multiplicidades. Incluye las operaciones de importe por modalidad y total por paciente. Justifica la ubicación de los cálculos.

La puntuación se distribuye en clases y atributos (1 punto), relaciones y multiplicidades (1 punto), y operaciones y restricciones del dominio (1 punto).

### B. Colaboraciones y decisiones (1 punto)

Añade vista, Controller, gestor, contrato Repository e implementación de fichero. Representa sus colaboraciones y las operaciones necesarias en los contratos. Explica el recorrido de una acción desde la vista hasta la persistencia y cómo sustituirías el almacenamiento sin cambiar las reglas de dominio.

Se valoran separación de responsabilidades (0,5 puntos) y justificación del diseño y sus contratos (0,5 puntos).

### C. Revisión crítica (1 punto)

Una propuesta concentra en CentroController la lectura de teclado, el cálculo de las tarifas, el recorrido de los pacientes y la escritura del fichero. Sus listas son públicas y la vista añade sesiones directamente.

Identifica tres problemas diferentes y propón una mejora concreta para cada uno. Relaciona tus propuestas con encapsulación, experto de información, alta cohesión o bajo acoplamiento.

Se valoran tres observaciones distintas y justificadas: 1/3 de punto por observación con su mejora. No se puntúa tres veces el mismo problema.

---

[Índice de simulacros y criterios generales](README.md)
