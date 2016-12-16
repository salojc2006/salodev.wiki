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
Plus, requesting some file, may cause fatal error, that will put down your system. So how prevent it? Easy way is fork the process, also may be execute another programs. Both are viable with salodev wrappers.

Forking:
```php
#!/usr/bin/php
<?php
require_once(dirname(__FILE__).'/bootstrap.php');

\salodev\SocketServer::AddListener('127.0.0.1', '3000', function(\salodev\Socket $connection) {
	$connection->readLine(function($content) use ($connection){
		\salodev\Thread::Fork(function() use($content, $connection){
			$json = json_decode($content);
			if ($json==null) {
				$connection->write('Bad json format: ' . $content);
				$connection->close();
			}
			$command = $json->command;
			$data    = $json->data;

			// make fatal error:
			$commandResponse = UnexistentClass::Call($command, $data);
			$connection->write($commandResponse);
			$connection->close();
		});
	});
});
\salodev\SocketServer::Start();
```

Yo will see fatal error logged in your server console, but service is available for new connections.

It is not a good solution yet. When you need modify your application, will be need restart the service. Why? because application files are allocated on memmory. You need relocate it.
So, what is the solution? Call to another program, into a new process, Let me show:

```php
\salodev\SocketServer::AddListener('127.0.0.1', '3000', function(\salodev\Socket $connection) {
	$connection->readLine(function($content) use ($connection){
		$json = json_decode($content);
		if ($json==null) {
			$connection->write('Bad json format: ' . $content);
			$connection->close();
		}
		$wd = dirname(__FILE__);
		$process = new \salodev\Process($wd.'/receiver.php ', $wd);
		$process->write($content);
		\salodev\Worker::AddTask(function($taskIndex) use ($process, $connection) {
			$connection->write($process->read());
			$connection->write($process->readError());
			if (!$process->isRunning()) {
				$connection->close();
				\salodev\Worker::RemoveTask($taskIndex);
			}
		});
	});
});
\salodev\SocketServer::Start();
```
Obviously, is just an example. I missed validation process response, that should be an JSON (for this case), but it demostrates how you can build two things isolated. In first place a socket service. In other instance, your application isolated of socket service. In addition this architecture allow you make tests from commnadline.
Here the key is *isolating all things so as possible*.