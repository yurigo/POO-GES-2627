# Solución orientativa — Simulacro 04

[Enunciado](../simulacro-04.md) · [Criterios comunes](../README.md)

Las propuestas UML no son únicas. Se aceptan otros nombres, distribución de operaciones o relaciones si cumplen los requisitos y se justifican. No se exige reproducir estos diagramas literalmente.

## Pregunta 1 — Test (3 puntos)

| Ítem | Opción | Justificación |
| --- | --- | --- |
| 1 | b | El contexto determina qué detalles son relevantes, incluso sin usar clases abstractas. |
| 2 | d | El contrato puede aplicarse a clases de distintas jerarquías. |
| 3 | a | La base abstracta permite compartir atributos y código entre subclases relacionadas. |
| 4 | c | Cada instancia mantiene su propio estado aunque comparta definición de clase. |
| 5 | b | El polimorfismo evita seleccionar manualmente por el subtipo. |
| 6 | c | Controller coordina el caso de uso y delega las otras responsabilidades. |

## Pregunta 2 — Huecos (2 puntos)

1. estado.
2. comportamiento.
3. parámetro (o parámetros).
4. abstracta.
5. super.metodo(...) (se acepta super).
6. cohesión.

Se aplica 1/3 de punto por ítem y, cuando hay dos huecos, 1/6 por hueco. Se aceptan equivalentes con el mismo significado.

## Pregunta 3 — Diseño y revisión (5 puntos)

### A. Dominio (3 puntos)

```mermaid
classDiagram
direction TB
class Athlete {
  -id : String
  -name : String
  +totalPoints() double
}
class Activity {
  <<abstract>>
  -date : String
  -minutes : int
  +points()* double
  +exportText() String
}
class Walk {
  -distanceKm : double
  +points() double
}
class Cycling {
  -distanceKm : double
  -elevationM : double
  +points() double
}
class Exportable {
  <<interface>>
  +exportText() String
}
class ExportService {
  +export(item : Exportable) String
}
Athlete "1" -- "0..*" Activity : actividades
Activity <|-- Walk
Activity <|-- Cycling
Activity ..|> Exportable
ExportService ..> Exportable : uso temporal
```

Walk.points devuelve 2 × distancia; Cycling.points devuelve distancia + desnivel / 100, sin redondeo entero. Athlete suma delegando points. Activity implementa exportText con los datos comunes, y sus subclases heredan esa implementación. La realización tiene triángulo hueco y línea discontinua hacia Exportable; la dependencia temporal de ExportService es una flecha discontinua, sin multiplicidad de asociación. No se añade persistencia a ExportService.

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
class ActivityManager {
  +registerActivity(athleteId, activity)
  +totalPoints(athleteId) double
}
class ActivityRepository {
  <<interface>>
  +findAthlete(id) Athlete
  +saveAthlete(athlete)
}
class FileActivityRepository
ConsoleView ..|> View
Controller --> View : entrada y salida
Controller --> ActivityManager : coordina
ActivityManager --> ActivityRepository : utiliza contrato
FileActivityRepository ..|> ActivityRepository
ActivityRepository ..> Athlete : recibe o devuelve

```

Las firmas del diagrama son conceptuales: los parámetros sin tipo se corresponden con las entidades o valores del enunciado. List representa una colección; no se exige una API Java concreta.

Recorrido: la vista recoge los datos; Controller llama al gestor; el gestor consulta el Repository, solicita a las entidades las operaciones de dominio y pide guardar el cambio; Controller pide a la vista mostrar el resultado. Una consulta recupera los datos y devuelve el resultado sin dar acceso libre a las colecciones internas. Los errores de lectura o escritura deben distinguirse de un resultado válido vacío.

FileActivityRepository conoce el fichero y su formato. Se puede introducir otra implementación que respete ActivityRepository y conectarla al iniciar la aplicación, siguiendo el papel de Main visto en clase. El gestor conserva su contrato. No se presupone que una interfaz garantice por sí sola el comportamiento correcto de cualquier implementación.

### C. Revisión crítica (1 punto)

Mantener puntos en cada subtipo aprovecha el polimorfismo y evita modificar el Controller por cada modalidad. Ocultar los atributos impide accesos sin control; las operaciones preservan las reglas. Añadir setters indiscriminadamente no garantiza encapsulación y puede permitir estados incoherentes: exponer solo cambios necesarios y validados. El total se asigna a Athlete, experto en su colección, y Controller coordina.

### Criterio de corrección

- **Dominio: 3 puntos.** Clases y atributos relevantes: 1; relaciones y multiplicidades coherentes: 1; operaciones y restricciones expresadas: 1.
- **Capas y justificación: 1 punto.** Separación de vista, coordinación, gestión y persistencia: 0,5; contratos y explicación de las decisiones: 0,5.
- **Revisión: 1 punto.** Tres problemas diferentes con mejora justificada: 1/3 cada uno.

Se concede puntuación parcial cuando el diseño satisface una parte identificable de los requisitos. Una relación distinta a la propuesta puede ser válida si respeta el enunciado; no basta con justificar una contradicción de los requisitos. La notación manual equivalente a Mermaid es válida.

## Material de apoyo

Sesiones de referencia: 01–03, 08–13, 15–17. Consulta el [mapa de contenidos](../README.md#cobertura-y-fuentes).
