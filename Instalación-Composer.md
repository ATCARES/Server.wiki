## [Instalación de Composer](https://getcomposer.org/doc/00-intro.md#installation-nix)

curl -s http://getcomposer.org/installer | php

sudo mv composer.phar /usr/local/bin/composer

###Creación de alias para ejecución global
Agregar en .bashrc el alias permanentemente

alias composer='/usr/local/bin/composer/composer.phar'

Se instalan extensiones empleando usuario _root_, se configuran las siguientes direcciones en el archivo _composer.json_:

_"vendor-dir":"/usr/share/mediawikifarm/vendor"_

_"installer-paths": {_

_"/extensions/{$name}":["type:mediawiki-extension"]_

_}_

[Manual de composer](http://librosweb.es/composer/)

[Sobre autoloader de composer](http://mouf-php.com/optimizing-composer-autoloader-performance)

[Sobre composer.json, composer.lock y autoloader](http://www.developed.be/2014/08/29/composer-dump-autoload-laravel/)
