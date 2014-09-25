# Bienvenido a **PillarsJS**, un framework de desarrollo web modular y escalable en NodeJS.

Pillars se encarga de gestionar la capa de **negociación HTTP** y te ofrece un entorno de **enrutado organizado** junto con una completa **preparación de las solicitudes**.

El módulo *Textualization (t12n)* te permitirá trabajar con múltiples idiomas desde el minuto cero y con *Modelator* podrás crear esquemas de datos capaces de generar sus propias APIs y Backends administrativos con Angular.

## Preparando el entorno

Para empezar a utilizar Pillars necesitas tener instalado **NodeJS**, **NPM** y **MongoDB**, en los siguientes enlaces puedes encontrar como instalar tanto [NodeJS como NPM](http://nodejs.org/) y [MongoDB](https://www.mongodb.org/downloads).

En el directorio de trabajo elegido crearemos un nuevo directorio para nuestro primer proyecto Pillars y añadiremos los dos archivos básicos para comenzar a trabajar *package.json* (un descriptor de nuestra aplicación) y *app.js* (el archivo principal de nuestro proyecto).

Nuestro *package.json* puede funcionar con una información mínima para empezar, es suficiente con indicar que utilizaremos Pillars en la lista de dependencias y listo.

```JSON
{
  "dependencies": {
    "pillars": "*"
  }
}
```

> Puedes encontrar más información sobre cómo funciona este archivo en
> el sitio web de
> [npmjs](https://www.npmjs.org/doc/files/package.json.html).

Ahora utilizaremos *npm* para cargar nuestras dependencias utilizando el comando `npm install` en el directorio del proyecto. Esto creará un directorio */node_modules* en el que se colocaran las dependencias descritas en nuestro archivo package.json.

Ya podemos empezar a utilizar Pillars, en nuestro archivo app.js comenzaremos por cargar el módulo de Pillars y configurarlo mínimamente:

```javascript
var pillars = require('pillars').global().configure({
  htmlErrors : true
});
```

> Podemos arrancar nuestra aplicación ejecutando el comando `node app.js` en el directorio de nuestro proyecto.
> Para detener la aplicación utilizaremos la combinación de teclas `ctrl+c`.

Con `.global()` hacemos que pillars declare como globales las clases y librerías más importantes del framework y mediante `.configure()` podemos configurar las siguientes variables de entorno:

 - **uploadsDirectory**, directorio para los archivos subidos.
 - **tempDirectory**, directorio temporal para la subida de archivos.
 - **maxUploadSize**, tamaño máximo para la subida de archivos, por defecto 10Mb.
 - **maxGzipSize**, tamaño máximo para la compresión de archivos, por defecto 5Mb.
 - **htmlErrors**, valor booleano para indicar si se muestran errores detallados al usuario. por defecto false.

## Creando una App

A continuación crearemos nuestra primera aplicación Pillars, una aplicación consiste en un servicio HTTP en un puerto y host específicos a la que podremos asociar una base de datos MongoDB principal y añadir las rutas que sean necesarias, también podremos definir los idiomas con los que trabajaremos.

```javascript
var app = new App();
app.languages = ['es','en'];
app.database ='pillarsExampleDb';
app.start();
```

Mediante la propiedad `.languages` podremos definir un array de lenguajes, el primero de la lista será el idioma por defecto, es posible definir o modificar este valor en cualquier momento declarando un nuevo array incluso con la aplicación ya arrancada, por defecto los lenguajes están configurados con el valor *['en']*.
Utilizando la propiedad `.database` podemos definir la conexión a la base de datos MongoDB de nuestra aplicación, existiendo un método abreviado y otro completo, de forma abreviada podemos indicar solo el nombre de la base de datos y el sistema asumirá que el puerto y host son *localhost:27017*, que es el caso más común en entornos locales, mediante el método completo podremos especificar todos los parametros de conexión mediante un objeto con las propiedades:

```javascript
{
  name: Nombre de la base de datos,
  host: Nombre del host,
  port: Puerto de conexión,
  user: Usuario,
  pass: Clave
}
```

Finalmente con el método `.start()` pondremos en funcionamiento nuestra nueva aplicación que por defecto servirá en el puerto *3000* bajo cualquier nombre de host. Podremos especificar estos valores al utilizar `.start()` de la siguiente forma:

```javascript
app.start(8080); // solo indicando el puerto.
app.start(8080,'www.example.com'); // o ambos valores.
```

La clase App tiene tambien un metodo `.stop(callback?)` que nos permitirá detener el servicio y opcionalmente realizar cualquier acción una vez detenido. Llamar a `.start()` en una aplicación ya arrancada equivale a realizar un `.stop()` y volver a iniciar el servicio con los nuevos valores indicados en el comando.

Las propiedades `.languages` y `.database` son propiedades dinámicas que disparan acciones al ser asignadas o leídas, de esta forma al tomar el valor de `.database` obtendremos la conexión ya establecida a la base de datos o *false* si aún no se ha realizado dicha conexión. De la misma forma si tomamos el valor `.languages` de App solo obtendremos una copia del original, modificar la lista de lenguajes solo es posible mediante la asignación de un nuevo array en la propiedad `.languages`.

> En Pillars encontras en ocasiones propiedades de este tipo, que al ser
> leídas devuelven un valor distinto del que fue seteado, pero lejos de
> ser confuso es una técnica que nos ahorra multitud de métodos con
> nombres confusos y muy parecidos para tareas que giran en torno a una
> sola propiedad.

## Rutas y controladores

Una vez configurado nuestro entorno Pillars y creada una primera App donde trabajar podemos comenzar a añadir rutas y controladores.

```javascript
var firstPillar = new Pillar();
var firstBeam = newBeam(function(gw){gw.send('hello world!');});
firstPillar.add(firstBeam);
app.add(firstPillar);
```

O lo que es lo mismo, de forma encadenada:

```javascript
app
  .add(new Pillar()
    .add(new Beam(function(gw){
      gw.send('hello world!');
    }))
  )
```

Aquí podemos ver todos los elementos que forman Pillars en funcionamiento. Paso a paso:

 - **Pillar**: Un pilar es un **grupo de controladores** (*Beams*, que veremos más
   adelante), que actúan bajo una misma ruta base, esto nos sirve para
   organizar nuestra aplicación y poder detener funcionalidades
   concretas, ampliarlas o moverlas de ruta de forma sencilla. Los
   pilares se añaden a nuestra aplicación por medio del método `.add()` de
   la clase App. Los pilares pueden configurarse como veremos en
   ejemplos más avanzados pero por ahora solo debemos saber que por
   defecto actúan en el path *'/'* de nuestro dominio por defecto.
 - **Beam**: Un beam consiste en una función **manejador** donde podremos
   programar la lógica para responder al cliente, la función recibe como
   primer parámetro un objeto *Gangway*. Los beams atienden por defecto
   las peticiones *GET* en la ruta *'/'* de su pilar, en nuestro ejemplo
   veríamos un *'hola mundo!'* al teclear *'localhost:3000/'*. Más adelante,
   en un ejemplo algo más avanzado, veremos como configurar nuestros
   beams.
 - **Gangway(*gw*)**: Gangway es la solicitud de cada usuario ya preparada y
   lista para trabajar con ella, nos llega como primer parámetro al
   manejador de nuestro beam y, entre otras posibilidades, nos permite
   enviar una respuesta al cliente mediante el método `.send()`. Gangway
   tiene multitud de métodos y propiedades esenciales para el desarrollo
   web, es una abstracción que une los objetos **req**+**res** propios de NodeJS
   en un solo concepto de **solicitud**.

> Las aplicaciones Pillars tienen un **router dinámico**, esto nos
> permite modificar cualquier valor de configuración de un pillar o beam
> mientras la aplicación esta funcionado, también podremos añadir o
> retirar pilares y beams en tiempo de ejecución.

## Configurando las rutas

Vamos a crear una app algo más compleja configurando nuestro Pillar y Beam de forma más detallada:

```javascript
app
  .add(new Pillar({path: '/example'})
    .add(new Beam({path: '/',method: '(get | post)'session: true},function(gw){
      if(gw.params.reset){gw.session.counter=0;}
      gw.session.counter = gw.session.counter || 0;
      gw.session.counter++;
      gw.send('hello world... '+gw.session.counter+' times!');
    }))
  )
```

Ahora hemos pasado parámetros de configuración, por ejemplo hemos utilizado la propiedad `path` del pilar para que responda a las rutas bajo *'...dom.com/example',* esto provocará que nuestro enrutador no pruebe ninguno de los beams que están situados en este pilar cuando el comienzo de la ruta no coincida con la que hemos especificado, permitiendo que las rutas se resuelvan mucho más rápido y de manera organizada, esto lo llamamos **router en dos pasos**.

En el beam hemos especificado el `path` *'/'* y los métodos *GET* o *POST* indistintamente, también hemos añadido la propiedad `session` como *true* que nos activará el acceso a sesiones en este controlador. Al indicar la ruta *'/'* estamos configurando este beam para que responda cuando la ruta coincida con *...dom.com/example/*, es decir, responde al path base de su pilar.
Debemos pensar en los pilares como conjuntos de subrutas que dan respuesta a una misma funcionalidad o área concreta de nuestro desarrollo, diferentes pilares o beams pueden coincidir en las rutas, por ejemplo si tenemos dos grupos funcionales que responden en el directorio principal.

Llegamos al manejador de nuestro beam, esta vez utilizamos algunas instrucciones más, en el ejemplo mostramos un saludo con un contador que nos muestra el número de veces que hemos cargado la pagina gracias a la sesion, en la primera línea comprobamos si nos llega el parámetro *reset* para poner el contador a *0* mediante */example/?reset=1*. `gw.params` nos permite acceder a los parámetros que nos han llegado tanto por *GET* como por *POST*. Si queremos acceder sólo a los parámetros *GET* podemos utilizar `gw.query`. Por otro lado `gw.session` nos da acceso a la sesión de usuario, consiste en un objeto donde podremos guardar cualquier valor como propiedad y lo mantendremos entre diferentes peticiones del mismo cliente. La sesiones se gestionan gracias a la conexión a MongoDB de App en la que se creara la tabla *sessions* de forma automática.

> Tanto Pillar como Beam tienen propiedades adicionales que nos permiten configurarlos, Pillar tiene la propiedad `.host`que nos permite determinar el nombre de uno o varios host que atendera dicho Pillar, podremos tambien configurar su prioridad con `.priority`, modificar su `.id`y `.path`en cualquier momento y añadir/eliminar/localizar Beams mediante `.add()`,`.remove()`,`.get()`.
> Por su parte Beam tambien permite configurar la prioridad mediante `.priority`, seleccionar uno o varios metodos usando `.method` y podremos configurar ciertos requisitos como habilitar sesiones mediante `.session`, permitir la subida de archivos mediante `.upload`, limitar el tamaño de los archivos subidos mediante `.maxLength` y requerir que el cliente sea un usuario logeado mediante `.account`.
> Un Beam puede tener uno o más manejadores, en este caso los manejadores funcionarian como *middleware* en el orden que han sido declarados al crear el Beam, pueden ser modificados mediante las propiedades `.middleware` y `.handler`.

## Organizando nuestro proyecto

Ahora vamos a comprobar en que consiste que las aplicaciones pillars tengan un router dinámico. Para empezar necesitamos nombrar nuestros pilares y beams para poder localizarlos, es algo que deberíamos hacer de forma predeterminada para organizar nuestro código y que nos permitirá visualizar nuestro entorno de una forma más clara, gracias a nombrar la estructura de nuestra aplicación podremos controlar cada uno de sus puntos en tiempo de ejecución.

Usando el ejemplo anterior utilizaremos los siguientes nombres, por ejemplo:

```javascript
app
  .add(new Pillar({id: 'example'path: '/example'})
    .add(new Beam({id: 'main'path: '/',method: '(get | post)'session: true},function(gw){
      if(gw.params.reset){gw.session.counter=0;}
      gw.session.counter = gw.session.counter || 0;
      gw.session.counter++;
      gw.send('hello world... '+gw.session.counter+' times!');
    }))
  );
```

La propiedad `.id` nos permite identificar/nombrar los componentes de nuestra estructura. Conocemos el método `.add(Pillar)` de la clase App que nos sirve para añadir pilares pero también tenemos disponible el método `.remove(id)` para eliminar pilares, `.get(id)` para acceder a un pilar y la propiedad `.pillars` que nos devuelve un array ordenado con los pilares añadidos a la aplicación. Igualmente la clase Pillar tiene, aparte del método `.add(Beam)`, los métodos `.remove(id)`, `.get(id)` y la propiedad `.beams` que nos devuelve un array ordenado con los beams que contiene el pilar.

Junto con estos métodos también debemos saber que podemos organizar nuestros pilares y beams sin que tenga implicación el orden en el que los añadimos sobre como el router trabaja sobre ellos, esto es posible gracias a la propiedad `.priority` que tienen tanto los pilares como los beams, por defecto `.priority` es *1000*. Cualquier cambio en la organización de nuestra aplicación ya sea la propiedad `.priority`, añadir o eliminar algún beam/pilar o modificar sus propiedades, será reflejado inmediatamente en el funcionamiento del router.

Por último, podemos conocer el estado actual organizativo de nuestra aplicación gracias a la propiedad `.routes` de la clase App, esta nos devolverá un objeto con los pilares activos, sus beams y el estado de sus propiedades, todo esto organizado por prioridad. Gracias a esta propiedad podemos tener panorámicas de nuestra estructura.

> En la referencia de Pillars puedes encontrar todos las propiedades y
> métodos de App, Pillar, Beam y Gangway de forma más detallada.

## Gangway, trabajando con la petición

Mientras que App, Pillar y Beam están destinados a la organización de la aplicación y el control de router, Gangway nos aporta todo lo necesario para trabajar con cada petición. Estas son las propiedades del objeto gangway *(abreviado normalmente a gw)* que recibimos en los manejadores de cada beam:

### Algunas de las propiedades de Gangway:

 - **`.app`**: Nos devuelve la App que ha atendido esta petición HTTP. Muy útil si un beam esta siendo usado indistintamente por dos Apps.
 - **`.cookie`**: Devuelve un objeto con el contenido de la *cookie*, si existiese.
 - **`.ua`**: Un objeto con información sobre el agente de usuario, `.mobile` nos indica (*booleano*) si el cliente es un dispositivo móvil y
   el resto de propiedades nos aporta información sobre el sistema
   operativo y el navegador (os,engine,browser).
 - **`.ip`**: La dirección IP del cliente.
 - **`.host`**: El nombre de host o dirección IP que se ha utilizado al realizar la petición.
 - **`.method`**: El método utilizado por la petición (*GET,POST,PUT,DELETE,HEAD*).
 - **`.path`**: Ruta que se ha solicitado, exclusivamente el valor de la ruta sin la parte *host* ni *query*, este valor puede verse modificado
   internamente si por alguna razón una ruta es redirigida a otro punto
   del entorno, para conocer el *path* original tenemos la propiedad
   **`.originalPath`**.
 - **`.query`**: Un objeto con el contenido del *query* de la petición.
 - **`.params`**: Un objeto con todos los parámetros recibidos en la petición, ya sea por *GET* o *POST*. Los valores *POST* prevalecerán sobre
   los de *GET* en caso de ser idénticos.
 - **`.files`**: Un objeto que contiene únicamente los archivos, si existiesen, que han sido enviados en la petición. En `.params` también
   podremos encontrar dichos archivos junto con el resto de parámetros
   que fueron enviados.
 - **`.session`**: Un objeto que mantendrá sus propiedades entre distintas peticiones del mismo cliente.
 - **`.referer`**: Si la solicitud se ha realizado por medio de un *link*, este valor nos indica la dirección que nos ha referenciado.

> Puedes encontrar una descripción más amplia y el resto de propiedades
> en la referencia.

### Algunos de los métodos de Gangway:

 - **`.setHeader(name,value)`**: Nos permite añadir un encabezado a la respuesta. `getHeader(name)` y `removeHeader(name)`, nos permite leer un
   valor de encabezado ya existente o eliminarlo.
 - **`.send(data)`**: Nos permite enviar el contenido especificado al cliente y terminar la petición, si *data* es un *objeto* se convertirá en
   *JSON* y la respuesta se enviará como *'aplication/json',* si data es un
   *string* será enviado como *'text/html'*.
 - **`.file(path,clientname,download)`**: Nos permite enviar un archivo al cliente, podremos especificar un nombre que será utilizado en el
   diálogo de guardado y podremos forzar la descarga del mismo mediante
   el tercer parámetro a *true*. Por defecto el nombre es el que corresponda
   en la ruta y forzar descarga es *false*. Adicionalmente, el archivo
   sera **comprimido** antes de su envío y quedará guardada su versión
   comprimida para sucesivas peticiones, este método es compatible con
   el protocolo de **partes HTTP** por lo que si la descarga es interrumpida
   podrá continuar en una siguiente solicitud desde el último byte
   recibido. Este método también tiene *gestión de caché automática*, por
   lo que si el cliente ya tiene el archivo no volverá a ser enviado y
   se responderá con un código *304*.
 - **`.cacheck(lastmod)`**: Nos permite gestionar la caché del cliente de forma sencilla, debemos pasar un objeto *Date* indicando la última
   fecha de modificación del contenido que será enviado, este método
   responderá con *false* si el cliente no tiene cacheado el contenido y
   *true* junto con un *304* automáticamente si el cliente ya dispone del
   contenido. La forma ideal de utilizar este método es como condición
   en una sentencia *if*, de la forma `if(!cacheck(new Date())){}`.
 - **`.authenticate(msg)`**: Nos permite enviar un mensaje de *autenticación HTTP básica* con el código *401*. Podremos comprobar las
   credenciales del usuario en la propiedad `.auth` de Gangway, este
   objeto contendrá el nombre de usuario y contraseña indicados por el
   cliente en las propiedades `.user` y `.pass`.
 - **`.redirect(location)`**: Nos permite redirigir la solicitud a otra dirección mediante un código *301*.
 - **`.render(template,locals)`**: Definiendo la ruta a un template y la variables de entorno con las que debe trabajar enviaremos al cliente
   el resultado como HTML, por defecto el motor de plantillas es *JADE* y la gestión de caché de las plantillas es automática.
 - **`.error(code,data)`**: Mediante este método podemos mostrar mensajes de *error* manualmente, nos permite especificar un *status-code*
   *(404,500...)* y un objeto *Error* si fuese necesario, el objeto *Error* no
   se mostrará al cliente si la variable de entorno `htmlErrors` es *false*.

> Debemos tener en cuenta que todos estos métodos tienen su propia
> gestión de errores, no debemos comprobar, por ejemplo, si un archivo
> existe antes de utilizar `.file()`, tampoco en caso de que no exista
> el template en `.render()` y, de forma general, cualquier error no
> manejado dentro de un Beam sera automaticamente gestionado para
> mostrar una pagina de `error 500` y los detalles del *Error*
> correspondiente.

Puedes encontrar el resto de métodos y descripciones más detalladas en la referencia.

Veamos un ejemplo en el que repasamos todo lo visto hasta este punto en una sola aplicación, puedes encontrar el código del template que usamos al final del ejemplo:

***
app.js
```javascript
var util = require('util'); // Incluimos la libreria 'util' de NodeJS.
var pillars = require('pillars').global().configure({
  uploadsDirectory : './uploads',
  tempDirectory : './temp'
});

var app = new App();
app.languages = ['es','en'];
app.database = 'primera';
app.start();
app
  .add(new Pillar({id: 'examples',path: '/'})
    .add(new Beam({id: 'file',path: '/source'},function(gw){
      // Envimaos el archivo app.js de la aplicación al cliente.
      gw.file('./app.js','Mi primera aplicación Pillars.js');
    }))
    .add(new Beam({id: 'redirection',path: '/redirect'},function(gw){
      gw.redirect('http://www.google.es');
    }))
    .add(new Beam({id: 'json-content',path: '/json'},function(gw){
      // Enviamos una respuesta aplication/json, para verla correctamente comprueba que tu navegador es capaz de interpretar este tipo de contenido.
      gw.send({a:'A',b:'B',c:'C'});
    }))
    .add(new Beam({id: 'cache-control',path: '/cache'},function(gw){
      // Comprobamos el funcionamiento de cacheck, creamos una fecha antigua:
      var lastmod = new Date(0);
      if(!gw.cacheck(lastmod)){
        gw.send('Este contenido no ha sido modificado desde '+lastmod.toUTCString());
      }
      // No es necesario contemplar el 'else' ya que cacheck emitira un '304' automaticamente si es necesario.
      // Puedes comprobar en la consola la respuesta '304' y probar sucesivamente escribiendo cualquier parametro query.
    }))
    .add(new Beam({id: 'template',path: '/mypage'},function(gw){
      // Comprobamos el funcionamiento de render con el template de ejemplo.
      // El template espera las variables {title,h1 y contents}
      gw.render('./example.jade',{
        title: 'Mi primer template en Pillars',
        h1: 'Ejemplo de template básico',
        contents: '<strong>Hola mundo!</strong>'
      })
    }))
    .add(new Beam({id: 'custom-error',path: '/error/:error'},function(gw){
      // Utilizaremos los parametros en la ruta para probar cualquier codigo de error, los más comunes tienen una traducción predeterminada.
      if(['400','403','404','406','408','413','500'].indexOf(gw.params.error)>=0){
        gw.error(parseInt(gw.params.error),new Error('Probando página de error de forma manual.'));
      } else {
        gw.error(404,new Error('El codigo de error no está en la lista.'));
      }
    }))
    .add(new Beam({id: 'timeout',path: '/wait'},function(gw){
      // Si no respondemos a la solicitud se devolvera un '408', tiempo de la solicitud agotado.
      // El tiempo de espera puede configurarse mediante pillars.configure({timeout:milisegundos});
    }))
    .add(new Beam({id: 'auto-handled-erros',path: '/hups'},function(gw){
      // Si se genera algun error no manejado en el código de nuestro Beam se emitira un Error500 con el trazado del error y se cerrara la conexión.
      var c = a + b; // Cometemos un error intencionado.
      // Los errores 500 son tambien trazados por consola.
    }))
    .add(new Beam({id: 'authenticate',path: '/secret'},function(gw){
      // Este contenido solo sera visible bajo autenticación.
      // comprobamos si exite autenticación y es correcta, en caso contrario utilizamos .authenticate(msg):
      if(gw.auth && gw.auth.user=='admin' && gw.auth.pass=='1234'){
        gw.render('./example.jade',{
          title: 'El sentido de la vida, el universo y todo lo demás',
          h1: 'El sentido de la vida, el universo y todo lo demás',
          contents: '<h2>42</h2><blockquote><p>The Hitchhiker´s Guide to the Galaxy</p></blockquote>'
        })
      } else {
        gw.authenticate('Es necesario usuario y clave para ver este contenido');
      }
    }))
    .add(new Beam({id: 'maintenance',path: '/cerrado'},function(gw){
      // Esto servira de página "En mantenimiento".
      gw.send("closed for maintenance");
    }))
    .add(new Beam({id: 'maintenance-close',path: '/cerrar'},function(gw){
      // Moveremos la pagina de mantenimiento a una proridad mayor y configuraremos su ruta para que capture cualquier ruta posible.
      // Con esto mantendremos el sitio inaccesible.
      var maintenance = app.get('examples').get('maintenance');
      maintenance.path = '/*:path';
      maintenance.priority = 2;
      gw.send("closed!");
      // Mediante este ejemplo podemos comprobar como el router aplica cualquier cambio en las rutas de forma automatica.
      // Tambien comprobamos como modificar nuestro entorno de trabajo en tiempo de ejecución.
    }))
    .add(new Beam({id: 'maintenance-open',path: '/abrir',priority:1},function(gw){
      // Esta ruta prevalecera al 'maintenance', permitiendonos volver a 'abrir' el sitio.
      var maintenance = app.get('examples').get('maintenance');
      maintenance.path = '/cerrado';
      maintenance.priority = 1000;
      gw.send("open!");
    }))
  )
  // Creamos un nuevo Pillar con funciones adicionales, un home con nuestro codigo fuente y una utilidad para trazar variables globales.
  .add(new Pillar({id: 'tools',path: '/',priority:1})
    .add(new Beam({id: 'status',path: '/'},function(gw){
      // Mostramos la información de estado actual de nuestra app.
      gw.send("<pre>"+util.inspect(app.routes,{depth:4})+"</pre>"); // util inspect da formato a un objeto JS para poder mostrarlo como String.
    }))
    .add(new Beam({id: 'gangway',path: '/request'},function(gw){
      // Mostramos algunas de las propiedades de gw vistas anteriormente:
      gw.send("<pre>"+util.inspect({
        cookie:gw.cookie,
        ua:gw.ua,
        ip:gw.ip,
        host:gw.host,
        method:gw.method,
        path:gw.path,
        query:gw.query,
        params:gw.params,
        files:gw.files,
        session:gw.session,
        referer:gw.referer
      },{depth:4})+"</pre>");
    }))
    .add(new Beam({id: 'console.log',path: '/console/log/:varName'},function(gw){
      // Podremos capturar cualquier ruta con el formato "/console/log/xxx" y recibir como parametro 'xxx' utilizando el prefijo ':'.
      // Tambien podemos usar el prefijo '*:' para capturar cualquier sucesión de directorios en vez de uno solo.
      // En este caso permitimos elegir una variable global para mostrar:
      gw.send("<pre>"+util.inspect(global[gw.params.varName],{depth:4})+"</pre>");
    }))
  )
```

***
example.jade
```Jade
doctype html
html(lang=gw.language)
  // Por defecto se añade a locals el objeto 'gw' actual, la libreria 'util' y la función 't12n' con el idioma actual.
  head
    title=title
    meta(charset="utf-8")
    meta(http-equiv='X-UA-Compatible', content='IE=edge')
    meta(name="viewport", content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no")
    link(rel='stylesheet', href='//netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.min.css')

  body
    .container
      header#header
        h1=h1
      #page!=contents
```
