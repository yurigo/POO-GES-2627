# Solución orientativa — Simulacro 02

[Enunciado](../simulacro-02.md) · [Criterios comunes](../README.md)

Las propuestas UML no son únicas. Se aceptan otros nombres, distribución de operaciones o relaciones si cumplen los requisitos y se justifican. No se exige reproducir estos diagramas literalmente.

## Pregunta 1 — Test (3 puntos)

| Ítem | Opción | Justificación |
| --- | --- | --- |
| 1 | c | Una asociación expresa un vínculo; la dependencia de ciclo de vida exige requisitos adicionales. |
| 2 | a | La subclase adapta la operación heredada manteniendo la firma compatible. |
| 3 | d | El constructor inicializa el objeto; no es una operación de persistencia. |
| 4 | b | Se inicializa la parte heredada del mismo objeto, sin crear otro objeto independiente. |
| 5 | c | Los errores de acceso al fichero pueden producirse durante la ejecución. |
| 6 | d | Solo se extiende una clase, pero pueden implementarse varios contratos. |

## Pregunta 2 — Huecos (2 puntos)

1. herencia (o generalización).
2. dependencia.
3. agregación.
4. multiplicidad (o cardinalidad).
5. sobreescritura.
6. Controller (o controlador).

Se aplica 1/3 de punto por ítem y, cuando hay dos huecos, 1/6 por hueco. Se aceptan equivalentes con el mismo significado.

## Pregunta 3 — Diseño y revisión (5 puntos)

### A. Dominio (3 puntos)

```mermaid
classDiagram
direction TB
class Professional {
  -id : String
  -name : String
}
class Device {
  <<abstract>>
  -serial : String
  -model : String
  -dailyRate : double
  +price(days : int)* double
}
class BasicDevice {
  +price(days : int) double
}
class SpecialDevice {
  -supplement : double
  +price(days : int) double
}
class Loan {
  -startDate : String
  -days : int
  -returnDate : String
  +cost() double
}
class Inventory
Professional "1" -- "0..*" Loan : prestatario
Device "1" -- "0..*" Loan : dispositivo
Inventory "0..1" o-- "0..*" Device : agrupa
Device <|-- BasicDevice
Device <|-- SpecialDevice
```

Loan guarda los datos propios de la relación y calcula cost delegando price(days) en Device. BasicDevice usa días × tarifa; SpecialDevice añade una vez el suplemento. La devolución admite ausencia de fecha. La agregación expresa el inventario sin destrucción de los dispositivos. La multiplicidad histórica no impide solapamientos: LoanManager comprueba los préstamos activos consultando el repositorio antes de registrar uno; esa restricción debe figurar por escrito.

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
class LoanManager {
  +registerLoan(professionalId, deviceId, days)
  +loanCost(id) double
}
class LoanRepository {
  <<interface>>
  +findDevice(id) Device
  +findLoansByDevice(id) List~Loan~
  +saveLoan(loan)
}
class FileLoanRepository
ConsoleView ..|> View
Controller --> View : entrada y salida
Controller --> LoanManager : coordina
LoanManager --> LoanRepository : utiliza contrato
FileLoanRepository ..|> LoanRepository
LoanRepository ..> Loan : recibe o devuelve

```

Las firmas del diagrama son conceptuales: los parámetros sin tipo se corresponden con las entidades o valores del enunciado. List representa una colección; no se exige una API Java concreta.

Recorrido: la vista recoge los datos; Controller llama al gestor; el gestor consulta el Repository, solicita a las entidades las operaciones de dominio y pide guardar el cambio; Controller pide a la vista mostrar el resultado. Una consulta recupera los datos y devuelve el resultado sin dar acceso libre a las colecciones internas. Los errores de lectura o escritura deben distinguirse de un resultado válido vacío.

FileLoanRepository conoce el fichero y su formato. Se puede introducir otra implementación que respete LoanRepository y conectarla al iniciar la aplicación, siguiendo el papel de Main visto en clase. El gestor conserva su contrato. No se presupone que una interfaz garantice por sí sola el comportamiento correcto de cualquier implementación.

### C. Revisión crítica (1 punto)

La lista pública rompe la encapsulación: el gestor controla las altas. La vista mezcla presentación, disponibilidad y fichero: delega en Controller y LoanManager y deja el acceso al fichero a la implementación Repository. La selección de tarifas por tipo se sustituye por polimorfismo en Device, experto en su tarifa.

### Criterio de corrección

- **Dominio: 3 puntos.** Clases y atributos relevantes: 1; relaciones y multiplicidades coherentes: 1; operaciones y restricciones expresadas: 1.
- **Capas y justificación: 1 punto.** Separación de vista, coordinación, gestión y persistencia: 0,5; contratos y explicación de las decisiones: 0,5.
- **Revisión: 1 punto.** Tres problemas diferentes con mejora justificada: 1/3 cada uno.

Se concede puntuación parcial cuando el diseño satisface una parte identificable de los requisitos. Una relación distinta a la propuesta puede ser válida si respeta el enunciado; no basta con justificar una contradicción de los requisitos. La notación manual equivalente a Mermaid es válida.

## Material de apoyo

Sesiones de referencia: 01–03, 06–10, 12–13, 15–17. Consulta el [mapa de contenidos](../README.md#cobertura-y-fuentes).
