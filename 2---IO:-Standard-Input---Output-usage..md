En el primer ejemplo mostré como crear un servicio de socket TCP. Pero ahora quiero darle a mi programa una nueva característica.
El proceso deberá leer la entrada estándar. De esta forma en cualquier momento puedo escribirle para conocer el estado del servicio. Por ejemplo quiero saber cuántas tareas está ejecutando el Worker, cuanta memoria está utilizando, o la lista de tareas del Worker.
Hacer todo esto con las librerías nativas de PHP sería muy complicado y engorroso. Voy a usar entonces la clase `\salodev\IO` que me permitirá fácilmente operar con la entrada y salida estándar del proceso.
Voy al ejemplo, paso a paso.

Incluyo lo necesario:
```php
require_once(dirname(__FILE__).'/bootstrap.php');
use \salodev\Socket;
use \salodev\SocketServer;
use \salodev\Worker;
use \salodev\IO;   
```
Ahora agrego el observador para el puerto 3000. Tal como hice en el primer ejemplo, leo una línea, la valido, la proceso, y respondo.
```php
SocketServer::AddListener('127.0.0.1', '3000', function(Socket $connection) {
	$connection->readLine(function($content) use ($connection){
		$json = json_decode($content);
		if ($json==null) {
			$connection->write('Bad json format: ' . $content);
			$connection->close();
		}
		$commandResponse = "HELLO WORLD!";
		$connection->write($commandResponse);
		$connection->close();
	});
});
```

Ahora agrego lo nuevo. Leo una linea de la entrada estándar, y respondo según corresponde con el comando tipeado por el usuario.
```php
IO::ReadLine(function($line) {	
	if ($line=='count') {
		IO::WriteLine(Worker::GetCountTasks());
	}
	if ($line=='mem') {
		IO::WriteLine(memory_get_usage());
	}
	if ($line=='list') {
		$rs = Worker::GetTasksList();
		foreach($rs as $index => $row) {
			IO::WriteLine(sprintf("#%-3d %-40s %s", $index, $row['taskName'], $row['persistent']?'PERSISTENT':''));
		}
	}
}, false);
```

Finalmente agrego el arranque del Worker.
```php
SocketServer::Start();
```

Es importante que se inicie el ciclo del Worker. En este caso uso SocketServer::Start() ya que éste tiene que cargar tareas, y luego invoca a Worker::Start().

Si quisiera leer la entrada estándar y no tengo un servidor de socket, claro que puedo. Entonces el ejemplo sería el siguiente:
```php
use salodev\Worker;
use salodev\IO;
IO::ReadLine(function($line) {
    IO::WriteLine("Hi, you typed: {$line}");
});
Worker::Start();
```

Queda visto cómo se puede hacer un programa complejo sin que ésto signifique complicar el código.