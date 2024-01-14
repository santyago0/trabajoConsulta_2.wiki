# Patrón Observer

El Patrón Observer es un patrón de diseño en el que hay dos tipos de objetos: observadores y sujetos observables.
Un observador es un objeto que observa los cambios de uno o más sujetos; por otro lado un sujeto es un objeto que
mantiene una lista de sus observadores y les notifica automáticamente cuando cambia de estado.

Una definición para el patrón Observer; es una dependencia de uno a varios entre objetos, así cuando un objeto cambia
de estado, todos los que dependen de él sean notificados y actualizados automáticamente". Este patrón es el núcleo de
la programación reactiva. Se ajusta perfectamente al su concepto al proporcionar las estructuras para implementar el
mecanismo produce/react