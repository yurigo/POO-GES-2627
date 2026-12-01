# Simulacro 06 — Medición de constantes

**Duración orientativa: 90 minutos. Puntuación: 10 puntos.**

Nombre: ____________________ Fecha: ____________________

Responde con tus propias palabras. En la pregunta 3 debes explicar el código proporcionado, pero no escribir ni completar código Java.

## Pregunta 1 — Diferenciar conceptos (3 puntos)

Explica brevemente la diferencia entre cada pareja. Cada respuesta vale 1 punto: 0,5 por describir correctamente cada concepto y 0,5 por explicar su diferencia.

1. Clase y objeto.
2. Abstracción y clase abstracta.
3. Dependencia y asociación en UML.

## Pregunta 2 — Definir vocabulario de POO (2 puntos)

Define cada término en una o dos frases. Cada definición vale 1/3 de punto. Se aceptan formulaciones equivalentes que expresen la idea correctamente.

1. Encapsulación.
2. Cardinalidad o multiplicidad.
3. Dependencia.
4. Herencia.
5. Cohesión.
6. Experto de información.

## Pregunta 3 — Explicar código y revisar el diseño (5 puntos)

Lee el siguiente fragmento. Se muestra como un único ejemplo simplificado:

```java
import java.util.ArrayList;

class Medicion {
    public double valor;
}

class RegistroMediciones {
    public ArrayList<Medicion> mediciones = new ArrayList<>();

    public void agregar(double valor) {
        Medicion medicion = new Medicion();
        medicion.valor = valor;
        mediciones.add(medicion);
    }

    public double promedio() {
        double suma = 0;
        for (Medicion medicion : mediciones) {
            suma += medicion.valor;
        }
        return suma / mediciones.size();
    }
}

class Main {
    public static void main(String[] args) {
        RegistroMediciones registro = new RegistroMediciones();
        registro.agregar(4.0);
        registro.agregar(6.0);
        System.out.println(registro.promedio());
    }
}
```

1. Explica qué representa cada clase y qué sucede al ejecutar `main`. Indica qué se muestra por consola y cómo se obtiene ese resultado. (2 puntos)
2. Describe un caso en el que `promedio()` no produzca un resultado útil y explica por qué. (1 punto)
3. Señala dos decisiones de diseño que mejorarías y propone una mejora concreta para cada una. Relaciona al menos una con encapsulación o experto de información. (2 puntos)

Se valora el razonamiento; no se pide reescribir el fragmento.

---

[Índice de simulacros y criterios generales](README.md)
