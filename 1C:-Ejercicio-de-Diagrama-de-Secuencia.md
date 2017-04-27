Al final del primer encuentro, hablamos sobre el beneficio que diagramas nos ofrece. Cuando tenemos muchos ficheros en la aplicación y tienen mucho contacto entre ellos, es muy fácil al mirar el código de perderse.

Sin entrar en detalle sobre las normas de una diagrama de secuencia, les doy un ejemplo simple:

![wsdCliente](https://github.com/mikeapr4/cimientos/raw/master/diagramas/wsd-cliente.png)

Se lea de arriba abajo, ya que representa los paso en orden cronológico. Cada columna representa una clase o fichero (o Navegador que represente el Usuario), y cada flecha una acción/comunicación entre ellos. Si dos programadores hacen una diagrama del mismo flujo, es poco probable que terminan igual, ya que es normal que cada uno elige lo que es importante mostrar o no.

*En general no se muestra clases exteriores como columnas, queremos visualizar clases nuestras*. Dicho eso, la siguiente diagrama incluye `Statement` que no es clase nuestra, pero dentro de la diagrama representa comunicación con la BBDD, y es útil mostrarlo.

![wsdServidor](https://github.com/mikeapr4/cimientos/raw/master/diagramas/wsd-servidor.png)

# Ejercicio

Espero que leyendo las diagramas arriba, se dan cuenta que son las dos del mismo flujo de la aplicación Guardería Animales (dividido entre cliente y servidor). El flujo de agregar un gato con dueño. Si no lo ven claro, mirá el código y buscá las lineas mencionadas.

Se animan a dibujar (aunque sea solo sobre papel) su versión para el flujo de agregar un perro sin dueño? Después sacá una foto (sin movida) y pasámelo.

# Comparación de Diagramas

Ya hemos visto:

* una diagrama de capas, no muestra la razón del aplicación solo su arquitectura.
* una diagrama de flujo, muestra las decisiones y flujos que el usuario toma durante su uso de la aplicación, pero no muestra nada a nivel componente técnico.
* una diagrama de secuencia, como una "feta" de la aplicación, elegimos un flujo en particular y seguimos los pasos en orden cronológico entre todos los componentes.

Hacer esas diagramas te ayuda mucho entender una aplicación nueva que encuentras. **Se podría crear todas esas diagramas sin haber escrito una linea de código?** Claro que sí! En muchos casos, se hace antes y después se escribe cada parte mientras leyendo la diagrama.