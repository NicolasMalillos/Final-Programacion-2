# Programación II desde Cero – Guía para el Final

Esta guía asume que no sabés nada del tema. Cada concepto se explica primero con una
analogía de la vida real, después con una definición simple, y después con código.

---

## Índice

0. ¿Qué es la Programación Orientada a Objetos (POO), en criollo?
1. Clases y objetos
2. Encapsulamiento
3. Herencia
4. Polimorfismo
5. Composición
6. Clases abstractas e interfaces
7. Diagramas de clase y de secuencia
8. Excepciones (manejo de errores)
9. Pruebas unitarias (testing)
10. Colecciones
11. Principios SOLID
12. Complejidad / notación Big O
13. Estructuras de datos: Pila, Cola, Lista enlazada
14. Patrones de diseño
15. Cómo encarar un ejercicio de final

---

## 0. ¿Qué es la POO, en criollo?

Programar "orientado a objetos" significa organizar el código simulando **cosas del mundo
real** como si fueran objetos con **características** (datos) y **comportamientos**
(acciones).

Pensalo así: en vez de escribir un programa como una receta larga de instrucciones sueltas,
lo pensás como un conjunto de "entidades" que interactúan entre sí. Por ejemplo, en un sistema
de una empresa de alquiler de vehículos, pensás en un objeto `Auto`, un objeto `Bicicleta`,
un objeto `Cliente`, y cada uno "sabe" hacer ciertas cosas y "sabe" ciertos datos sobre sí
mismo.

Esto no es más que una forma de organizar el código para que sea más fácil de entender, de
modificar y de hacer crecer sin que se vuelva un caos.

---

## 1. Clases y objetos

**Analogía**: pensá en un plano de una casa. El plano no es la casa en sí, es la
*descripción* de cómo construirla. Con ese mismo plano podés construir muchas casas
distintas (todas con la misma estructura, pero cada una con sus propios muebles adentro).

- **Clase** = el plano. Define qué datos va a tener el objeto y qué acciones puede hacer.
- **Objeto** (o **instancia**) = una casa construida a partir de ese plano. Cada objeto tiene
  sus propios valores, aunque todos comparten la misma estructura.

```typescript
// La CLASE es el plano
class Persona {
  nombre: string;
  edad: number;

  constructor(nombre: string, edad: number) {
    this.nombre = nombre;
    this.edad = edad;
  }

  saludar(): void {
    console.log(`Hola, soy ${this.nombre}`);
  }
}

// Los OBJETOS son las casas construidas con ese plano
const persona1 = new Persona("Nico", 25);
const persona2 = new Persona("Ana", 30);

persona1.saludar(); // "Hola, soy Nico"
persona2.saludar(); // "Hola, soy Ana"
```

`persona1` y `persona2` son dos objetos distintos, cada uno con sus propios valores de
`nombre` y `edad`, pero ambos "salen" del mismo plano (`Persona`).

El `constructor` es un método especial que se ejecuta automáticamente cuando creás un objeto
nuevo con `new`. Sirve para dejar el objeto "armado" con sus valores iniciales.

---

## 2. Encapsulamiento

**Analogía**: pensá en un cajero automático. Vos no metés la mano físicamente en la bóveda
del banco para sacar plata — usás una interfaz controlada (la pantalla, el teclado) que
valida todo antes de darte el dinero. El banco **oculta** el mecanismo interno y solo te deja
interactuar de formas seguras y controladas.

**Definición simple**: encapsular significa esconder los datos internos de un objeto, para
que nadie pueda modificarlos libremente desde afuera sin control. Solo se puede acceder a
esos datos a través de "puertas" controladas: los métodos públicos.

En TypeScript, marcás un dato como "escondido" con la palabra `private`:

```typescript
class CuentaBancaria {
  private saldo: number; // "private" = nadie de afuera puede tocar esto directamente

  constructor(saldoInicial: number) {
    this.saldo = saldoInicial;
  }

  depositar(monto: number): void {
    if (monto <= 0) throw new Error("Monto inválido");
    this.saldo += monto;
  }
}

const cuenta = new CuentaBancaria(1000);
cuenta.depositar(500); // OK, pasa por la "puerta controlada"
// cuenta.saldo = -99999; // ESTO DA ERROR porque saldo es private, no se puede tocar directo
```

Los tres niveles de "quién puede ver esto":
- **`public`** (por defecto si no ponés nada): cualquiera puede acceder.
- **`private`**: solo la propia clase puede acceder.
- **`protected`**: la propia clase y sus subclases (las que heredan de ella) pueden acceder.

### Getters y setters

Son métodos especiales para leer (`get`) y modificar (`set`) un dato privado, pero
**usando la sintaxis de una propiedad normal** (sin paréntesis), en vez de la sintaxis de
llamar a un método.

```typescript
class CuentaBancaria {
  private saldo: number;

  constructor(saldoInicial: number) {
    this.saldo = saldoInicial;
  }

  // GETTER: para leer el valor
  get saldoActual(): number {
    return this.saldo;
  }

  // SETTER: para modificar el valor, con control
  set saldoActual(nuevoValor: number) {
    if (nuevoValor < 0) throw new Error("El saldo no puede ser negativo");
    this.saldo = nuevoValor;
  }
}

const cuenta = new CuentaBancaria(1000);
console.log(cuenta.saldoActual); // se LEE como si fuera un campo → 1000
cuenta.saldoActual = 500;        // se ASIGNA como si fuera un campo, pero pasa por el setter
```

La ventaja: por fuera parece un simple campo (`cuenta.saldoActual`), pero por dentro es un
método que valida antes de dejar pasar el cambio. Esa es la esencia del encapsulamiento: el
dato real está escondido, y el afuera solo interactúa por una puerta controlada.

---

## 3. Herencia

**Analogía**: pensá en una relación biológica de "padre e hijo". El hijo hereda
características del padre (ojos, altura), pero además puede tener las suyas propias.

**Definición simple**: herencia es cuando una clase (llamada **subclase** o **clase hija**)
reutiliza los atributos y métodos de otra clase (llamada **superclase** o **clase padre**).
Se usa cuando hay una relación del tipo **"es un/a"**: un Auto **es un** Vehículo, una
Bicicleta **es un** Vehículo.

```typescript
class Vehiculo {
  constructor(protected marca: string) {}

  arrancar(): void {
    console.log(`El vehículo de marca ${this.marca} está arrancando`);
  }
}

class Auto extends Vehiculo { // Auto "hereda de" Vehiculo
  tocarBocina(): void {
    console.log("¡Bip bip!");
  }
}

const miAuto = new Auto("Toyota");
miAuto.arrancar();     // heredado de Vehiculo — funciona sin que Auto lo escriba de nuevo
miAuto.tocarBocina();  // propio de Auto
```

`Auto` no tuvo que volver a escribir el método `arrancar()`: lo heredó gratis de `Vehiculo`
con la palabra clave `extends`. Esto evita repetir código.

**¿Cuándo NO usar herencia?** Cuando la relación no es realmente "es un tipo de". Si estás
forzando una relación que no tiene sentido natural, probablemente lo que necesitás es
composición (ver punto 5).

---

## 4. Polimorfismo

**Analogía**: pensá en un control remoto universal. Apretás el mismo botón "encender" y
funciona distinto según el aparato: si es el tele, prende la pantalla; si es el aire
acondicionado, prende el compresor. Mismo botón (misma "interfaz"), comportamiento distinto
según el objeto real.

**Definición simple**: polimorfismo es la capacidad de tratar objetos de distintas clases a
través de una misma interfaz o clase base, y que cada uno responda "a su manera" cuando se
llama al mismo método.

```typescript
abstract class Vehiculo {
  abstract calcularCosto(distanciaKm: number): number; // cada tipo lo hace distinto
}

class Bicicleta extends Vehiculo {
  calcularCosto(distanciaKm: number): number {
    return distanciaKm * 50; // tarifa fija
  }
}

class Auto extends Vehiculo {
  calcularCosto(distanciaKm: number): number {
    return distanciaKm * 100; // tarifa más cara
  }
}

// Polimorfismo en acción: tratamos a TODOS como "Vehiculo",
// sin importar cuál es cuál, y cada uno calcula a su manera
const vehiculos: Vehiculo[] = [new Bicicleta(), new Auto()];

for (const v of vehiculos) {
  console.log(v.calcularCosto(10)); // 500, después 1000 — cada uno responde distinto
}
```

Esto es súper poderoso: el código que recorre `vehiculos` **no necesita saber** qué tipo
específico es cada uno. Solo confía en que todos saben responder a `calcularCosto()`. Si el
día de mañana agregás una `Moto`, este `for` no necesita cambiar ni una línea.

---

## 5. Composición

**Analogía**: pensá en un auto de verdad. El auto **tiene un** motor, **tiene** ruedas,
**tiene** un volante. El auto no "es un" motor — el auto está *compuesto* por partes.

**Definición simple**: composición es cuando una clase contiene una instancia de otra clase
como parte de su estado (un atributo), en vez de heredar de ella. Se usa cuando la relación
es **"tiene un/a"** (*has-a*), no "es un/a".

```typescript
class Motor {
  encender(): void {
    console.log("Motor encendido");
  }
}

class Auto {
  private motor: Motor; // Auto "tiene un" Motor (no "es un" Motor)

  constructor() {
    this.motor = new Motor();
  }

  arrancar(): void {
    this.motor.encender(); // el Auto le delega la tarea a su Motor
  }
}
```

**¿Por qué preferir composición en vez de herencia a veces?** Porque es más flexible. Si el
Auto heredara de Motor, quedaría "pegado" para siempre a un solo tipo de motor. Con
composición, se puede cambiar de motor en cualquier momento (por ejemplo, inyectando distintos
tipos de motor) sin tener que rehacer toda la jerarquía de clases.

**Truco para no confundirte nunca más**: preguntate *"¿B es un tipo de A, o B simplemente usa
o contiene a A?"*. Si es lo primero → herencia. Si es lo segundo → composición.

---

## 6. Clases abstractas e interfaces

**Analogía de clase abstracta**: pensá en el "plano genérico de un instrumento musical". Ese
plano dice "todo instrumento debe poder `tocarSonido()`", pero no dice *cómo* suena
exactamente — eso lo define cada instrumento concreto (guitarra, piano). Además, ese plano
genérico puede tener algunas partes ya resueltas en común (por ejemplo, todos los instrumentos
tienen un método `afinar()` que funciona igual para todos).

**Analogía de interfaz**: pensá en un enchufe. No importa qué aparato conectes (una tele, un
cargador, una heladera) — todos respetan el mismo "contrato" de forma y voltaje del enchufe.
La interfaz no te dice *cómo* funciona el aparato por dentro, solo te garantiza que va a
"encajar" de cierta forma.

| | Clase abstracta | Interfaz |
|---|---|---|
| ¿Puede tener código ya escrito? | Sí, puede tener métodos con implementación | No, es solo un contrato ("qué métodos debe tener") |
| ¿Puede tener atributos/estado? | Sí | No |
| ¿De cuántas puede "heredar/implementar" una clase? | Solo de una clase abstracta | De varias interfaces a la vez |

```typescript
// Clase abstracta: no se puede instanciar directamente, es un molde a medio completar
abstract class Vehiculo {
  constructor(protected marca: string) {}
  abstract calcularCosto(distanciaKm: number): number; // cada subclase DEBE completar esto
}

// Interfaz: puro contrato, ningún método tiene código
interface CalculadoraDeCosto {
  calcularCosto(distanciaKm: number): number;
}
```

**Cuándo usar cada una** (típico en el final): si el enunciado dice "la empresa quiere poder
agregar tipos nuevos sin modificar el código existente", casi siempre te están pidiendo una
interfaz o clase abstracta + polimorfismo.

---

## 7. Diagramas de clase y de secuencia

**Diagrama de clases**: es un dibujo que muestra qué clases existen, qué datos y métodos
tiene cada una, y cómo se relacionan entre sí. Es como el "mapa" de todo el sistema.

Símbolos que tenés que reconocer:
- `+` = público, `-` = privado, `#` = protegido (antes del nombre del atributo/método)
- Flecha con **triángulo vacío**: herencia (o implementación de interfaz, en ese caso con
  línea punteada)
- **Rombo relleno**: composición (el "todo" controla totalmente a la "parte" — si se destruye
  el auto, se destruye el motor con él)
- **Rombo vacío**: agregación (relación más débil — la parte puede existir sin el todo)

**Diagrama de secuencia**: en vez de mostrar la estructura general, muestra **paso a paso, en
orden de tiempo**, cómo se van llamando los métodos entre objetos para resolver **una
situación puntual** (por ejemplo: "cómo se calcula el costo de un viaje"). Se usa cuando
querés mostrar el "cómo interactúan" y no solo el "qué existe".

---

## 8. Excepciones (manejo de errores)

**Analogía**: pensá en una alarma de incendio. Cuando algo sale mal (hay humo), la alarma
"interrumpe" todo lo que está pasando para avisar del problema, en vez de que la gente siga
como si nada hasta que sea demasiado tarde.

**Definición simple**: una excepción es un mecanismo para avisar que algo salió mal, que
**interrumpe** el flujo normal del programa hasta que alguien la "atrapa" y decide qué hacer.

```typescript
// Creamos un tipo de error propio, para representar un problema específico del negocio
class SaldoInsuficienteError extends Error {
  constructor(mensaje: string) {
    super(mensaje);
    this.name = "SaldoInsuficienteError";
  }
}

function retirar(saldo: number, monto: number): number {
  if (monto > saldo) {
    throw new SaldoInsuficienteError("No hay saldo suficiente"); // "lanzamos" el error
  }
  return saldo - monto;
}

try {
  retirar(100, 500); // esto va a fallar
} catch (error) {
  // acá "atrapamos" el error y decidimos qué hacer
  console.log("Hubo un problema:", (error as Error).message);
} finally {
  // esto se ejecuta SIEMPRE, haya habido error o no
  console.log("Operación terminada");
}
```

- `throw` = "lanzo" el error.
- `try { ... }` = "intento" ejecutar este código, que puede fallar.
- `catch (error) { ... }` = si algo dentro del `try` falló, acá lo atrapo y manejo.
- `finally { ... }` = esto se ejecuta pase lo que pase (haya error o no).

**Regla importante**: no hay que usar excepciones para cosas normales y esperables del
programa (por ejemplo, no lances una excepción solo porque un campo de búsqueda no encontró
resultados) — son para situaciones realmente excepcionales/de error.

---

## 9. Pruebas unitarias (testing)

**Analogía**: pensá en probar cada pieza de un auto por separado antes de armarlo entero — 
probás que el motor arranque, que los frenos frenen, que las luces prendan — cada cosa por su
cuenta, para detectar problemas temprano y saber exactamente qué pieza falló.

**Definición simple**: una prueba unitaria (unit test) es un pedacito de código que verifica
que **una función o método específico** haga lo que se espera, de forma aislada del resto del
sistema.

Se organiza con el patrón **AAA**:
- **Arrange** (preparar): armás los datos/objetos necesarios para la prueba.
- **Act** (actuar): ejecutás la acción que querés probar.
- **Assert** (verificar): chequeás que el resultado sea el esperado.

```typescript
test("calcularCosto de Bicicleta cobra tarifa fija por km", () => {
  // Arrange: preparo el objeto que voy a probar
  const bici = new Bicicleta();

  // Act: ejecuto la acción
  const costo = bici.calcularCosto(10);

  // Assert: verifico que el resultado sea el esperado
  expect(costo).toBe(500);
});
```

Otros conceptos relacionados:
- **Mock/Stub**: un objeto "falso" que simula el comportamiento de una dependencia real (por
  ejemplo, simular una base de datos sin conectarte a una de verdad), para poder probar una
  pieza de forma aislada.
- **Edge case** (caso límite): probar con valores extremos (0, negativos, vacío) para
  asegurarte de que el código no se rompa en esos casos.

---

## 10. Colecciones

**Definición simple**: una colección es una estructura para guardar **varios elementos
juntos**, en vez de tener una variable por cada uno.

En TypeScript, las más comunes son:
- **`Array`**: lista ordenada de elementos, accesibles por posición (índice).
- **`Map`**: guarda pares de "clave → valor" (como un diccionario: buscás por clave, no por
  posición).
- **`Set`**: colección de elementos únicos (no permite duplicados).

```typescript
const nombres: string[] = ["Ana", "Nico", "Juan"]; // Array

const metricas = new Map<string, number>(); // Map: clave (string) → valor (number)
metricas.set("Bicicleta", 0);
metricas.set("Bicicleta", metricas.get("Bicicleta")! + 1); // ahora vale 1
```

**Interfaces + colecciones**: cuando tenés una interfaz común (por ejemplo,
`CalculadoraDeCosto`), podés guardar en un Array elementos de distintas clases concretas,
siempre que todas cumplan esa interfaz — y eso conecta directo con el polimorfismo del punto 4.

---

## 11. Principios SOLID

SOLID son 5 reglas para diseñar clases de forma que el código sea fácil de mantener y de
hacer crecer sin romper todo. Es el tema que **siempre** te van a pedir justificar en el
final.

### S — Single Responsibility (Responsabilidad única)

**Analogía**: un empleado que solo hace una tarea específica (el cajero solo cobra, no
también limpia, no también hace pedidos) es más fácil de reemplazar o de entrenar que uno que
hace de todo un poco.

**Regla**: cada clase debe tener **una sola razón para cambiar**, es decir, una sola
responsabilidad.

```typescript
// MAL: esta clase mezcla dos responsabilidades distintas
class Vehiculo {
  calcularCosto(distanciaKm: number): number { return distanciaKm * 100; }
  guardarEnBaseDeDatos(): void { /* ... */ } // esto no debería estar acá
}

// BIEN: cada cosa en su propia clase
class Vehiculo {
  calcularCosto(distanciaKm: number): number { return distanciaKm * 100; }
}
class RepositorioDeVehiculos {
  guardar(vehiculo: Vehiculo): void { /* ... */ }
}
```

### O — Open/Closed (Abierto/cerrado)

**Analogía**: un enchufe múltiple — podés conectar aparatos nuevos sin tener que romper la
pared y recablear la instalación eléctrica.

**Regla**: el código debe estar **abierto a extensión** (podés agregar cosas nuevas) pero
**cerrado a modificación** (no hace falta tocar el código que ya funciona).

```typescript
// Agregar un vehículo nuevo NO requiere tocar Vehiculo, Bicicleta, ni Auto
class Monopatin extends Vehiculo {
  calcularCosto(distanciaKm: number): number { return distanciaKm * 30; }
}
```

### L — Liskov Substitution (Sustitución de Liskov)

**Analogía**: si pedís "un vaso" en cualquier bar, no importa cuál te den (de vidrio, de
plástico) — todos tienen que poder cumplir la función básica de "contener líquido" sin
sorpresas raras.

**Regla**: una subclase tiene que poder **reemplazar** a su clase padre en cualquier parte del
código, sin romper nada ni comportarse de forma inesperada.

### I — Interface Segregation (Segregación de interfaces)

**Analogía**: un control remoto con 200 botones para funciones que casi nadie usa es peor que
varios controles chicos, cada uno con los botones que realmente necesitás.

**Regla**: mejor varias interfaces chicas y específicas, que una sola interfaz gigante que
obligue a implementar métodos que a algunas clases ni les sirven.

### D — Dependency Inversion (Inversión de dependencias)

**Analogía**: un enchufe universal en vez de tener el cable soldado directamente al aparato —
así podés cambiar de fuente de energía sin desarmar el aparato entero.

**Regla**: las clases no deben depender de otras clases concretas específicas, sino de
**abstracciones** (interfaces). La dependencia se "inyecta" desde afuera (por el constructor,
por ejemplo), en vez de crearla adentro con `new`.

```typescript
class ServicioDeViaje {
  // Depende de la ABSTRACCIÓN (interfaz), no de una clase concreta específica
  constructor(private calculadora: CalculadoraDeCosto) {}
}
```

---

## 12. Complejidad / notación Big O

**Analogía**: pensá en buscar un nombre en una agenda telefónica en papel. Si la agenda está
en orden alfabético, podés abrir directo por la mitad y descartar la mitad de las páginas de
un saque (rápido). Si estuviera desordenada, tendrías que revisar página por página desde el
principio (lento, y cuanto más gorda la agenda, peor).

**Definición simple**: la notación Big O (`O(...)`) describe **cómo crece el tiempo que tarda
un algoritmo** a medida que crece la cantidad de datos (`n`). No mide segundos exactos, mide
la tendencia: *si tengo el doble de datos, ¿tarda el doble? ¿tarda lo mismo? ¿tarda
muchísimo más?*

- **O(1)** — tiempo constante: siempre tarda lo mismo, sin importar cuántos datos haya.
  Ejemplo: acceder a `array[3]` — el sistema calcula la posición exacta al instante.
- **O(n)** — tiempo lineal: tarda proporcional a la cantidad de datos. Ejemplo: recorrer una
  lista entera buscando un elemento — en el peor caso, hay que mirar los `n` elementos.

```typescript
const array = [10, 20, 30, 40, 50];
const valor = array[3]; // O(1): acceso directo, sin importar el tamaño del array

// Recorrer una lista enlazada para agregar al final (sin guardar referencia al último nodo):
let actual = cabeza;
while (actual.siguiente) actual = actual.siguiente; // O(n): hay que recorrer todo
```

Para el final, con esto alcanza: **O(1) = "tarda lo mismo siempre"**, **O(n) = "tarda
proporcional a la cantidad de elementos, en el peor caso hay que recorrerlos todos"**.

---

## 13. Estructuras de datos: Pila, Cola, Lista enlazada

### Pila (Stack) — LIFO

**Analogía**: una pila de platos. Apilás uno arriba del otro; cuando sacás uno, sacás el de
arriba (el último que pusiste), no el de abajo.

**LIFO = Last In, First Out** ("el último que entra es el primero que sale").

```typescript
class Pila<T> {
  private elementos: T[] = [];
  push(valor: T): void { this.elementos.push(valor); }   // apila arriba
  pop(): T | undefined { return this.elementos.pop(); }  // saca el de arriba
  peek(): T | undefined { return this.elementos[this.elementos.length - 1]; } // mira el de arriba sin sacarlo
}
```

Usos: deshacer/rehacer (undo/redo), verificar que los paréntesis de una expresión estén
balanceados, la "pila de llamadas" de funciones cuando una función llama a otra.

### Cola (Queue) — FIFO

**Analogía**: la fila del banco. El primero que llegó es el primero que atienden.

**FIFO = First In, First Out** ("el primero que entra es el primero que sale").

```typescript
class Cola<T> {
  private elementos: T[] = [];
  enqueue(valor: T): void { this.elementos.push(valor); }   // se suma al final de la fila
  dequeue(): T | undefined { return this.elementos.shift(); } // sale el del frente (el más viejo)
}
```

Usos: colas de impresión, procesar tareas en el orden en que llegaron, algoritmos de
recorrido "por niveles" (BFS).

### Lista enlazada

**Analogía**: una cadena de vagones de tren. Cada vagón (nodo) está enganchado al siguiente,
y para llegar al quinto vagón tenés que pasar primero por los cuatro anteriores — no podés
"teletransportarte" directo a él.

**Definición simple**: colección donde cada elemento (**nodo**) guarda su valor **y** una
referencia al **siguiente** nodo.

```typescript
class Nodo<T> {
  valor: T;
  siguiente: Nodo<T> | null = null;
  constructor(valor: T) { this.valor = valor; }
}
```

Por eso el acceso por índice en una lista enlazada es O(n) (hay que ir nodo por nodo), a
diferencia de un array que es O(1) (acceso directo).

---

## 14. Patrones de diseño

Un patrón de diseño es una **solución ya probada** a un problema de diseño que se repite
mucho. No los tenés que inventar — son "recetas" conocidas que resuelven situaciones típicas.

### Factory Method

**Analogía**: un local de comida rápida. Vos pedís "una hamburguesa" y no te importa el
proceso interno de cómo se arma — el local tiene un "método" interno para producir el
producto que pediste, según el tipo.

**Se usa cuando**: el enunciado dice *"según el tipo seleccionado, crear el objeto
correspondiente"*.

```typescript
class VehiculoFactory {
  static crear(tipo: string): Vehiculo {
    switch (tipo) {
      case "bicicleta": return new Bicicleta();
      case "auto": return new Auto();
      default: throw new Error("Tipo no soportado");
    }
  }
}
```

### Singleton

**Analogía**: el director de una escuela — hay uno solo, y todos los que necesitan hablar con
"el director" hablan siempre con la misma persona, no con una copia distinta cada vez.

**Se usa cuando**: el enunciado dice *"sistema único en toda la aplicación, accesible desde
cualquier módulo"* — típicamente un registro global de métricas o configuración.

```typescript
class RegistroDeMetricas {
  private static instancia: RegistroDeMetricas;
  private constructor() {} // nadie puede hacer "new" desde afuera

  static getInstancia(): RegistroDeMetricas {
    if (!RegistroDeMetricas.instancia) {
      RegistroDeMetricas.instancia = new RegistroDeMetricas();
    }
    return RegistroDeMetricas.instancia; // siempre devuelve la MISMA instancia
  }
}
```

### Strategy

**Analogía**: un GPS que te deja elegir "ruta más rápida", "ruta más corta" o "evitar
peajes" — el objetivo (llegar a destino) es el mismo, pero el algoritmo para calcular el
camino cambia según la estrategia elegida, y se puede intercambiar en cualquier momento.

**Se usa cuando**: el enunciado dice *"cada tipo calcula el costo de una forma distinta, y
esas fórmulas se tienen que poder modificar sin tocar el resto del código"*.

```typescript
interface EstrategiaDeCosto {
  calcular(distanciaKm: number): number;
}

class EstrategiaAuto implements EstrategiaDeCosto {
  calcular(distanciaKm: number): number { return distanciaKm * 100; }
}
```

### Decorator

**Analogía**: pensá en pedir un café y después "decorarlo" agregándole leche, después
agregándole azúcar, después agregándole canela — cada agregado envuelve al anterior, sumando
algo, sin tener que rehacer el café desde cero.

**Se usa cuando**: el enunciado dice *"aplicar descuentos/promociones que se pueden combinar,
y se pueden agregar nuevas en el futuro"*.

```typescript
interface Cotizable {
  calcularPrecio(): number;
}

class PackBase implements Cotizable {
  constructor(private precio: number) {}
  calcularPrecio(): number { return this.precio; }
}

class PromoVerano implements Cotizable {
  constructor(private interno: Cotizable) {} // "envuelve" a otro Cotizable
  calcularPrecio(): number { return this.interno.calcularPrecio() * 0.85; } // 15% off
}

// Uso: se pueden "apilar" descuentos sin modificar las clases existentes
let pack: Cotizable = new PackBase(60000);
pack = new PromoVerano(pack); // le agrego la promo, envolviéndolo
console.log(pack.calcularPrecio());
```

### Tabla resumen "enunciado → patrón"

| Frase típica en el enunciado | Patrón |
|---|---|
| "según el tipo, crear el objeto correspondiente" | Factory Method |
| "único en toda la app, accesible desde cualquier módulo" | Singleton |
| "cada tipo calcula distinto, y la fórmula puede cambiar" | Strategy |
| "descuentos/promos que se combinan y se agregan nuevas" | Decorator |

---

## 15. Cómo encarar un ejercicio de final, paso a paso

1. **Leé el enunciado y subrayá los sustantivos**: esas son tus clases candidatas (Vehículo,
   Plan, Cliente, Pack...).
2. **Preguntate qué varía entre los tipos**: si cada tipo hace algo distinto → necesitás una
   abstracción (interfaz o clase abstracta) + polimorfismo, y probablemente Strategy o
   Factory Method.
3. **Preguntate si hay algo único y global**: un contador, un registro de métricas → Singleton.
4. **Preguntate si hay cosas que se combinan o se apilan**: descuentos, promociones, extras →
   Decorator.
5. **Dibujá el diagrama de clases**: herencia para "es un", composición para "tiene un",
   flecha punteada + triángulo para "implementa una interfaz".
6. **Escribí el código mínimo** que resuelve lo que pide el enunciado, usando las clases del
   diagrama.
7. **Justificá**: por cada clase, 2-3 líneas explicando por qué existe, qué principio SOLID
   cumple, y qué patrón de diseño aplica.

---

### Repaso relámpago (para el último momento)

- **Clase** = plano. **Objeto** = algo construido con ese plano.
- **Encapsular** = esconder datos, exponer solo por métodos controlados (getters/setters).
- **Herencia** = "es un" (Auto es un Vehículo). **Composición** = "tiene un" (Auto tiene un
  Motor).
- **Polimorfismo** = mismo método, comportamiento distinto según el objeto real.
- **Excepciones** = avisar y frenar cuando algo sale mal (`throw`, `try/catch/finally`).
- **Tests** = probar una función sola, con Arrange-Act-Assert.
- **SOLID**: S-una responsabilidad, O-extender sin modificar, L-subclases reemplazables,
  I-interfaces chicas, D-depender de abstracciones.
- **O(1)** = siempre tarda igual. **O(n)** = tarda según la cantidad de datos.
- **Pila** = LIFO (plato de arriba). **Cola** = FIFO (fila del banco). **Lista enlazada** =
  vagones de tren encadenados.
- **Factory** = crea según el tipo. **Singleton** = una sola instancia global. **Strategy** =
  fórmula intercambiable. **Decorator** = envolver para sumar comportamiento (descuentos).
