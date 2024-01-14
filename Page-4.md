# Frameworks Reactivos

## **Spring MVC**
Spring MVC es un subproyecto Spring, un marco de Java para crear aplicaciones web y servicios Restful de forma
óptima y fácil. Sigue el patrón de diseño Modelo-Vista-Controlador e implementa todas las características básicas
de un marco de resorte central como Inversión de Control e Inyección de Dependencia.

El patrón MVC da como resultado la separación de los diferentes aspectos de la aplicación como lógica de entrada,
lógica comercial y lógica de la interfaz de usuario, al mismo tiempo que proporciona un acoplamiento entre los elementos. 

**Aspectos más importantes de Spring MVC:**

- **La Vista:** Éste es responsable de hacer una representación de los modelos y, en general una salida HTML, una vista
representa la información proporcionada en un formato particular. Normalmente, JSP+JSTL se utilizan para crear una página
de vista. Aunque Spring también es compatible con otras tecnologías de visualización como Apache Velocity, Thymeleaf y
FreeMarker.

- **El Controlador:** Procesa las solicitudes de los usuarios, construye un modelo que sea apropiado y luego, lo pasa a
la vista de su representación, Es responsable de administrar el flujo de la aplicación Spring MVC.

- **El Modelo:** los datos de la aplicación son encapsulados, y en general consistirán en POJO.

## **Spring WebFlux**
WebFlux es un framework parte de Spring 5 que está basado en Project Reactor el cual nos ofrece anotaciones para
poder implementar aplicaciones reactivas. WebFlux es una alternativa al tradicional Spring MVC. WebFlux nos ofrece
las siguientes características.

- Non_blocking thread: Los hilos que pueden trabajar de manera concurrente sin tener que esperar a la tarea previa.

- Reactive Stream API: Nos ofrece la posibilidad de crear streams asíncronos que no son bloqueantes.

- Asyncronus data processing: Permite procesar la data de manera asíncrona sin interrumpir la ejecución de la
aplicación principal.

Con WebFlux se pueden crear dos formas de implementaciones reactivas, una mediante anotaciones de SpringBoot en el
controlador muy similar al conocido y clásico Spring MVC, pero ahora haciendo uso de los streams reactivas Flux y Mono
y la segunda es mediante programación funcional. La gran diferencia está en que la segunda esta activa desde que se
inicia la aplicación hasta que esta es finalizada y no requiere decirle a la aplicación mediante anotaciones donde tiene
que manejar las solicitudes como se hace usualmente en Spring MVC.

## **SolidJS**
Se trata de un librería de JavaScript open source creada por Ryan Carniato, y lanzada por primera vez en 2020. Se enfoca
en el rendimiento y la escalabilidad. Está diseñada para ayudar a los desarrolladores a crear aplicaciones web rápidas,
eficientes y reutilizables. Combina la sintaxis y la experiencia de desarrollo de React con el rendimiento de Frameworks
como Svelte. Permite a los desarrolladores construir UIs con herramientas para mejorar los componentes de sus aplicaciones
con reactividad, que es código JavaScript declarativo que vincula la interfaz de usuario con los datos que crea y utiliza.
Está construido sobre herramientas establecidas como JSX y TypeScript, y está integrado con el ecosistema de Vite.

En SolidJS los componentes solo se ejecutan en una ocasión, que es cuando se renderizan por primera vez, en el caso de los
hooks y bindings, solo cuando sus dependencias se actualizan.

Otro punto clave de SolidJS, es que en lugar de usar un Virtual DOM, compila sus plantillas a nodos reales del DOM y los
actualiza con reactividad precisa. El compilador de código de SolidJS transforma el JSX en funciones que crean y actualizan
los nodos del DOM según el estado reactivo.

## **Angular**
Es un framework de ingeniería de software de código abierto que se utiliza para crear aplicaciones web de una sola página.
Los desarrolladores también lo utilizan para crear menús animados para páginas web HTML.
 El framework es una creación de los
ingenieros de Google, Misko Hevery y Adam Abrons. Google lanzó oficialmente la primera versión, AngularJS, en 2012, y la ha
mantenido desde entonces.

Antes del lanzamiento de AngularJS, había otras formas de crear páginas dinámicas. Sin embargo, no eran tan convenientes como
este framework.
 AngularJS usa la arquitectura Modelo-Vista-Controlador (MVC), que se usa en el desarrollo de aplicaciones web.

Este tipo de arquitectura consta de:

- **Modelo:** la estructura de datos que administra la información y recibe información del controlador.

- **Vista:** la representación de la información.

- **Controlador:** responde a la entrada e interactúa con el modelo.