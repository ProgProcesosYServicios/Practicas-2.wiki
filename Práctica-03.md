Práctica 2.3: Exclusión mutua: el algoritmo de Dekker (primer
intento)

En la práctica 2.1 conseguimos un programa que sufría de condiciones de carrera continuamente) algo que nos permite probar nuestros intentos para evitarla.

La condición de carrera se producía porque el campo _suma era leído primero y modificado un rato después, dando la oportunidad a otra hebra a modiñcarlo entre medias, y que dicha modificación se perdiera. La solución es hacer uso de exclusión mutua sobre el campo _suma de manera que se garantice que únicamente una hebra esta utilizándola. Es decir, desde que se lee el valor (para pasarlo al método sumaN) hasta que se establece el nuevo (cuando vuelve) nadie debe acceder al mismo tiempo al valor de _suma. La porción del código fuente durante el que se utiliza un recurso en exclusión mutua se llama sección critica. Lo que queremos, por tanto, es que el método run() de la clase de la práctica 2.1 sea algo así:
