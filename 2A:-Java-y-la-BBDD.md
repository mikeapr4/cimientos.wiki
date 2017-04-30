Con la aplicación de Guardería funcionando, miramos en detalle, el flujo de "get mascota por id".

![UI](https://github.com/mikeapr4/cimientos/raw/master/diagramas/getAnimal.png)

Cuando miramos, en el navegador, los peticiones XHR, se ve una petición de:

`GET http://localhost:8080/comITProyecto/ws/guarderia/animal/1`

La respuesta a cual, contiene el texto que vimos mostrando en la página después.

# Controller

La clase Controller de Guardería tiene muchos métodos, para saber cual recibe esa petición, hay que buscar dos cosas:

```java
    @GET   // operación
    @Path("/animal/1")  // URL
```

Pero en realidad el número puede variar (es decir es un variable), el mismo método debería funcionar para `/animal/2` o 3. Entonces buscamos eso:

```java
    @Path("/animal/{id}")
```

Así se sabe que la última parte del URL puede variar y lo que tiene lo vamos a nombre `id`. El método en si es esa:

```java
	public String getAnimal(@PathParam("id") String idAnimal) {
		try {
			Animal animal = service.getAnimal(Integer.valueOf(idAnimal));
			if(animal != null) {
				return animal.emitirSonido();
				
			} else {
				return "no se encontro al animal solicitado";
			}
		} catch (NumberFormatException | SQLException e) {
			e.printStackTrace();
			return "hubo un inconveniente recuperando al animal";
		}
		
	}
```

Al leer el código se ve que utiliza `service.getAnimal()`, pero hay más lógica y varios flujos. El `try/catch` es donde se intenta ejecutar código que puede tener errores (generalmente nombrado una `Exception`).

En el campo donde el usuario pone el "id" de la mascota que quiere buscar, se puede poner cualquier cosa, incluyendo una letra no más. Lo probamos en la aplicación y vimos que devolvió:

`hubo un inconveniente recuperando al animal`

Esa parte corresponde al `catch` del código, porque hay una operación en el `try` que puede saltar con error si el `id` no es un número.

Después de recibir el `Animal`, hay otro `if/else` que revisa si es nulo. Porque podría ser nulo?...

Si ponemos `4567` en el campo, sería un número valido, pero seguro que *no* existe una mascota con ese `id`. Después de probarlo, observamos lo siguiente:

`no se encontro al animal solicitado`

Entonces, ese posible flujo está considerado en el código del Controller.