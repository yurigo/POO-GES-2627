# Solución orientativa — Simulacro 01

[Enunciado](../simulacro-01.md) · [Criterios comunes](../README.md)

Las propuestas UML no son únicas. Se aceptan otros nombres, distribución de operaciones o relaciones si cumplen los requisitos y se justifican. No se exige reproducir estos diagramas literalmente.

## Pregunta 1 — Test (3 puntos)

| Ítem | Opción | Justificación |
| --- | --- | --- |
| 1 | b | El objeto ofrece operaciones para controlar su estado; no necesita setters indiscriminados. |
| 2 | c | La llamada sobrescrita se resuelve según el objeto concreto. |
| 3 | a | Una base abstracta puede compartir estado e implementación sin instanciarse directamente. |
| 4 | d | El criterio es disponer de la información necesaria, considerando también cohesión y acoplamiento. |
| 5 | b | La separación funciona si la nueva implementación respeta el contrato; no elimina errores de I/O. |
| 6 | c | El mínimo es cero y no hay un máximo fijado por esa notación. |

## Pregunta 2 — Huecos (2 puntos)

1. clase; objeto.
2. abstracción.
3. pública; privada.
4. ArrayList.
5. composición.
6. interfaz.

Se aplica 1/3 de punto por ítem y, cuando hay dos huecos, 1/6 por hueco. Se aceptan equivalentes con el mismo significado.

## Pregunta 3 — Diseño y revisión (5 puntos)

### A. Dominio (3 puntos)

```mermaid
classDiagram
direction TB
class Patient {
  -id : String
  -name : String
  +total() double
}
class Session {
  <<abstract>>
  -code : String
  -minutes : int
  +cost()* double
}
class IndividualSession {
  -fixedPrice : double
  +cost() double
}
class GroupSession {
  -ratePerMinute : double
  +cost() double
}
class Report {
  -date : String
  -observations : String
}
Patient "1" -- "0..*" Session : sesiones
Session "1" *-- "1" Report : informe
Session <|-- IndividualSession
Session <|-- GroupSession
```

IndividualSession devuelve su precio fijo y GroupSession multiplica minutos por tarifa. Patient suma los importes delegando en cada sesión: conoce su colección y cada sesión conoce su tarifa. Session es abstracta. El rombo negro está en Session; la composición responde al ciclo de vida indicado. El gestor registra sesiones y valida el caso de uso; el repositorio conserva y recupera pacientes con sus sesiones e informes.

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
class SessionManager {
  +registerSession(patientId, session)
  +total(patientId) double
}
class PatientRepository {
  <<interface>>
  +findPatient(id) Patient
  +savePatient(patient)
}
class FilePatientRepository
ConsoleView ..|> View
Controller --> View : entrada y salida
Controller --> SessionManager : coordina
SessionManager --> PatientRepository : utiliza contrato
FilePatientRepository ..|> PatientRepository
PatientRepository ..> Patient : recibe o devuelve

```

Las firmas del diagrama son conceptuales: los parámetros sin tipo se corresponden con las entidades o valores del enunciado. List representa una colección; no se exige una API Java concreta.

Recorrido: la vista recoge los datos; Controller llama al gestor; el gestor consulta el Repository, solicita a las entidades las operaciones de dominio y pide guardar el cambio; Controller pide a la vista mostrar el resultado. Una consulta recupera los datos y devuelve el resultado sin dar acceso libre a las colecciones internas. Los errores de lectura o escritura deben distinguirse de un resultado válido vacío.

FilePatientRepository conoce el fichero y su formato. Se puede introducir otra implementación que respete PatientRepository y conectarla al iniciar la aplicación, siguiendo el papel de Main visto en clase. El gestor conserva su contrato. No se presupone que una interfaz garantice por sí sola el comportamiento correcto de cualquier implementación.

### C. Revisión crítica (1 punto)

Mezclar consola, cálculo y fichero reduce la cohesión: separar vista, dominio, gestor y persistencia. El cálculo por modalidades corresponde a las sesiones y el total al paciente, aplicando experto de información. Las listas públicas permiten saltarse las reglas: ocultarlas y ofrecer operaciones de registro y consulta controladas.

### Criterio de corrección

- **Dominio: 3 puntos.** Clases y atributos relevantes: 1; relaciones y multiplicidades coherentes: 1; operaciones y restricciones expresadas: 1.
- **Capas y justificación: 1 punto.** Separación de vista, coordinación, gestión y persistencia: 0,5; contratos y explicación de las decisiones: 0,5.
- **Revisión: 1 punto.** Tres problemas diferentes con mejora justificada: 1/3 cada uno.

Se concede puntuación parcial cuando el diseño satisface una parte identificable de los requisitos. Una relación distinta a la propuesta puede ser válida si respeta el enunciado; no basta con justificar una contradicción de los requisitos. La notación manual equivalente a Mermaid es válida.

## Material de apoyo

Sesiones de referencia: 01–03, 08–12, 15–17. Consulta el [mapa de contenidos](../README.md#cobertura-y-fuentes).
