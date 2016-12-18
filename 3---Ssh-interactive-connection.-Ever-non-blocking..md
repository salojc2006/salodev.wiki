lalal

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