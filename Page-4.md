# Frameworks Reactivos
Los frameworks reactivos proporcionan herramientas y abstracciones para facilitar la implementación
de la programación reactiva en aplicaciones. Aquí hay una descripción más detallada de algunos de los
frameworks reactivos más conocidos:

## **ReactiveX (Rx):**
### Descripción:
ReactiveX es una biblioteca que implementa programación reactiva en varios lenguajes de programación,
incluyendo RxJava para Java, RxJS para JavaScript, Rx.NET para .NET, entre otros.
### Conceptos clave:
- Observables y Observadores: Rx utiliza la noción de Observables que emiten secuencias de eventos, y
Observadores que reaccionan ante estos eventos.
- Operadores: Proporciona una amplia variedad de operadores para transformar, combinar y filtrar flujos
de datos de manera declarativa.
- Schedulers: Permite gestionar la ejecución de código en diferentes hilos o contextos, facilitando el
manejo de la concurrencia.

## **Project Reactor:**
### Descripción:
Reactor es un framework de programación reactiva para Java y Kotlin desarrollado por Pivotal.
Es la base de Spring Reactor, utilizado en el ecosistema Spring para construir aplicaciones reactivas.
### Conceptos clave:
- Flujos (Flux) y Mono: Reactor introduce dos tipos principales de secuencias de datos: Flux para secuencias
con cero o más elementos y Mono para secuencias con cero o un elemento.
- Operadores: Ofrece una amplia gama de operadores para transformar y manipular flujos de datos de manera reactiva.
- Schedulers: Al igual que Rx, Reactor utiliza un sistema de planificación para gestionar la concurrencia.

## **Akka:**
### Descripción:
Akka es un framework y modelo de programación para construir sistemas concurrentes y distribuidos en
Scala y Java. Se basa en el modelo de actores para gestionar la concurrencia.
### Conceptos clave:
- Actores: Akka utiliza el modelo de actores para organizar el código en unidades aisladas y concurrentes que se
comunican a través de mensajes.
- Streams: Akka Streams es una extensión que proporciona abstracciones reactivas para trabajar con flujos de datos
de manera declarativa.
- Persistencia: Akka Persistence permite construir sistemas reactivos con capacidad de persistencia.