# Simulacro 03 — Laboratorio y resultados

**Duración orientativa: 90 minutos. Puntuación: 10 puntos.**

Nombre: ____________________ Fecha: ____________________

Responde sin escribir código Java. Puedes usar texto y diagramas UML dibujados a mano o con una herramienta. Las firmas de operaciones en UML no cuentan como código Java. No se evalúa memorizar APIs.

## Pregunta 1 — Test conceptual (3 puntos)

Marca **una sola opción** por ítem. Cada acierto suma 0,5 puntos; errores, respuestas en blanco o con varias opciones marcadas suman 0 puntos. No hay penalización.

1. Si una relación tiene fecha y resultado propios…

   - a. puede representarse mediante una clase que enlace a sus participantes.
   - b. deben añadirse siempre esos datos a todas las clases.
   - c. no puede representarse en UML.
   - d. solo puede representarse con herencia.

2. Una clase con alta cohesión…

   - a. no colabora con ninguna otra.
   - b. tiene necesariamente un solo método.
   - c. reúne responsabilidades relacionadas con un propósito claro.
   - d. tiene todos sus atributos públicos.

3. Repository…

   - a. es un formato de fichero.
   - b. expone operaciones del dominio ocultando los detalles de almacenamiento.
   - c. obliga a usar una base de datos.
   - d. sustituye a la vista.

4. Un array JSON se distingue porque…

   - a. se escribe siempre entre paréntesis.
   - b. solo admite cadenas.
   - c. representa necesariamente una clase abstracta.
   - d. es una secuencia ordenada entre corchetes.

5. Gson, según el material de clase…

   - a. es una biblioteca para convertir entre JSON y objetos Java.
   - b. forma parte del lenguaje UML.
   - c. es obligatorio para todo programa Java.
   - d. evita cualquier error de lectura.

6. El bajo acoplamiento busca…

   - a. que todas las clases conozcan todos los atributos.
   - b. suprimir cualquier colaboración.
   - c. limitar la dependencia de detalles de otras clases.
   - d. poner todo en una sola clase.

## Pregunta 2 — Completar conceptos (2 puntos)

Completa cada enunciado con el concepto adecuado. Cada ítem vale 1/3 de punto; en los que hay dos huecos, cada hueco vale 1/6. Se aceptan sinónimos conceptualmente equivalentes. No es necesario usar un banco de palabras.

1. JSON es un formato de ______ para representar e intercambiar datos.

2. Un objeto JSON contiene pares ______ y se delimita con llaves.

3. En clase se leyó un array JSON como una ______ de usuarios.

4. En clase se leyó un objeto JSON con claves como un ______ de usuarios.

5. La implementación que accede al fichero debe cumplir el ______ definido por la interfaz Repository.

6. La S de SOLID estudiada en clase expresa el principio de ______.

## Pregunta 3 — Diseño UML y justificación (5 puntos)

### Enunciado

Un laboratorio registra muestras, con código y fecha de recogida, y equipos, con número de serie y nombre. Una muestra puede analizarse varias veces y un equipo puede realizar muchos análisis. Cada análisis utiliza exactamente una muestra y un equipo, y tiene identificador y fecha.

Un análisis puede estar pendiente o completado. Si está completado, contiene exactamente un resultado con valor numérico y unidad; mientras está pendiente no tiene resultado. El resultado pertenece exclusivamente a su análisis, no se transfiere y se elimina con él.

El personal usa una vista para registrar análisis, incorporar un resultado y consultar los análisis de una muestra. El registro no exige que el análisis esté completado. Inicialmente se leen y guardan datos mediante JSON, pero el formato podría cambiar. No se pide describir la API de Gson.

### A. Modelo de dominio (3 puntos)

Modela muestras, equipos, análisis y resultados, con atributos tipados, operaciones, relaciones y multiplicidades. Incluye la ausencia inicial del resultado y expresa la condición pendiente/completado. Justifica dónde se comprueba que un análisis no reciba dos resultados.

La puntuación se distribuye en clases y atributos (1 punto), relaciones y multiplicidades (1 punto), y operaciones y restricciones del dominio (1 punto).

### B. Colaboraciones y decisiones (1 punto)

Añade vista, Controller, gestor, contrato Repository e implementación JSON. Representa sus colaboraciones y las operaciones necesarias en los contratos. Explica el recorrido de una acción desde la vista hasta la persistencia y cómo sustituirías el almacenamiento sin cambiar las reglas de dominio. Indica dónde ubicarías la lectura de JSON.

Se valoran separación de responsabilidades (0,5 puntos) y justificación del diseño y sus contratos (0,5 puntos).

### C. Revisión crítica (1 punto)

La clase AnalysisManager valida los análisis, pregunta datos por teclado y contiene los nombres exactos de las propiedades JSON. El Controller modifica directamente el valor interno del resultado. Un compañero dice que separar esas tareas obliga a aprender nuevos patrones no vistos.

Explica tres mejoras justificadas con las responsabilidades y los principios ya estudiados.

Se valoran tres observaciones distintas y justificadas: 1/3 de punto por observación con su mejora. No se puntúa tres veces el mismo problema.

---

[Índice de simulacros y criterios generales](README.md)
