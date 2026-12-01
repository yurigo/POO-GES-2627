# Simulacro 05 — Agenda de talleres

**Duración orientativa: 90 minutos. Puntuación: 10 puntos.**

Nombre: ____________________ Fecha: ____________________

Responde sin escribir código Java. Puedes usar texto y diagramas UML dibujados a mano o con una herramienta. Las firmas de operaciones en UML no cuentan como código Java. No se evalúa memorizar APIs.

## Pregunta 1 — Test conceptual (3 puntos)

Marca **una sola opción** por ítem. Cada acierto suma 0,5 puntos; errores, respuestas en blanco o con varias opciones marcadas suman 0 puntos. No hay penalización.

1. La arquitectura por capas…

   - a. es necesaria para que Java compile.
   - b. impide utilizar interfaces.
   - c. separa responsabilidades como presentación, gestión y persistencia.
   - d. obliga a usar exactamente un método por clase.

2. El principio de responsabilidad única…

   - a. pide un propósito claro y un motivo principal para cambiar.
   - b. prohíbe tener varios métodos.
   - c. obliga a que toda clase sea abstracta.
   - d. equivale a declarar todos los atributos privados.

3. DAO y Repository, según los ejemplos…

   - a. son dos formatos JSON.
   - b. pueden ocultar la persistencia con contratos de distinto enfoque.
   - c. solo pueden usar bases de datos.
   - d. eliminan la necesidad de objetos de dominio.

4. Una variable local que referencia un objeto ya existente…

   - a. crea necesariamente otro objeto.
   - b. convierte al objeto en interfaz.
   - c. copia todos los valores del objeto automáticamente.
   - d. no implica por sí sola crear una nueva instancia.

5. Sobre JSON y Gson…

   - a. JSON representa datos y Gson facilita convertirlos en objetos Java.
   - b. JSON es un mecanismo de cifrado.
   - c. Gson forma parte del JDK.
   - d. un objeto JSON y un array son la misma estructura.

6. Si falla la lectura del almacenamiento…

   - a. debe mostrarse siempre una lista vacía como si todo hubiese ido bien.
   - b. el fallo demuestra que UML es incorrecto.
   - c. conviene distinguir el error de una consulta válida sin resultados.
   - d. se ha producido necesariamente un error de sintaxis Java.

## Pregunta 2 — Completar conceptos (2 puntos)

Completa cada enunciado con el concepto adecuado. Cada ítem vale 1/3 de punto; en los que hay dos huecos, cada hueco vale 1/6. Se aceptan sinónimos conceptualmente equivalentes. No es necesario usar un banco de palabras.

1. La capa que recoge entrada y presenta resultados es la ______.

2. La clase que coordina el caso de uso aplica el patrón ______.

3. El gestor debería depender del contrato de persistencia y no de su implementación ______.

4. Al leer un fichero puede producirse una ______ que debe tenerse en cuenta.

5. En UML, una clase que implementa una interfaz establece una relación de ______.

6. Una lista que no contiene ningún elemento tiene tamaño ______.

## Pregunta 3 — Diseño UML y justificación (5 puntos)

### Enunciado

Una agenda gestiona talleres con código, título y capacidad máxima. Los asistentes tienen identificador y nombre. Un asistente puede inscribirse en cero o muchos talleres; un taller puede recibir cero o muchas inscripciones, pero nunca más que su capacidad. Cada inscripción enlaza exactamente un asistente y un taller, y almacena fecha de inscripción y si el asistente acudió. No se permite más de una inscripción del mismo asistente al mismo taller.

Antes de inscribir, se valida que quede plaza y que no exista ya esa pareja. El taller conoce su capacidad y sus inscripciones. Se desea consultar el número de plazas libres.

Al confirmar una inscripción, se envía un mensaje mediante el contrato MessageChannel, con una operación send que recibe destinatario y texto. Inicialmente hay EmailChannel y SmsChannel. Deben poder añadirse nuevos canales; cada gestor conserva un único canal configurado.

La interfaz de consola permite inscribir y consultar plazas. Se usa Repository para ocultar el almacenamiento JSON, que podría cambiar de formato.

### A. Modelo de dominio (3 puntos)

Dibuja asistentes, talleres e inscripciones, con atributos tipados, operaciones, relaciones y multiplicidades. Expresa las restricciones de unicidad y capacidad. Justifica quién calcula las plazas libres.

La puntuación se distribuye en clases y atributos (1 punto), relaciones y multiplicidades (1 punto), y operaciones y restricciones del dominio (1 punto).

### B. Colaboraciones y decisiones (1 punto)

Añade vista, Controller, gestor, contrato Repository e implementación JSON. Representa sus colaboraciones y las operaciones necesarias en los contratos. Explica el recorrido de una acción desde la vista hasta la persistencia y cómo sustituirías el almacenamiento sin cambiar las reglas de dominio. Incluye MessageChannel y sus implementaciones, el vínculo del gestor con un único canal y cómo añadirías otro canal.

Se valoran separación de responsabilidades (0,5 puntos) y justificación del diseño y sus contratos (0,5 puntos).

### C. Revisión crítica (1 punto)

Una propuesta pone en MenuConsole la búsqueda de duplicados y la lectura del JSON. El gestor guarda una referencia concreta a EmailChannel y decide por condiciones cuándo llamar a cada canal. Si falla el fichero, se informa «no hay inscripciones».

Señala tres problemas distintos y plantea soluciones. Explica además por qué una colección vacía y un error de lectura tienen significados diferentes.

Se valoran tres observaciones distintas y justificadas: 1/3 de punto por observación con su mejora. No se puntúa tres veces el mismo problema.

---

[Índice de simulacros y criterios generales](README.md)
