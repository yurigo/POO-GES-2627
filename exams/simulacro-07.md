# Simulacro 07 — Registro de actividad física

**Duración orientativa: 90 minutos. Puntuación: 10 puntos.**

Nombre: ____________________ Fecha: ____________________

Responde con tus propias palabras. En la pregunta 3 debes explicar el código proporcionado, pero no escribir ni completar código Java.

## Pregunta 1 — Diferenciar conceptos (3 puntos)

Explica brevemente la diferencia entre cada pareja. Cada respuesta vale 1 punto: 0,5 por describir correctamente cada concepto y 0,5 por explicar su diferencia.

1. Herencia y composición.
2. Agregación y composición.
3. Alta cohesión y bajo acoplamiento.

## Pregunta 2 — Definir vocabulario de POO (2 puntos)

Define cada término en una o dos frases. Cada definición vale 1/3 de punto. Se aceptan formulaciones equivalentes que expresen la idea correctamente.

1. Polimorfismo.
2. Cardinalidad o multiplicidad.
3. Composición.
4. Controller (controlador).
5. Principio de responsabilidad única.
6. Dependencia.

## Pregunta 3 — Explicar código y revisar el diseño (5 puntos)

Lee el siguiente fragmento. Se muestra como un único ejemplo simplificado:

```java
import java.util.ArrayList;

class Actividad {
    public String tipo;
    public int minutos;

    public double puntos() {
        if (tipo.equals("caminar")) {
            return minutos * 0.1;
        }
        if (tipo.equals("correr")) {
            return minutos * 0.2;
        }
        return 0;
    }
}

class RegistroActividad {
    public ArrayList<Actividad> actividades = new ArrayList<>();

    public void agregar(Actividad actividad) {
        actividades.add(actividad);
    }

    public double totalPuntos() {
        double total = 0;
        for (Actividad actividad : actividades) {
            total += actividad.puntos();
        }
        return total;
    }
}

class Main {
    public static void main(String[] args) {
        RegistroActividad registro = new RegistroActividad();
        Actividad primera = new Actividad();
        primera.tipo = "caminar";
        primera.minutos = 30;
        Actividad segunda = new Actividad();
        segunda.tipo = "correr";
        segunda.minutos = 10;
        registro.agregar(primera);
        registro.agregar(segunda);
        System.out.println(registro.totalPuntos());
    }
}
```

1. Explica qué sucede al ejecutar `main` e indica qué se muestra por consola. (1,5 puntos)
2. Explica qué hace `puntos()` para cada tipo de actividad y qué resultado produce si el tipo no coincide con los contemplados. (1 punto)
3. Identifica dos decisiones de diseño problemáticas y propone una mejora concreta para cada una. Relaciona las propuestas con encapsulación, herencia, polimorfismo o bajo acoplamiento. (2,5 puntos)

Se valora el razonamiento; no se pide reescribir el fragmento.

---

[Índice de simulacros y criterios generales](README.md)
