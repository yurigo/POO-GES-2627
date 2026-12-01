# Simulacro 02 — Préstamo de material sanitario

**Duración orientativa: 90 minutos. Puntuación: 10 puntos.**

Nombre: ____________________ Fecha: ____________________

Responde sin escribir código Java. Puedes usar texto y diagramas UML dibujados a mano o con una herramienta. Las firmas de operaciones en UML no cuentan como código Java. No se evalúa memorizar APIs.

## Pregunta 1 — Test conceptual (3 puntos)

Marca **una sola opción** por ítem. Cada acierto suma 0,5 puntos; errores, respuestas en blanco o con varias opciones marcadas suman 0 puntos. No hay penalización.

1. Una asociación…

   - a. siempre implica destruir ambos objetos juntos.
   - b. equivale a herencia.
   - c. representa un vínculo entre objetos y puede tener multiplicidades.
   - d. solo existe si ambas clases tienen el mismo nombre.

2. La sobreescritura…

   - a. proporciona en una subclase una implementación de una operación heredada.
   - b. consiste en cambiar solo el nombre del método.
   - c. crea automáticamente un objeto de la clase base.
   - d. impide el polimorfismo.

3. Un constructor…

   - a. es una interfaz de usuario.
   - b. solo sirve para leer ficheros.
   - c. es un atributo de clase.
   - d. participa en la inicialización de un objeto.

4. En el ejemplo de encadenamiento de constructores, super(...)…

   - a. crea una segunda instancia independiente.
   - b. invoca un constructor de la clase base.
   - c. hace públicos los atributos privados.
   - d. guarda los datos en disco.

5. Leer un fichero…

   - a. siempre devuelve datos válidos.
   - b. hace innecesaria la validación del dominio.
   - c. puede fallar, por ejemplo si no hay permisos de lectura.
   - d. convierte cualquier excepción en error de compilación.

6. Una clase Java…

   - a. puede extender varias clases a la vez.
   - b. solo puede implementar una interfaz.
   - c. debe extender una clase abstracta.
   - d. puede implementar varias interfaces.

## Pregunta 2 — Completar conceptos (2 puntos)

Completa cada enunciado con el concepto adecuado. Cada ítem vale 1/3 de punto; en los que hay dos huecos, cada hueco vale 1/6. Se aceptan sinónimos conceptualmente equivalentes. No es necesario usar un banco de palabras.

1. Una relación «es un tipo de» se modela mediante ______.

2. Una colaboración temporal sin guardar una referencia estable puede modelarse como ______.

3. La relación parte-todo con partes de vida independiente puede modelarse como ______.

4. El número de objetos que pueden participar en un extremo de una asociación se expresa con la ______.

5. Proporcionar otra implementación de un método heredado se llama ______.

6. El objeto que recibe un evento del sistema y coordina la respuesta aplica el patrón GRASP ______.

## Pregunta 3 — Diseño UML y justificación (5 puntos)

### Enunciado

Una unidad presta dispositivos a profesionales. Cada profesional tiene identificador y nombre. Cada dispositivo tiene número de serie y modelo. Un préstamo registra fecha de inicio, días contratados y fecha de devolución, que puede estar pendiente. Cada préstamo enlaza exactamente un profesional y un dispositivo; ambos pueden acumular cero o muchos préstamos a lo largo del tiempo. Un dispositivo no puede tener dos préstamos activos simultáneos.

Existen dispositivos básicos, con tarifa diaria, y especializados, con tarifa diaria más un suplemento fijo por préstamo. No se crean dispositivos genéricos. El precio es días contratados por tarifa diaria y, en los especializados, se añade el suplemento una sola vez. Cada dispositivo conoce cómo calcular ese precio para un número de días.

Una colección de inventario agrupa cero o muchos dispositivos; cada dispositivo pertenece como máximo a un inventario. Los dispositivos pueden existir sin inventario y se conservan al eliminarlo.

Desde consola se registran préstamos y se consultan importes. La información se guarda mediante una implementación de fichero sustituible.

### A. Modelo de dominio (3 puntos)

Dibuja profesionales, dispositivos, modalidades, préstamos e inventario, con atributos tipados, operaciones, relaciones y multiplicidades. Expresa la restricción de préstamo activo mediante una nota o texto. Justifica quién calcula el importe y dónde se comprueba la disponibilidad.

La puntuación se distribuye en clases y atributos (1 punto), relaciones y multiplicidades (1 punto), y operaciones y restricciones del dominio (1 punto).

### B. Colaboraciones y decisiones (1 punto)

Añade vista, Controller, gestor, contrato Repository e implementación de fichero. Representa sus colaboraciones y las operaciones necesarias en los contratos. Explica el recorrido de una acción desde la vista hasta la persistencia y cómo sustituirías el almacenamiento sin cambiar las reglas de dominio.

Se valoran separación de responsabilidades (0,5 puntos) y justificación del diseño y sus contratos (0,5 puntos).

### C. Revisión crítica (1 punto)

Una propuesta guarda una lista pública de préstamos dentro de la vista. Para registrar uno, la vista comprueba si el dispositivo está libre, calcula el precio preguntando por el tipo del dispositivo y escribe directamente el fichero.

Detecta tres problemas de diseño y explica una redistribución de responsabilidades sin escribir código.

Se valoran tres observaciones distintas y justificadas: 1/3 de punto por observación con su mejora. No se puntúa tres veces el mismo problema.

---

[Índice de simulacros y criterios generales](README.md)
