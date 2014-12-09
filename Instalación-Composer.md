## [Instalación de Composer](https://getcomposer.org/doc/00-intro.md#installation-nix)

curl -s http://getcomposer.org/installer | php

sudo mv composer.phar /usr/local/bin/composer

###Creación de alias para ejecución global
Agregar en .bashrc el alias permanentemente

alias composer='/usr/local/bin/composer/composer.phar'
