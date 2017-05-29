### BBDD

1. Todas la tablas de la BBDD en la aplicación están identificados?
2. Las relaciones entre ellos definidos? (1-a-varias, varias-a-varias, varias-a-1)
3. Tienen todas las columnas que necesitan?

### Diseño/Flujo de la aplicación

4. Todas las páginas de la aplicación están identificados?
5. El contenido de cada página está definido? Es decir los datos mostrados.
6. Las acciones de cada página están definidos? Pensando en las objetos y las acciones más comunes para un objeto:
    * mostrar lista de ellos
    * mostrar uno solo (en detalle)
    * agregar uno
    * modificar uno
    * borrar uno

### HTML/CSS

7. El HTML de cada página está escrito?
8. El CSS de cada página está escrito?
9. El contenido de HTML que aparece durante ejecución está definido? _aunque JS va a agregarlo dinamicamente, lo podés probar manualmente en el cuerpo del fichero HTML, no?_

### Javascript

10. Tenés definido una manera de provocar cada acción? Sea un botón, un enlace, o otra acción del usuario?
11. Tenés la lista de peticiones XHR que la aplicación va a necesitar?
12. Con cada petición, sabés el método (GET/POST), el URL (e.g. /animal), los datos del petición (un id, o un nombre, o un objeto entero con varios campos) y finalmente lo que la petición devuelve?

### Controller

13. Con la lista de peticiones, hiciste una clase Controller que por lo menos tiene una declaración de método para cada petición, aunque el método este vacío?
14. Tenés la lista de validación de valores ingresados que va a hacer (e.g. asegurar un número es realmente un número)?

### DAO/SQL

15. Tienen comandos SQL escritos (y probados directamente contra la BBDD) para las acciones para cada tabla?