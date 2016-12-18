He agregado la clase SSH que permite realizar conexiones interactivas a través de este protocolo.
No es nada distinto de hacerlo con las libreías ssh2 de php, pero puesto que mi objetivo es escribir en modelo de objetos, y trabajar con operaciones no bloqueantes, es más fácil envolver las funciones en un modelo que además utilice el Worker.

## Lo básico.
Ahora escribiré un programa que se conecte a un servidor específico y me permita interactuar.

Para comenzar incluyo lo necesario: El bootstra.php que contiene el autoloader, y luego las clases que voy a utilizar para no escibir las rutas en el código.
```php
#!/usr/bin/php5.6
<?php 
require_once(dirname(__FILE__).'/bootstrap.php');
use \salodev\SSH;
use \salodev\IO;
use \salodev\Worker;
```

Ahora defino las variables para la conexión. Luego me conecto al servidor al instanciar SSH, y luego me autentico.
```php
$host = '127.0.0.1';
$port = 22;
$username = 'salomon';
$password = 'salomon';
$ssh = new SSH($host, $port);
$ssh->authUserPassword($username, $password);
```
Antes de autenticarme debería verificar la huella del host, a fin de asegurarme estar conectado a un servidor conocido. para ello antes de autenticar debería llamar a `$ssh->checkFingerPrint($fingerprintHash);` que me devolverá `true` o `false` según corresponda.

El paso que sigue es solicitar interacción con el intérprete de comandos.
La llamada al método `interact()` entrega una instancia de `\salodev\SSH\ShellStream`, un flujo que me permite leer y escribir.
```php
$shell = $ssh->interact();
```

Ahora configuro la consola, para que mi programa reciba las pulsaciones del teclado, ya que por defecto recibirá el mensaje luego de presionar `<ENTER>`. Para hacerlo más sencillo ejecuto un comando con `system()` que además apaga el echo del tty:
```php
system("stty -icanon -echo");
```

Luego necesito recibir todas las lecturas del teclado y escribirlas en el flujo obtenido. Para eso utilizo la llamada a `IO::Read()`. Al método le proporciono la función que se ejecuta, y dos parámetros adicionales: número de bytes a capturar por vez, y si el evento es de una vez o no. En este caso necesito que sea persistente.
```php
IO::Read(function($input) use($shell) {
    $shell->write($input);
}, 4, false); // 4 bytes, !$readOneTime
```

Envío la salida del flujo ssh a la salida estándar de mi proceso (a pantalla). Para ello agrego una tarea al worker que lee el flujo y escribe en la salida estándar.
```php
Worker::AddTask(function() use($shell) {
    IO::Write($shell->read());
}, true);
```

Para que todo funcione, arranco el ciclo:
```php
Worker::Start();
```

Luego del start, agrego una línea para habilitar el echo de la consola:

```php
system("tput cnorm");
```

Te invito a probar listar directorios. Presta atencion a esto: lista un directorio y presiona dos veces `<TAB>` y verás cómo obtienes el mismo comportamiento que en una terminal de linux: te mostrará los directorios que están dentro.
Prueba instalar midnight commander:
```bash
sudo apt-get install mc
```

Confirma la instalación y al finalizar tipea `mc` y presiona `<ENTER>`. Verás que puedes interactuar con mc.

En cada mensaje desde y hacia ambos extremos (la terminal y el servicio ssh) está tu programa de PHP en el medio haciendo de "pasamanos". Esto no es muy útil, pero te permite ver cómo funciona la librería.

## Un programa más interactivo.
A continuación escribo un programa interactivo para conectarme a cualquier servidor mediante ssh.
Claro está que no es de utilidad en sí. Pero el motivo por lo que lo expongo es para mostrar un flujo interactivo entre el usuario, PHP y la conexión ssh.

```php
require_once(dirname(__FILE__).'/bootstrap.php');
use \salodev\Worker;
use \salodev\IO;
use \salodev\SSH;
IO::Write("Please type the host: ");
IO::ReadLine(function($host) {
	IO::Write("Please type the port number: ");
	IO::ReadLine(function($port) use ($host) {
		IO::Write("Conecting to server...");
		try {
			$ssh = new SSH($host, $port);
		} catch (Exception $e) {
			IO::WriteLine('ERROR: ' . $e->getMessage());
			return;
		}
		IO::WriteLine("OK");
		IO::Write("Please enter your user: ");
		IO::ReadLine(function($username) use($ssh) {
			IO::Write("Please enter your password: ");
			IO::ReadLine(function($password) use($ssh, $username) {
				$ssh->authUserPassword($username, $password);
				IO::WriteLine("YOU ARE CONNECTED NOW.");
				$shell = $ssh->interact(array('terminalType'=>'xterm'));
				system("stty -icanon -echo");
				IO::Read(function($text) use ($shell) {
					$shell->write($text);
				}, 4, false);
				Worker::AddTask(function() use($shell) {
					IO::Write($shell->read());
				}, true, 'INTERACTIVE SSH SHELL LISTENER');
			});
		});
	});
});
Worker::Start();
```