# Práctica 12: Exlusión mutua "atómica"

La práctica 2.1 que motivó el estudio de la exclusión mutua estaba hecha de tal manera que pudiera conseguirse condiciones de carrera fácilmente incluso en sistemas monoprocesador. Sin embargo, el método estático sumaN
no tiene ningún sentido más allá de intentar separar el instante de lectura de la variable que se va a modificar y su escritura con el nuevo valor.

En esta práctica vamos a retocar el programa para hacer desaparecer el método `sumaN ()` de modo que haremos la suma con una única expresión aritmética normal (aunque dentro del for externo). Esto volverá a hacer difícil sufrir condiciones de carrera en sistemas monoprocesador, pero tendrá una programación mucho más razonable.

Haz una copia del proyecto de la [práctica 2.1](https://github.com/ProgProcesosYServicios/Practicas-2/wiki/Pr%C3%A1ctica-01) y dale por nombre `ExclusionMutuaAtomica`. Renombra la clase principal y ponle ese mis-
mo nombre.

Elimina el método estático `sumaN ()`) y modiñca el método `run()` por algo mucho más simple:

```
	public void run() {
		
		for (int i = 1; i <= NUM_VECES; ++i)
			_suma += NUMERO_SUMADO;

	} // run
```

Observa que la operación de suma puede ocasionar condiciones de carrera, porque no es atómica. En primer lugar es necesario leer de memoria el valor del atributo _suma, luego realizar la operación y finalmente llevar el resultado de nuevo a memoria.

Ejecuta la aplicación en un solo procesador (taskset o start / affinity). ¿Funciona bien?