# Guía de Estudio – Final Programación II (UTN)

Basada en el calendario académico 2025 y en el formato de examen visto en las prácticas
(EcoTransport y Gimnasio: diagrama de clases + justificación SOLID + patrones + código).

---

## Índice

1. Unidad 1 – POO: bases, encapsulamiento, herencia, polimorfismo, composición
2. Unidad 1 – Diagramas de clase y de secuencia
3. Unidad 1 – Pruebas unitarias y excepciones
4. Unidad 1 – Colecciones e interfaces
5. Unidad 2 – Principios SOLID (con ejemplos en TypeScript)
6. Unidad 3 – Estructuras de datos: Listas, Pilas, Colas
7. Unidad 4 – Patrones de diseño (creacionales, estructurales, de comportamiento)
8. Cómo resolver un ejercicio de final (método paso a paso)
9. Ejercicio resuelto completo (estilo EcoTransport)

---

## 1. POO: bases, encapsulamiento, herencia, polimorfismo, composición

### 1.1 Los 4 pilares

**Encapsulamiento**: ocultar el estado interno de un objeto y expone solo lo necesario a
través de métodos públicos. En TypeScript se logra con `private`, `protected`, `public` y
con getters/setters.

Getter (get nombre()): método que se lee como si fuera un atributo. Sirve para exponer un valor de forma controlada (o calculada) sin exponer el atributo privado en sí.
Setter (set nombre(valor)): método que se asigna como si fuera un atributo. Sirve para validar/transformar antes de modificar el estado interno.
Juntos son la herramienta principal para lograr encapsulamiento: el atributo real queda private, y el afuera solo interactúa a través de estas "puertas controladas".

```typescript
class CuentaBancaria {
  private saldo: number;

  constructor(saldoInicial: number) {
    this.saldo = saldoInicial;
  }

  depositar(monto: number): void {
    if (monto <= 0) throw new Error("Monto inválido");
    this.saldo += monto;
  }

  get saldoActual(): number {
    return this.saldo;
  }
}
```

Nadie puede tocar `saldo` directamente desde afuera: solo a través de `depositar()` o del
getter. Esto evita que el objeto quede en un estado inconsistente.

**Herencia**: una clase (subclase) reutiliza atributos y comportamiento de otra (superclase).
Se usa cuando existe una relación "es un/a" (*is-a*).

```typescript
abstract class Vehiculo {
  constructor(protected marca: string) {}
  abstract calcularCosto(distanciaKm: number): number;
}

class Bicicleta extends Vehiculo {
  calcularCosto(distanciaKm: number): number {
    return distanciaKm * 50; // tarifa fija por km
  }
}
```

**Polimorfismo**: la capacidad de tratar objetos de distintas clases a través de una misma
interfaz o clase base, y que cada uno responda "a su manera". Es lo que te permite escribir
`vehiculos.forEach(v => v.calcularCosto(10))` sin importar si `v` es una Bici, una Moto o un
Auto.

- **Polimorfismo de inclusión** (el más común en el final): subclases que redefinen (`override`)
  un método de la clase padre.
- **Sobrecarga (overloading)**: mismo nombre de método, distinta firma (parámetros). TypeScript
  lo soporta, pero se usa poco en la práctica; lo importante para el final es el de inclusión.

**Composición**: una clase contiene una instancia de otra como parte de su estado, en lugar de
heredar de ella. Se usa cuando la relación es "tiene un/a" (*has-a*). Se prefiere composición
sobre herencia cuando no hay una relación de especialización real, porque da más flexibilidad
y bajo acoplamiento.

```typescript
class MotorElectrico {
  encender(): void { /* ... */ }
}

class Auto {
  private motor: MotorElectrico; // Auto "tiene un" motor

  constructor() {
    this.motor = new MotorElectrico();
  }
}
```

**Regla mental para el final**: si dudás entre herencia y composición, preguntate "¿B es
realmente un tipo de A, o simplemente usa/contiene a A?". Si es lo segundo, componé.

### 1.2 Clases abstractas vs interfaces

|                            | Clase abstracta                                | Interface |
|---                         |---                                             |------------------------------------------                 |
| Métodos con implementación | Sí puede tener                                 | No (solo contrato)                                        |
| Atributos de estado        |  Sí                                            | No                                                        |
| Herencia múltiple          | No (una sola clase abstracta)                  | Sí (una clase puede implementar varias interfaces)        |
| Cuándo usar                | Cuando hay comportamiento común para compartir | Cuando solo importa el "contrato" (qué métodos debe tener)|

En los enunciados de examen, cuando dice *"la empresa quiere poder incorporar nuevos tipos de
X sin modificar el código existente"*, casi siempre están pidiendo una interfaz o clase
abstracta + polimorfismo (esto conecta directo con Open/Closed de SOLID, más abajo).

---

## 2. Diagramas de clase y de secuencia

### 2.1 Diagrama de clases – notación mínima que necesitás

```
┌─────────────────────┐
│     Vehiculo        │   <<abstract>>
├─────────────────────┤
│ - marca: string     │
├─────────────────────┤
│ + calcularCosto(): number │  <<abstract>>
└─────────────────────┘
          △
          │ (herencia, flecha vacía)
┌─────────────────────┐
│      Bicicleta        │
├─────────────────────┤
├─────────────────────┤
│ + calcularCosto(): number │
└─────────────────────┘
```

Símbolos clave:
- `+` público, `-` privado, `#` protegido
- Flecha vacía (triángulo) apuntando hacia arriba: **herencia/implementación**
- Rombo relleno en la punta: **composición** (el todo controla el ciclo de vida de la parte)
- Rombo vacío: **agregación** (relación más débil, la parte puede existir sin el todo)
- Línea simple con flecha: **asociación/dependencia**
- `<<interface>>` arriba del nombre para marcar que es una interfaz

### 2.2 Diagrama de secuencia – para qué sirve

Muestra el **orden temporal** de los mensajes entre objetos para un caso de uso puntual (por
ejemplo, "calcular el costo de un viaje"). Se usa cuando el examen pide mostrar *cómo*
interactúan las clases, no solo qué clases hay.

Elementos: actores/objetos arriba, línea de vida vertical punteada, flechas horizontales
(sólidas = llamada a método, punteadas = retorno), y un rectángulo angosto sobre la línea de
vida mientras el objeto está "activo" ejecutando algo.

---

## 3. Pruebas unitarias y excepciones

### 3.1 Excepciones

Una excepción es una forma de manejar errores que interrumpe el flujo normal del programa.
En TypeScript/JavaScript se usa `throw` y `try/catch/finally`.

```typescript
class SaldoInsuficienteError extends Error {
  constructor(mensaje: string) {
    super(mensaje);
    this.name = "SaldoInsuficienteError";
  }
}

function retirar(saldo: number, monto: number): number {
  if (monto > saldo) {
    throw new SaldoInsuficienteError("No hay saldo suficiente");
  }
  return saldo - monto;
}

try {
  retirar(100, 500);
} catch (error) {
  if (error instanceof SaldoInsuficienteError) {
    console.log("Error de negocio:", error.message);
  }
} finally {
  console.log("Esto se ejecuta siempre");
}
```

**Buenas prácticas que suelen preguntar**:
- Crear excepciones propias (custom exceptions) que hereden de `Error`, para representar
  errores del dominio (ej: `VehiculoInvalidoError`).
- No usar excepciones para controlar flujo normal del programa (son costosas y ensucian la
  lógica).
- Capturar la excepción más específica primero.

### 3.2 Pruebas unitarias

Verifican que una unidad de código (normalmente un método) funcione como se espera, de forma
aislada. Estructura clásica **AAA (Arrange-Act-Assert)**:

```typescript
test("calcularCosto de Bicicleta cobra tarifa fija por km", () => {
  // Arrange
  const bici = new Bicicleta("Marca X");

  // Act
  const costo = bici.calcularCosto(10);

  // Assert
  expect(costo).toBe(500);
});
```

Conceptos que te pueden preguntar:
- **Mock/Stub**: objeto falso que simula el comportamiento de una dependencia real, para
  aislar la unidad bajo prueba.
- **Test de caso límite (edge case)**: probar con 0, negativos, valores extremos.
- **Cobertura (coverage)**: porcentaje de código ejercitado por los tests.

---

## 4. Colecciones e interfaces

Las colecciones son estructuras genéricas para almacenar grupos de objetos. En TypeScript,
las más usadas son `Array`, `Map`, `Set`.

```typescript
const metricas: Map<string, number> = new Map();
metricas.set("Bicicleta", 0);
metricas.set("Auto", 0);

metricas.set("Bicicleta", (metricas.get("Bicicleta") ?? 0) + 1);
```

**Interfaces genéricas** típicas de examen:

```typescript
interface CalculadoraDeCosto {
  calcularCosto(distanciaKm: number, duracionMin: number): number;
}
```

Cualquier clase que implemente `CalculadoraDeCosto` puede ser tratada de forma uniforme por
el resto del sistema. Esto es la base de casi todos los ejercicios tipo "la empresa quiere
poder agregar nuevos tipos de X sin modificar el código existente".

---

## 5. Principios SOLID

Este es el tema que **siempre** aparece en la justificación del final. Tenés que poder
nombrar cada principio, explicarlo con tus palabras, y decir **dónde** se aplica en tu propio
diseño.

### S – Single Responsibility Principle (Responsabilidad única)
Una clase debe tener una sola razón para cambiar. Ejemplo: separar `CalculadoraDeCosto` (que
solo calcula precios) de `RegistroDeMetricas` (que solo registra estadísticas). Si mezclás
las dos responsabilidades en una sola clase, cualquier cambio en la forma de registrar
métricas te obliga a tocar la lógica de cálculo de costos, y viceversa.

### O – Open/Closed Principle (Abierto/cerrado)
El código debe estar abierto a extensión pero cerrado a modificación. Se logra con
abstracciones (interfaces/clases abstractas) + polimorfismo: para agregar un vehículo nuevo,
creás una clase nueva que implemente la interfaz, **sin tocar** las clases existentes ni el
código que las usa.

```typescript
// Agregar un nuevo vehículo NO requiere modificar Bicicleta, Auto, etc.
class Monopatin extends Vehiculo {
  calcularCosto(distanciaKm: number): number {
    return distanciaKm * 30;
  }
}
```

### L – Liskov Substitution Principle (Sustitución de Liskov)
Una subclase debe poder reemplazar a su clase base sin romper el programa. Si `Auto extends
Vehiculo`, en cualquier lugar donde se use un `Vehiculo` tiene que poder ponerse un `Auto` sin
que explote nada ni que cambie el contrato esperado (por ejemplo, que `calcularCosto` nunca
devuelva un valor negativo o lance una excepción inesperada que la clase base no lanzaba).

### I – Interface Segregation Principle (Segregación de interfaces)
Es mejor tener varias interfaces chicas y específicas que una sola interfaz gigante que
obligue a las clases a implementar métodos que no necesitan. Ejemplo: en vez de una interfaz
`Vehiculo` con `calcularCosto()`, `cargarBateria()`, `llevarPasajeros()` todo junto (y que un
monopatín se vea obligado a implementar `llevarPasajeros` sin sentido), separar en interfaces
más chicas según lo que cada tipo realmente necesita.

### D – Dependency Inversion Principle (Inversión de dependencias)
Los módulos de alto nivel no deben depender de módulos de bajo nivel; ambos deben depender de
abstracciones. En la práctica: una clase no debe crear (`new`) directamente sus
dependencias concretas, sino recibir una abstracción (interfaz) por constructor.

```typescript
class ServicioDeViaje {
  // Depende de la ABSTRACCIÓN, no de una clase concreta
  constructor(private calculadora: CalculadoraDeCosto) {}

  procesarViaje(distancia: number): number {
    return this.calculadora.calcularCosto(distancia, 0);
  }
}
```

**Tip para el final**: cuando te pidan "justificar SOLID", no alcanza con nombrar el
principio. Señalá la clase concreta de tu diagrama y decí explícitamente qué problema evita.

---

## 6. Estructuras de datos: Listas, Pilas, Colas

### 6.1 Listas

Colección ordenada de elementos, con acceso por índice. En TS se usa `Array`, pero en el
final probablemente te pidan implementar una **lista enlazada** a mano.

```typescript
class Nodo<T> {
  valor: T;
  siguiente: Nodo<T> | null = null;
  constructor(valor: T) { this.valor = valor; }
}

class ListaEnlazada<T> {
  private cabeza: Nodo<T> | null = null;

  agregar(valor: T): void {
    const nuevo = new Nodo(valor);
    if (!this.cabeza) { this.cabeza = nuevo; return; }
    let actual = this.cabeza;
    while (actual.siguiente) actual = actual.siguiente;
    actual.siguiente = nuevo;
  }

  imprimir(): void {
    let actual = this.cabeza;
    const valores: T[] = [];
    while (actual) { valores.push(actual.valor); actual = actual.siguiente; }
    console.log(valores.join(" -> "));
  }
}
```

Complejidad: agregar al final O(n) si no se guarda referencia a la cola; acceso por índice
O(n) (a diferencia de un array, que es O(1)).

### 6.2 Pilas (Stack) – LIFO (Last In, First Out)

El último elemento que entra es el primero que sale. Operaciones: `push` (apilar), `pop`
(desapilar), `peek/top` (ver el tope sin sacarlo).

```typescript
class Pila<T> {
  private elementos: T[] = [];

  push(valor: T): void { this.elementos.push(valor); }
  pop(): T | undefined { return this.elementos.pop(); }
  peek(): T | undefined { return this.elementos[this.elementos.length - 1]; }
  estaVacia(): boolean { return this.elementos.length === 0; }
}
```

Usos típicos: deshacer/rehacer (undo/redo), verificación de paréntesis balanceados, pila de
llamadas de funciones (call stack), backtracking.

### 6.3 Colas (Queue) – FIFO (First In, First Out)

El primer elemento que entra es el primero que sale. Operaciones: `enqueue` (encolar),
`dequeue` (desencolar).

```typescript
class Cola<T> {
  private elementos: T[] = [];

  enqueue(valor: T): void { this.elementos.push(valor); }
  dequeue(): T | undefined { return this.elementos.shift(); }
  frente(): T | undefined { return this.elementos[0]; }
  estaVacia(): boolean { return this.elementos.length === 0; }
}
```

Usos típicos: colas de impresión, procesamiento de tareas en orden de llegada, algoritmos de
recorrido BFS (breadth-first search).

**Tabla comparativa rápida** (muy típica en preguntas de final):

| Estructura | Orden de salida | Analogía |
|----------------|----------------|----------------|
| Pila (Stack)   | LIFO           | Pila de platos |
| Cola (Queue)   | FIFO           | Fila del banco |
| Lista enlazada | Según posición | Cadena de vagones de tren |

---

## 7. Patrones de diseño

Los patrones son soluciones reutilizables a problemas de diseño frecuentes. Se dividen en
tres familias. Para el final, lo más importante es **reconocer cuál aplica según el
enunciado**, no memorizar el diagrama UML de memoria.

### 7.1 Creacionales – resuelven "cómo se crean los objetos"

**Factory Method**: define un método para crear objetos, dejando que las subclases decidan
qué clase concreta instanciar. Es EL patrón que se usa cuando el enunciado dice "según el
tipo de vehículo seleccionado" o "según el tipo de producto".

```typescript
class VehiculoFactory {
  static crear(tipo: string, marca: string): Vehiculo {
    switch (tipo) {
      case "bicicleta": return new Bicicleta(marca);
      case "auto": return new Auto(marca);
      case "moto": return new Moto(marca);
      default: throw new Error("Tipo de vehículo no soportado");
    }
  }
}
```

**Singleton**: garantiza que una clase tenga una única instancia, accesible globalmente desde
cualquier parte de la aplicación. Es EL patrón que se usa cuando el enunciado dice "sistema
centralizado de métricas... único en toda la aplicación... accesible desde cualquier módulo".

```typescript
class RegistroDeMetricas {
  private static instancia: RegistroDeMetricas;
  private viajesPorTipo: Map<string, number> = new Map();

  private constructor() {} // constructor privado: nadie hace "new" desde afuera

  static getInstancia(): RegistroDeMetricas {
    if (!RegistroDeMetricas.instancia) {
      RegistroDeMetricas.instancia = new RegistroDeMetricas();
    }
    return RegistroDeMetricas.instancia;
  }

  registrarViaje(tipo: string): void {
    this.viajesPorTipo.set(tipo, (this.viajesPorTipo.get(tipo) ?? 0) + 1);
  }
}

// En cualquier parte del código:
RegistroDeMetricas.getInstancia().registrarViaje("Auto");
```

**Builder**: separa la construcción de un objeto complejo (con muchos parámetros opcionales)
de su representación final, armándolo paso a paso.

### 7.2 Estructurales – resuelven "cómo se componen las clases entre sí"

**Decorator**: agrega funcionalidad a un objeto dinámicamente, envolviéndolo, sin modificar
su clase. Es EL patrón que se usa para el caso de "Promo Verano" y "Promo Bienestar Total" del
ejercicio del gimnasio: cada promoción "envuelve" el precio base y le suma su propia lógica
de descuento, y se pueden combinar/agregar nuevas sin tocar las existentes.

```typescript
interface Cotizable {
  calcularPrecio(): number;
}

class PackBase implements Cotizable {
  constructor(private precioBase: number) {}
  calcularPrecio(): number { return this.precioBase; }
}

class PromoVerano implements Cotizable {
  constructor(private interno: Cotizable) {}
  calcularPrecio(): number {
    return this.interno.calcularPrecio() * 0.85; // 15% off
  }
}

class PromoBienestarTotal implements Cotizable {
  constructor(private interno: Cotizable) {}
  calcularPrecio(): number {
    return this.interno.calcularPrecio() * 0.90; // 10% off
  }
}

// Uso: se pueden apilar decoradores sin modificar las clases existentes
let pack: Cotizable = new PackBase(60000);
pack = new PromoVerano(pack);
pack = new PromoBienestarTotal(pack);
console.log(pack.calcularPrecio());
```

**Adapter**: convierte la interfaz de una clase en otra interfaz que el cliente espera. Útil
para integrar código legado o de terceros sin modificarlo.

**Facade**: provee una interfaz simplificada a un subsistema complejo (varias clases juntas).

### 7.3 De comportamiento – resuelven "cómo se comunican/reparten responsabilidades los objetos"

**Strategy**: define una familia de algoritmos intercambiables, encapsulando cada uno en una
clase separada, y permitiendo intercambiarlos en tiempo de ejecución. Es EL patrón que se usa
cuando el enunciado dice "cada tipo tiene una forma distinta de calcular el costo" y "estas
fórmulas puedan modificarse en el futuro". A veces es difícil distinguirlo del Factory Method:
**Factory Method crea el objeto correcto; Strategy define el algoritmo intercambiable que ese
objeto ejecuta**. Muchas soluciones de examen usan ambos juntos (una Factory que crea la
Strategy adecuada).

```typescript
interface EstrategiaDeCosto {
  calcular(distanciaKm: number, duracionMin: number): number;
}

class EstrategiaAuto implements EstrategiaDeCosto {
  calcular(distanciaKm: number, duracionMin: number): number {
    return distanciaKm * 100 + duracionMin * 5;
  }
}

class ContextoDeViaje {
  constructor(private estrategia: EstrategiaDeCosto) {}
  obtenerCosto(distanciaKm: number, duracionMin: number): number {
    return this.estrategia.calcular(distanciaKm, duracionMin);
  }
}
```

**Observer**: cuando un objeto (sujeto) cambia de estado, notifica automáticamente a una lista
de objetos interesados (observadores). Útil, por ejemplo, si al registrar un viaje varios
módulos distintos necesitan enterarse (métricas, facturación, notificaciones).

**Template Method**: define el esqueleto de un algoritmo en la clase base, dejando que las
subclases redefinan ciertos pasos puntuales sin cambiar la estructura general.

### 7.4 Tabla resumen "enunciado → patrón" (muy útil para el final)

| Frase típica en el enunciado | Patrón probable |
|---|---|
| "según el tipo seleccionado, crear el objeto correspondiente" | Factory Method |
| "único en toda la aplicación, accesible desde cualquier módulo" | Singleton |
| "cada tipo calcula el costo/precio de forma distinta" y "que se pueda modificar la fórmula sin tocar el resto" | Strategy |
| "aplicar promociones/descuentos que se pueden combinar y agregar nuevas en el futuro" | Decorator |
| "notificar a varios módulos cuando pasa algo" | Observer |
| "simplificar el acceso a un subsistema complejo" | Facade |
| "adaptar una librería externa a la interfaz que necesito" | Adapter |

---

## 8. Cómo resolver un ejercicio de final – método paso a paso

Mirando tus dos prácticas (EcoTransport y Gimnasio), el examen siempre pide lo mismo con
distinta "capa" de historia. Método sugerido:

1. **Identificar las entidades del dominio** (sustantivos del enunciado): Vehículo, Plan,
   Clase, Pack, Promoción, Métrica...
2. **Identificar qué varía y qué es fijo**: "cada tipo calcula distinto" → necesitás una
   abstracción (interfaz o clase abstracta) + Strategy o Factory Method.
3. **Identificar si hay algo "único y global"**: sistema de métricas, contador, registro
   centralizado → Singleton.
4. **Identificar si hay combinaciones/modificadores que se apilan**: promociones, descuentos,
   extras → Decorator.
5. **Dibujar el diagrama de clases** con las relaciones (herencia para "es un", composición
   para "tiene un", implementación de interfaz con línea punteada + triángulo vacío).
6. **Escribir el código mínimo** que resuelva el cálculo pedido, usando las clases del
   diagrama.
7. **Redactar la justificación**: por cada clase, una frase de "por qué existe" + qué
   principio SOLID cumple + qué patrón aplica. No hace falta un párrafo largo por clase, con
   2-3 líneas concretas alcanza y queda más claro.

---

## 9. Ejercicio resuelto (estilo EcoTransport)

Resumen de una solución completa para practicar, usando lo visto arriba:

**Clases principales**:
- `Vehiculo` (clase abstracta) — define el contrato `calcularCosto()`.
- `Monopatin`, `Bicicleta`, `Moto`, `Auto` (heredan de `Vehiculo`) — cada una implementa su
  propia fórmula.
- `VehiculoFactory` — crea el vehículo correcto según el tipo pedido (Factory Method).
- `RegistroDeMetricas` — Singleton, único en toda la app, guarda cantidad de viajes, distancia
  total, energía consumida, costo acumulado por tipo y ranking de uso.
- `ServicioDeViajes` — orquesta: pide el vehículo a la Factory, calcula el costo, y lo reporta
  al `RegistroDeMetricas`.

```typescript
abstract class Vehiculo {
  abstract calcularCosto(distanciaKm: number, duracionMin: number): number;
  abstract get tipo(): string;
}

class Bicicleta extends Vehiculo {
  get tipo() { return "Bicicleta"; }
  calcularCosto(distanciaKm: number): number { return distanciaKm * 50; }
}

class Auto extends Vehiculo {
  get tipo() { return "Auto"; }
  calcularCosto(distanciaKm: number, duracionMin: number): number {
    return distanciaKm * 100 + duracionMin * 8;
  }
}

class VehiculoFactory {
  static crear(tipo: string): Vehiculo {
    switch (tipo) {
      case "bicicleta": return new Bicicleta();
      case "auto": return new Auto();
      default: throw new Error("Tipo no soportado");
    }
  }
}

class RegistroDeMetricas {
  private static instancia: RegistroDeMetricas;
  private costoPorTipo: Map<string, number> = new Map();
  private viajesPorTipo: Map<string, number> = new Map();

  private constructor() {}

  static getInstancia(): RegistroDeMetricas {
    if (!this.instancia) this.instancia = new RegistroDeMetricas();
    return this.instancia;
  }

  registrar(tipo: string, costo: number): void {
    this.costoPorTipo.set(tipo, (this.costoPorTipo.get(tipo) ?? 0) + costo);
    this.viajesPorTipo.set(tipo, (this.viajesPorTipo.get(tipo) ?? 0) + 1);
  }

  ranking(): string[] {
    return [...this.viajesPorTipo.entries()]
      .sort((a, b) => b[1] - a[1])
      .map(([tipo]) => tipo);
  }
}

class ServicioDeViajes {
  procesarViaje(tipoVehiculo: string, distanciaKm: number, duracionMin: number): number {
    const vehiculo = VehiculoFactory.crear(tipoVehiculo);
    const costo = vehiculo.calcularCosto(distanciaKm, duracionMin);
    RegistroDeMetricas.getInstancia().registrar(vehiculo.tipo, costo);
    return costo;
  }
}

// Uso
const servicio = new ServicioDeViajes();
console.log(servicio.procesarViaje("bicicleta", 10, 20));
console.log(RegistroDeMetricas.getInstancia().ranking());
```

**Justificación resumida (modelo para copiar el formato)**:
- `Vehiculo`: clase abstracta que define el contrato común → cumple **Open/Closed** (se
  agregan vehículos nuevos sin tocar código existente) y habilita **polimorfismo**.
- `VehiculoFactory`: centraliza la creación → **Single Responsibility** (nadie más decide
  cómo instanciar vehículos) y aplica **Factory Method**.
- `RegistroDeMetricas`: única instancia global → aplica **Singleton**; separa la
  responsabilidad de "medir" de la de "calcular costo" → **Single Responsibility**.
- `ServicioDeViajes`: depende de las abstracciones `Vehiculo`/`Factory`, no de clases
  concretas → **Dependency Inversion**.

---

### Resumen para repasar el día anterior

1. POO: encapsulamiento, herencia (*is-a*), composición (*has-a*), polimorfismo (inclusión).
2. Excepciones propias + try/catch/finally; tests con Arrange-Act-Assert.
3. SOLID: S (una responsabilidad), O (extender sin modificar), L (subclases sustituibles),
   I (interfaces chicas y específicas), D (depender de abstracciones).
4. Estructuras: Pila = LIFO, Cola = FIFO, Lista enlazada = nodos encadenados.
5. Patrones: "según el tipo → Factory Method", "único y global → Singleton", "fórmula
   intercambiable → Strategy", "descuentos que se combinan → Decorator".
6. En el final: identificá entidades → identificá qué varía → elegí patrón → diagrama →
   código → justificación con SOLID explícito por clase.

¡Éxitos con el final!
