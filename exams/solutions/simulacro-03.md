# Solución orientativa — Simulacro 03

[Enunciado](../simulacro-03.md) · [Criterios comunes](../README.md)

Las propuestas UML no son únicas. Se aceptan otros nombres, distribución de operaciones o relaciones si cumplen los requisitos y se justifican. No se exige reproducir estos diagramas literalmente.

## Pregunta 1 — Test (3 puntos)

| Ítem | Opción | Justificación |
| --- | --- | --- |
| 1 | a | Una clase intermedia permite guardar los datos de cada realización de la relación. |
| 2 | c | La cohesión depende de la relación entre responsabilidades, no de contar métodos. |
| 3 | b | El gestor utiliza operaciones expresadas en términos del dominio. |
| 4 | d | Los corchetes delimitan la secuencia; las llaves delimitan un objeto JSON. |
| 5 | a | Gson es una biblioteca adicional y no el formato JSON ni un componente obligatorio del JDK. |
| 6 | c | Las clases colaboran mediante operaciones y contratos sin conocer detalles innecesarios. |

## Pregunta 2 — Huecos (2 puntos)

1. texto.
2. nombre-valor (o clave-valor).
3. lista (o List<User>).
4. mapa (o Map<Integer, User>).
5. contrato.
6. responsabilidad única.

Se aplica 1/3 de punto por ítem y, cuando hay dos huecos, 1/6 por hueco. Se aceptan equivalentes con el mismo significado.

## Pregunta 3 — Diseño y revisión (5 puntos)

### A. Dominio (3 puntos)

```mermaid
classDiagram
direction TB
class Sample {
  -code : String
  -collectionDate : String
}
class Equipment {
  -serial : String
  -name : String
}
class Analysis {
  -id : String
  -date : String
  +complete(value : double, unit : String)
  +isCompleted() boolean
}
class Result {
  -value : double
  -unit : String
}
Sample "1" -- "0..*" Analysis : muestra
Equipment "1" -- "0..*" Analysis : equipo
Analysis "1" *-- "0..1" Result : resultado
```

Analysis representa cada realización de la relación: permite analizar varias veces la misma muestra con el mismo equipo. No se requiere la notación especial de clase asociativa UML. Analysis.complete comprueba que no haya resultado previo y crea el resultado; isCompleted puede derivarse de su presencia. Así se evita duplicar estado contradictorio. La multiplicidad 0..1 y la composición reflejan los requisitos. JsonAnalysisRepository conoce propiedades JSON y utiliza la biblioteca de conversión; el gestor trabaja con AnalysisRepository.

Las fechas se muestran como String para no exigir una API de fechas. Una fecha pendiente admite ausencia de valor. También se aceptan tipos de fecha justificados. Las colecciones pueden expresarse mediante asociaciones con multiplicidad, sin duplicarlas como atributos.

### B. Capas y contratos (1 punto)

```mermaid
classDiagram
direction TB
class View {
  <<interface>>
  +askData() String
  +showResult(text : String)
  +showError(text : String)
}
class ConsoleView
class Controller {
  +run()
}
class AnalysisManager {
  +registerAnalysis(sampleId, equipmentId, date)
  +completeAnalysis(id, value, unit)
}
class AnalysisRepository {
  <<interface>>
  +findBySample(code) List~Analysis~
  +findAnalysis(id) Analysis
  +saveAnalysis(analysis)
}
class JsonAnalysisRepository
ConsoleView ..|> View
Controller --> View : entrada y salida
Controller --> AnalysisManager : coordina
AnalysisManager --> AnalysisRepository : utiliza contrato
JsonAnalysisRepository ..|> AnalysisRepository
AnalysisRepository ..> Analysis : recibe o devuelve

```

Las firmas del diagrama son conceptuales: los parámetros sin tipo se corresponden con las entidades o valores del enunciado. List representa una colección; no se exige una API Java concreta.

Recorrido: la vista recoge los datos; Controller llama al gestor; el gestor consulta el Repository, solicita a las entidades las operaciones de dominio y pide guardar el cambio; Controller pide a la vista mostrar el resultado. Una consulta recupera los datos y devuelve el resultado sin dar acceso libre a las colecciones internas. Los errores de lectura o escritura deben distinguirse de un resultado válido vacío.

JsonAnalysisRepository conoce el fichero y su formato. Se puede introducir otra implementación que respete AnalysisRepository y conectarla al iniciar la aplicación, siguiendo el papel de Main visto en clase. El gestor conserva su contrato. No se presupone que una interfaz garantice por sí sola el comportamiento correcto de cualquier implementación.

### C. Revisión crítica (1 punto)

Separar la entrada en la vista mejora la cohesión del gestor. Encapsular la lectura y escritura JSON en JsonAnalysisRepository reduce el acoplamiento al formato y aplica responsabilidad única. El Controller debe delegar la incorporación del resultado al gestor y a Analysis.complete; no accede al estado privado. Son aplicaciones de las capas, encapsulación y GRASP vistos, sin exigir otros patrones.

### Criterio de corrección

- **Dominio: 3 puntos.** Clases y atributos relevantes: 1; relaciones y multiplicidades coherentes: 1; operaciones y restricciones expresadas: 1.
- **Capas y justificación: 1 punto.** Separación de vista, coordinación, gestión y persistencia: 0,5; contratos y explicación de las decisiones: 0,5.
- **Revisión: 1 punto.** Tres problemas diferentes con mejora justificada: 1/3 cada uno.

Se concede puntuación parcial cuando el diseño satisface una parte identificable de los requisitos. Una relación distinta a la propuesta puede ser válida si respeta el enunciado; no basta con justificar una contradicción de los requisitos. La notación manual equivalente a Mermaid es válida.

## Material de apoyo

Sesiones de referencia: 01–03, 06, 08–12, 15–18. Consulta el [mapa de contenidos](../README.md#cobertura-y-fuentes).
