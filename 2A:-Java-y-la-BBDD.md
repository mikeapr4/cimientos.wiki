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

# DAO

En realidad la Controller comunica con la Service, pero justamente en ese caso, la Service hace poco y nada, entonces saltamos a la DAO directamente.

```java
    public Animal getAnimal(int idAnimal) throws SQLException {
        Connection con = JDBCConnection.connectToDatabase();
        Statement st = con.createStatement();
        ResultSet rs = st.executeQuery("select * from animales where id = " + idAnimal);

        Animal animal = null;
        if (rs.next()) {
            String nombreAnimal = rs.getString(2);
            System.out.println("NOMBRE DEL ANIMAL " + nombreAnimal);
            TipoAnimal tipo = TipoAnimal.valueOf(rs.getString(6));
            if (tipo == TipoAnimal.GATO) {
                animal = new Gato(nombreAnimal);
            } else if (tipo == TipoAnimal.PERRO) {
                animal = new Perro(nombreAnimal);
            } else {
                animal = new Gallo(nombreAnimal);
            }
            int cantidadPatas = rs.getInt(3);
            while (animal.getCantidadPatas() > cantidadPatas) {
                animal.perderPata();
            }
        }
        JDBCConnection.closeConnectionToDatabase(con);
        return animal;
    }
```

Los pasos y flujos son más o menos lo siguiente:

* conectar a la BBDD
* mandar petición SQL para animal con `id` igual al ingresado
* si hay resultado
    * sacar cada columna de la fila devuelta
    * crear un objeto en base del tipo de animal
    * asegurar que tiene las patas que le corresponde
* si no hay resultado
    * no hay nada, el objeto animal será nulo
* cerrar la BBDD

# BBDD

Miramos la BBDD y vimos las tablas y contenido. Se usa la aplicación Workbench y mandamos varios peticiones:

* `select * from animales`
* `select * from animales where id = 4`

Observamos que hay una tabla para animales y una para sus dueños, `personas`. Usamos la aplicación de Guardería para comparar la filas de la BBDD con lo que aparece en la aplicación. La fila 4 tiene:

    id      nombre     cant_patas   tiene_plumas    persona_id    tipo_animal
    4       Trinidad   4            0               2             GATO

Trinidad tiene dueño! Pero lo que aparece en la página es:

    Trinidad dice Miau.

Como si no tuviera. Al mirar el código de DAO, nos dimos cuenta que no hace nada con `persona_id`, pero en Workbench si pedimos esa fila (`select * from personas where id = 2`) nos la devuelve, un tipo llamado *Marcelo*.

# Ejercicio #1

Decidimos agregar la funcionalidad de reconocer el dueño de la mascota. Como la clase `Animal` ya puede tener un dueño y la clase `Gato` va a emitir sonido con información del dueño si está configurado, la única clase que había que cambiar era la DAO.

Una vez tengamos la fila del animal, tendríamos que usar el `persona_id` para buscar la fila correspondiente del dueño. La lógica sería:

* conectar a la BBDD
* mandar petición SQL para animal con `id` igual al ingresado
* si hay resultado
    * sacar cada columna de la fila devuelta
    * crear un objeto en base del tipo de animal
    * asegurar que tiene las patas que le corresponde
    * mandar petición SQL para la persona con `id` igual al `persona_id`
    * si hay resultado
         * sacar la columna del nombre
         * crear objeto `User`
         * asignar el dueño del animal (ese objeto)
* si no hay resultado
    * no hay nada, el objeto animal será nulo
* cerrar la BBDD

Terminamos agregando:

            int idPersona = rs.getInt(5);
            ResultSet rs2 = st.executeQuery("select * from personas where id = " + idPersona);

            if (rs2.next()) {
                String duenioNombre = rs2.getString(2);
                User duenio = new User();
                duenio.setName(duenioNombre);
                animal.setDuenio(duenio);
            }

# Ejercicio #2

No lo hicimos durante la charla, pero hablamos de como sería la lógica si queremos agregar la funcionalidad de insertar el dueño cuando insertamos la mascota (porque ahora no lo hace).

Al imaginar que tenemos una mascota (`luna`) y un dueño (`alvaro`), pensamos en los pasos (en peticiones SQL):

* `select id from persona where nombre = 'alvaro'`
* `insert into persona (nombre) value ('alvaro')`
* `insert into animal (nombre, persona_id) values ('luna', 8)`

Primero hay que averiguar si existe la persona (puede tener varias mascotas), si no existe insertamos la fila. En ambos casos, agregar el `id` de la fila como `persona_id` dentro de la fila de animal.