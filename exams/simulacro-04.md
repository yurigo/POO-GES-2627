# Simulacro 04 — Seguimiento de actividad física

**Duración orientativa: 90 minutos. Puntuación: 10 puntos.**

Nombre: ____________________ Fecha: ____________________

Responde sin escribir código Java. Puedes usar texto y diagramas UML dibujados a mano o con una herramienta. Las firmas de operaciones en UML no cuentan como código Java. No se evalúa memorizar APIs.

## Pregunta 1 — Test conceptual (3 puntos)

Marca **una sola opción** por ítem. Cada acierto suma 0,5 puntos; errores, respuestas en blanco o con varias opciones marcadas suman 0 puntos. No hay penalización.

1. La abstracción…

   - a. es lo mismo que escribir siempre abstract.
   - b. selecciona la información relevante según el contexto.
   - c. exige representar todos los detalles del mundo real.
   - d. solo se aplica a la persistencia.

2. Una interfaz…

   - a. obliga a sus implementaciones a compartir una clase base.
   - b. se instancia directamente.
   - c. es siempre una pantalla.
   - d. define un contrato que pueden cumplir clases distintas.

3. Una clase abstracta, frente a una interfaz, resulta adecuada cuando interesa…

   - a. compartir estado y parte de la implementación entre subclases relacionadas.
   - b. instanciar un concepto incompleto.
   - c. heredar de varias clases a la vez.
   - d. sustituir todas las asociaciones por herencia.

4. Si dos objetos distintos tienen la misma clase…

   - a. son necesariamente el mismo objeto.
   - b. deben compartir el valor de todos sus atributos.
   - c. pueden tener estados distintos.
   - d. no pueden estar en la misma lista.

5. Una llamada a un método de instancia sobrescrito, a través del tipo general…

   - a. requiere un condicional por cada subtipo.
   - b. puede ejecutar el comportamiento del objeto concreto.
   - c. siempre ejecuta el constructor base.
   - d. cambia la clase real del objeto.

6. El Controller de las capas estudiadas debe…

   - a. calcular todas las reglas de negocio.
   - b. depender del formato de almacenamiento.
   - c. recibir eventos y coordinar delegando trabajo.
   - d. leer directamente los campos privados de todos los objetos.

## Pregunta 2 — Completar conceptos (2 puntos)

Completa cada enunciado con el concepto adecuado. Cada ítem vale 1/3 de punto; en los que hay dos huecos, cada hueco vale 1/6. Se aceptan sinónimos conceptualmente equivalentes. No es necesario usar un banco de palabras.

1. Los atributos representan el ______ del objeto.

2. Los métodos representan su ______.

3. La información temporal que recibe una operación se expresa como ______.

4. Una clase ______ no puede instanciarse directamente.

5. Una subclase reutiliza explícitamente una implementación de la base mediante ______.

6. Mantener juntas responsabilidades relacionadas favorece la alta ______.

## Pregunta 3 — Diseño UML y justificación (5 puntos)

### Enunciado

Una aplicación registra deportistas con identificador y nombre. Cada deportista tiene cero o muchas actividades registradas, y cada actividad pertenece a uno solo. Toda actividad tiene fecha y duración en minutos. Hay caminatas, que añaden distancia en kilómetros, y sesiones de bicicleta, que añaden distancia y desnivel en metros. No hay actividades genéricas.

Cada actividad calcula sus puntos: una caminata obtiene dos puntos por kilómetro; una sesión de bicicleta obtiene un punto por kilómetro más un punto por cada cien metros de desnivel (se admite resultado decimal). El deportista puede consultar la suma de sus puntos.

Las actividades también se pueden exportar como texto: define un contrato Exportable con una operación que devuelve ese texto, implementado por la clase base de las actividades mediante un método común. Una clase ExportService recibe temporalmente un Exportable, obtiene su texto y lo devuelve; no conserva una referencia al objeto después de la operación. No lee ni escribe ficheros.

Se registran actividades y consultan totales desde consola. La persistencia inicial en fichero debe poder sustituirse.

### A. Modelo de dominio (3 puntos)

Representa deportistas, actividades, subclases, Exportable y ExportService, con atributos tipados, operaciones, relaciones y multiplicidades. Distingue herencia, realización y dependencia. Justifica la ubicación del cálculo de puntos y del total.

La puntuación se distribuye en clases y atributos (1 punto), relaciones y multiplicidades (1 punto), y operaciones y restricciones del dominio (1 punto).

### B. Colaboraciones y decisiones (1 punto)

Añade vista, Controller, gestor, contrato Repository e implementación de fichero. Representa sus colaboraciones y las operaciones necesarias en los contratos. Explica el recorrido de una acción desde la vista hasta la persistencia y cómo sustituirías el almacenamiento sin cambiar las reglas de dominio.

Se valoran separación de responsabilidades (0,5 puntos) y justificación del diseño y sus contratos (0,5 puntos).

### C. Revisión crítica (1 punto)

Se propone eliminar los métodos de cálculo y añadir al Controller una cadena de condiciones que distingue caminata y bicicleta, lee sus atributos públicos y calcula todos los puntos. También se propone añadir un setter para cada atributo porque «eso garantiza encapsulación».

Valora ambas decisiones e identifica tres mejoras o razones concretas para rechazarlas, usando lo trabajado en clase.

Se valoran tres observaciones distintas y justificadas: 1/3 de punto por observación con su mejora. No se puntúa tres veces el mismo problema.

---

[Índice de simulacros y criterios generales](README.md)
