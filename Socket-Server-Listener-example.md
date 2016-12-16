You can expose easily a backend service via TCP Socket, directly with PHP.

```php
#!/usr/bin/php
<?php
require_once(dirname(__FILE__).'/bootstrap.php');

\salodev\SocketServer::AddListener('127.0.0.1', '3000', function(\salodev\Socket $connection) {
	$connection->readLine(function($content) use ($connection){
		$json = json_decode($content);
		if ($json==null) {
			$connection->write('Bad json format: ' . $content);
			$connection->close();
		}
		$command = $json->command;
		$data    = $json->data;
		$commandResponse = MySystem::Call($command, $data);
		$connection->write($commandResponse);
		$connection->close();
	});
});
\salodev\SocketServer::Start();
```

This example is simple, some things are missing here. Json format is not validated. MySystem::Call() must be catched for exeptions, in order to keep your service online and serve a useful response to requester.