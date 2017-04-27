Arrancamos con el proyecto existente mirando la relación entre HTML y Javascript. Lo bueno de trabajar en HTML y Javascript es que es muy fácil de verificar en el navegador, y lo importante mientras estamos escribiendo código es poder probarlo y verificar que funciona.

Acá les muestro una herramienta muy útil para trabajar en HTML y Javascript aún sin editor, un editor online:

https://jsfiddle.net/3b4z8ovx/

Además van a ver que este enlace dirige al editor con el código de los siguente ficheros ya cargados:

* `Animales.html`
* `Animales.js`
* `Animales.css`

Cada panel dice que tipo de código accepta y en el caso de HTML, solo hay que poner el contenido que se encuentra bajo `<body>` en el fichero original. Si traducen la página en el navigador, tené en cuenta "Tenedor" quiere decir "Bifurcáse", que es una manera de copiar el código estás viendo y modificarlo. Esta herrimienta es genial para compartir código rápido, aúnque es sólo para HTML/CSS/Javascript.

Pueden ver el resultado en el último panel, pero hay que saber que el **XHR** (XmlHttpRequest) no va a funcionar, porque el servidor no tiene el código Java para recibirlo.

## Investigar Peticiones XHR?

En Chrome se puede abrir el panel de herramientas del desarrollador, `Ctrl+Mayúscula+I` lo abre. En la pestaña de "Network" hay una lista de las peticiones, incluyendo las XHR (ojo, que hay un filtro para ver solo XHR en el panel).

![Devtools](https://i.stack.imgur.com/W6dk6.png)

# HTML

Cada elemento que se ve en la página normalmente tiene una *etiqueta* correspondente en el código, como los siguientes:

* `<input>`
* `<label>`
* `<select>`

El orden del código también en general refleja el orden de los elementos de la página.

HTML comunica con Javascript a traves de eventos, eventos de cuando un usuario hace algo. Posibles acciones:

* hace clic un botón
* cambia un select (campo con lista de opciones)

Hace muchas más, pero esos son los que vimos. Una vez occure un evento, el HTML executa una función de Javascript, por ejemplo:

    <select onchange="opcionElegido()">

Debe haber una función en el Javascript que se llama `opcionElegido`.

# Javascript

Cuando código Javascript habla con HTML, es para leer algo que está dentro del `document`, un objeto en Javascript que representa el HTML, y así podemos sacar valores de los campos y tambien agregar más contenido (como un mensaje) a la página.

Acá les paso un enlace de referencia para la función `getElementById`:
https://developer.mozilla.org/es/docs/Web/API/Document/getElementById

Esa referencia tiene mucho contenido, pero por ahora es importante revisitar lo que han aprendido, una vez está muy claro, hay tiempo para investigar más posibilidades.

# XmlHttpRequest (XHR)

Este objeto permite mandar una petición al servidor, miramos el código y los puntos importantes que vimos fueron:

* Hay que escribir el código que gestiona la respuesta, y es antes de mandar la petición.
* Cuando mandamos la petición mandamos lo siguiente:
    * GET o POST (hay más metódos como DELETE, pero por ahora enfocamos en esos dos)
    * URL para definir el destino de la petición
    * parámetros con datos importantes para la petición, muchas veces contenido del usuario.