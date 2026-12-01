# Solución orientativa — Simulacro 05

[Enunciado](../simulacro-05.md) · [Criterios comunes](../README.md)

Las propuestas UML no son únicas. Se aceptan otros nombres, distribución de operaciones o relaciones si cumplen los requisitos y se justifican. No se exige reproducir estos diagramas literalmente.

## Pregunta 1 — Test (3 puntos)

| Ítem | Opción | Justificación |
| --- | --- | --- |
| 1 | c | Las capas distribuyen responsabilidades; no son una condición para compilar. |
| 2 | a | Varios métodos pueden contribuir a un único propósito. |
| 3 | b | DAO enfatiza acceso a datos; Repository presenta una colección del dominio, con límites que pueden variar. |
| 4 | d | Referenciar un objeto no implica instanciarlo ni clonarlo. |
| 5 | a | El formato representa datos y la biblioteca realiza conversiones; eso no supone protección de esos datos. |
| 6 | c | Un error impide asegurar el resultado; no equivale a haber consultado con éxito y obtenido cero registros. |

## Pregunta 2 — Huecos (2 puntos)

1. vista.
2. Controller (o controlador).
3. concreta.
4. excepción (o IOException).
5. realización.
6. cero (o 0).

Se aplica 1/3 de punto por ítem y, cuando hay dos huecos, 1/6 por hueco. Se aceptan equivalentes con el mismo significado.

## Pregunta 3 — Diseño y revisión (5 puntos)

### A. Dominio (3 puntos)

```mermaid
classDiagram
direction TB
class Attendee {
  -id : String
  -name : String
}
class Workshop {
  -code : String
  -title : String
  -capacity : int
  +freePlaces() int
  +register(person : Attendee, date : String)
}
class Registration {
  -date : String
  -attended : boolean
}
Attendee "1" -- "0..*" Registration : asistente
Workshop "1" -- "0..*" Registration : taller
```

Workshop.freePlaces resta a capacity el número de inscripciones. Su operación register comprueba cupo y duplicado y crea la inscripción; el gestor carga el taller, pide la operación y persiste el cambio. La multiplicidad 0..* se completa con las restricciones número de inscripciones ≤ capacidad y unicidad de la pareja. No se presupone que una asociación UML imponga esas reglas automáticamente. El gestor usa un único MessageChannel configurado, envía tras guardar la confirmación y desconoce el canal concreto.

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
class WorkshopManager {
  +register(attendeeId, workshopCode, date)
  +freePlaces(workshopCode) int
}
class WorkshopRepository {
  <<interface>>
  +findWorkshop(code) Workshop
  +findAttendee(id) Attendee
  +saveWorkshop(workshop)
}
class JsonWorkshopRepository
ConsoleView ..|> View
Controller --> View : entrada y salida
Controller --> WorkshopManager : coordina
WorkshopManager --> WorkshopRepository : utiliza contrato
JsonWorkshopRepository ..|> WorkshopRepository
WorkshopRepository ..> Workshop : recibe o devuelve

class MessageChannel {
  <<interface>>
  +send(destination : String, text : String)
}
class EmailChannel
class SmsChannel
EmailChannel ..|> MessageChannel
SmsChannel ..|> MessageChannel
WorkshopManager --> "1" MessageChannel : canal configurado

```

Las firmas del diagrama son conceptuales: los parámetros sin tipo se corresponden con las entidades o valores del enunciado. List representa una colección; no se exige una API Java concreta.

Recorrido: la vista recoge los datos; Controller llama al gestor; el gestor consulta el Repository, solicita a las entidades las operaciones de dominio y pide guardar el cambio; Controller pide a la vista mostrar el resultado. Una consulta recupera los datos y devuelve el resultado sin dar acceso libre a las colecciones internas. Los errores de lectura o escritura deben distinguirse de un resultado válido vacío.

JsonWorkshopRepository conoce el fichero y su formato. Se puede introducir otra implementación que respete WorkshopRepository y conectarla al iniciar la aplicación, siguiendo el papel de Main visto en clase. El gestor conserva su contrato. No se presupone que una interfaz garantice por sí sola el comportamiento correcto de cualquier implementación.

EmailChannel y SmsChannel realizan MessageChannel. Para añadir otro medio se crea una implementación de ese contrato y se configura en el gestor. El cálculo de plazas y la unicidad permanecen en Workshop; cambiar el canal no obliga a modificar esas reglas.

### C. Revisión crítica (1 punto)

La vista no debe buscar duplicados ni leer JSON: delega el caso de uso y deja el formato al repositorio. Depender de EmailChannel y seleccionar canales por condiciones aumenta el acoplamiento: usar MessageChannel y sus implementaciones. No se debe convertir una lectura fallida en lista vacía: comunicar el fallo, pues vacío significa consulta completada sin registros. La gestión del fallo de notificación puede documentarse sin exigir garantías de entrega no trabajadas.

### Criterio de corrección

- **Dominio: 3 puntos.** Clases y atributos relevantes: 1; relaciones y multiplicidades coherentes: 1; operaciones y restricciones expresadas: 1.
- **Capas y justificación: 1 punto.** Separación de vista, coordinación, gestión y persistencia: 0,5; contratos y explicación de las decisiones: 0,5.
- **Revisión: 1 punto.** Tres problemas diferentes con mejora justificada: 1/3 cada uno.

Se concede puntuación parcial cuando el diseño satisface una parte identificable de los requisitos. Una relación distinta a la propuesta puede ser válida si respeta el enunciado; no basta con justificar una contradicción de los requisitos. La notación manual equivalente a Mermaid es válida.

## Material de apoyo

Sesiones de referencia: 01–03, 05–06, 08–13, 15–18. Consulta el [mapa de contenidos](../README.md#cobertura-y-fuentes).
