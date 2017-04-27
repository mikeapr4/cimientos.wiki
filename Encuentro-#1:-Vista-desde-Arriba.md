# Entender las Capas de la Aplicación

La aplicación tiene capas, cada una recibe peticiones de la capa arriba y manda peticiones a la capa abajo. De la misma manera, espera respuestas de la capa abajo y responde a la capa arriba. Tiene sentido entender que cada capa tiene ingreso y salida de acciones y/o datos.

![Capas](https://github.com/mikeapr4/cimientos/raw/master/diagramas/capas.png)

A veces queremos mirar el código enlazada con una cierta funcionalidad, por ejemplo el "login". Así puede ser que tenemos los siguientes (ficticios) ficheros abiertos en el editor:

* `Login.html`
* `Login.js`
* `LoginController.java`
* `LoginService.java`
* `LoginDAO.java`
* `Login.java` (Entities)

Así estamos mirando todo una **vertical**. Las razones por tener varias capas y los limites de responsibilidad de cada una es algo que vamos a visitar en más profundidad más adelante. Lo importante ahora es poder visualizar el proyecto en capas, saber su orden y como interactuan.

# Análisis de Requerimientos

Cada estudiante tiene un proyecto para implementar, de lo hablado o las ideas que uno tiene, hay que diseñar los flujos de la aplicación. Hay muchas maneras de ilustrar esos flujos, pero por ahora vamos a usar diagramas de flujo (flow chart) donde un diamante represente una decisión. Importante notar en ese momento no estamos pensando en código ni en los componentes de la aplicación.

![FlujoLogin](https://github.com/mikeapr4/cimientos/raw/master/diagramas/flujoLogin.png)

## Porque es importante diseñar así?

Un buen programador tiene que escribir una aplicación que gestiona todos los posibles escenarios que puede occurir durante el uso del mismo. La pregunta principal que uno debería preguntarse para imaginar el flujo, es *que puede ir mal en esa momento?* El usuario siempre puede equivocarse, o el BBDD puede faltar la fila buscada.

# HTML y Javascript