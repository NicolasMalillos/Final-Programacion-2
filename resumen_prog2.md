# Resumen – Repaso Final Programación II

Versión condensada de la guía completa, para repasar rápido sin perder ningún tema.

---

## 1. POO – los 4 pilares

- **Encapsulamiento**: ocultar el estado (`private`/`protected`) y exponerlo solo por métodos
  públicos o getters/setters. Evita que el objeto quede en un estado inválido.
- **Herencia**: relación **"es un/a"** (*is-a*). Subclase reutiliza atributos/métodos de la
  superclase. `class Auto extends Vehiculo`.
- **Polimorfismo**: tratar objetos distintos con una interfaz común; cada uno responde "a su
  manera" (override del método). Es lo que permite recorrer una lista de `Vehiculo` sin
  importar el tipo real de cada uno.
- **Composición**: relación **"tiene un/a"** (*has-a*). Una clase contiene una instancia de
  otra. Se prefiere sobre herencia cuando no hay especialización real → más flexible, menos
  acoplamiento.

**Clase abstracta vs interfaz**: abstracta puede tener implementación y estado, solo se hereda
de una; interfaz es puro contrato, se pueden implementar varias a la vez.

---

## 2. Diagramas

- **Clase**: `+` público, `-` privado, `#` protegido. Triángulo vacío = herencia/implementa.
  Rombo relleno = composición. Rombo vacío = agregación.
- **Secuencia**: muestra el *orden temporal* de mensajes entre objetos para un caso de uso
  puntual (flechas sólidas = llamada, punteadas = retorno).

---

## 3. Excepciones y testing

- Excepciones propias heredando de `Error` (ej. `SaldoInsuficienteError`) para representar
  errores del dominio. `try/catch/finally`. No usar excepciones para flujo normal.
- Tests unitarios con patrón **AAA**: Arrange (preparar) – Act (ejecutar) – Assert (verificar).
  Conceptos: mock/stub (simular dependencias), edge case, cobertura.

---

## 4. Colecciones e interfaces

`Array`, `Map`, `Set` en TS. Las interfaces genéricas (ej. `CalculadoraDeCosto`) permiten
tratar cualquier implementación de forma uniforme → base de casi todo ejercicio que pide
"agregar tipos nuevos sin modificar código existente".

---

## 5. SOLID – lo más preguntado

| Letra | Principio | Idea en una línea |
|---|---|---|
| **S** | Single Responsibility | Una clase, una sola razón para cambiar |
| **O** | Open/Closed | Extender con clases nuevas, sin modificar las existentes (interfaces + polimorfismo) |
| **L** | Liskov Substitution | Una subclase debe poder reemplazar a la clase base sin romper nada |
| **I** | Interface Segregation | Interfaces chicas y específicas, no una gigante con métodos que no todos usan |
| **D** | Dependency Inversion | Depender de abstracciones (interfaces), no de clases concretas; inyectar por constructor |

**Tip examen**: no alcanza con nombrar el principio, hay que señalar la clase concreta y decir
qué problema evita.

---

## 6. Estructuras de datos

| Estructura | Orden | Operaciones clave | Analogía |
|---|---|---|---|
| **Pila (Stack)** | LIFO | `push`, `pop`, `peek` | Pila de platos |
| **Cola (Queue)** | FIFO | `enqueue`, `dequeue`, `frente` | Fila del banco |
| **Lista enlazada** | Por posición (nodos con `siguiente`) | `agregar`, recorrer | Cadena de vagones |

Lista enlazada: acceso por índice O(n) (más lento que un array). Pilas → undo/redo,
paréntesis balanceados, call stack. Colas → orden de llegada, BFS.

---

## 7. Patrones de diseño – tabla "enunciado → patrón" (la más importante para el final)

| Frase típica en el enunciado | Patrón | Qué resuelve |
|--------------------------------------------------|--------------------|-----------------------------------|
| "según el tipo, crear el objeto correspondiente" | **Factory Method** | Centraliza la creación de objetos |
| "único en toda la app, accesible desde cualquier módulo" | **Singleton** | Una sola instancia global |
| "cada tipo calcula distinto y la fórmula puede cambiar" | **Strategy** | Algoritmo intercambiable en runtime |
| "descuentos/promos que se combinan y se pueden agregar nuevas" | **Decorator** | Envuelve un objeto y le suma comportamiento sin modificarlo |
| "notificar a varios módulos cuando algo cambia" | **Observer** | Sujeto avisa a observadores suscriptos |
| "simplificar el acceso a un subsistema complejo" | **Facade** | Interfaz simple sobre varias clases |
| "adaptar una librería externa a lo que necesito" | **Adapter** | Traduce una interfaz a otra |

Diferencia clave **Factory vs Strategy**: Factory crea el objeto correcto; Strategy define el
algoritmo intercambiable que ese objeto ejecuta. Muchas soluciones usan los dos juntos.

---

## 8. Método para resolver cualquier ejercicio de final

1. Sacar las **entidades** del enunciado (sustantivos).
2. Ver **qué varía** entre tipos → abstracción + Strategy/Factory Method.
3. Ver si hay algo **único y global** (contador, métricas) → Singleton.
4. Ver si hay **modificadores que se apilan** (descuentos, promos) → Decorator.
5. Dibujar el **diagrama de clases** (herencia = "es un", composición = "tiene un").
6. Escribir el **código mínimo** que resuelve el cálculo pedido.
7. **Justificar**: por cada clase, 2-3 líneas con qué SOLID cumple y qué patrón aplica.

---

## Chuleta de una línea por tema (para el repaso de último momento)

- Encapsulamiento = ocultar estado / Herencia = "es un" / Composición = "tiene un" / Polimorfismo = misma interfaz, distinto comportamiento.
- Excepciones propias + try/catch; tests con AAA.
- SOLID: S-responsabilidad única, O-extender sin modificar, L-subclases sustituibles, I-interfaces chicas, D-depender de abstracciones.
- Pila=LIFO, Cola=FIFO, Lista enlazada=nodos.
- Factory Method=crear según tipo, Singleton=única instancia global, Strategy=fórmula intercambiable, Decorator=descuentos que se combinan.
