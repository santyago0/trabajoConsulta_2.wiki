# Operadores
Algunos operadores de la librería RxJS son funciones que pueden ser encadenadas en lo que llamamos la cadena o
pipeline de operadores y que se sitúan entre medias del Observable (productor de la información) y el Observer
(consumidor de la misma) con el objetivo de filtrar, transformar o combinar los valores del Observable/Observables.

## **Operadores de Creación:**
- ```create()```: Convierte una función en un Observable.
- ```of()```: Simplemente convierte una lista de argumentos en una secuencia observable.
- ```from()```: Crea una secuencia Observable de una matriz o un objeto que se puede iterar.

## **Operadores de Transformación:**
- ```map()```: Transforma cada elemento de la secuencia Observable. Se puede considerar similar a la función de map de
para un Array.

## **Operadores de Filtrado:**
- ```filter()```: Filtra los elementos de la colección y solo devuelve los que cumplan la condición de filtro.

## **Operadores de Combinación:**
- ```merge()```: Se suscribe a cada entrada dada y simplemente reenvía todos los valores de todos los observables de entrada
a la salida. La salida observable sólo se completa una vez que se han completado todas las observables de entrada. Cualquier
error entregado por un observable será emitido inmediatamente en la salida del observable.

## ** Operaciones de Multidifusión:**
- ```do()```: Intercepta cada emisión en la fuente y ejecuta una función, pero devuelve una salida que es idéntica a la fuente.
- ```multicast()```: Devuelve un Observable que emite los resultados de la invocación de un selector en los elementos emitidos
por un ConnectableObservable (clase que extiende de Observable) que comparte una sola suscripción al stream subyacente.

## **Operadores de Manejo de Errores:**
- ```catch()```: Detecta errores en el observable para ser manejado devolviendo un nuevo observable o lanzando un error.

## **Operadores de Utilidad:**
- ```toPromise()```: Convierte una secuencia Observable en una promesa compatible con ES2015.
- ```toArray()```: Convierte una secuencia Observable en un array.

## **Operadores condicionales:**
- ```find()```: Emite sólo el primer valor de la fuente Observable que cumple con alguna condición.

## **Operadores matematicos:**
- ```count()```: Cuenta el número de emisiones en la fuente y emite ese número cuando se completa la fuente.