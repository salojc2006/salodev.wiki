Para poder probar los ejemplos de la wiki, configura tu entorno de trabajo ejecutando los siguientes comandos en un terminal:
```bash
mkdir repos
cd repos
git clone https://github.com/salojc2006/salodev.git
git clone https://github.com/salojc2006/cuif.git
#git clone ... some other repos...
cd ..
mkdir apps
mkdir apps/tutorials
cd apps/tutorials
#working directory!
```

la estructura de directorios será la siguiente:
```
../yourcurrentdir
   +--> repos
   +    +--> salodev
   +    +--> cuif
   +    +--> ..
   +--> apps
        +--> tutorials
             +--> #you are here!
```

Ahora tienes que agregar un archivo `bootstrap.php` que se encargará de registrar los autoloaders para las clases de los repositorios. El archivo debes ubicarlo en la siguiente ruta: `../yourcurrentdir/apps/tutorials/bootstrap.php` y el contenido el siguiente:

```php
<?php
set_time_limit(0);
spl_autoload_register(function($className) {
	$baseDir = dirname(dirname(dirname(__FILE__))) . '/repos';
	$className = str_replace('\\','/', $className);
    $classFile = "{$baseDir}/{$className}.class.php";
    if (file_exists($classFile)) {
        require_once($classFile);
		return;
	}
	$interfaceFile = "{$baseDir}/{$className}.interface.php";
	if (file_exists($interfaceFile)) {
		require_once($interfaceFile);
	}
});
```

en este archivo debes incluir todos los autoloaders que creas necesarios. Para todos mis repositorios bastará con con el que expongo.
Ahora sí pudedes agregar un archivo `ejemplo1.php` en el raíz de la carpeta `tutorials` y ejecutarlo con php. PAra verificar que todo esté correctamente configurado, escribe el siguiente código:
```php
#!/usr/bin/php
<?php
require_once(dirname(__FILE__).'/bootstrap.php');
\salodev\IO::WriteLine('HELLO WORLD!');
```
ahora agregar permiso de ejecución a tu archivo `ejemplo1.php`, y a continuación ejecutamos:
```bash
chmod +x ejemplo1.php
./ejemplo1.php
```