Después de haber instalado el paquete de mediawiki, encontramos la siguiente estructura de directorios:

* _/etc/mediawiki_ contiene los archivos de configuración de mediawiki

* _/usr/share/doc/mediawiki_ archivos de documentación

* _/usr/share/mediawiki_ contiene el código fuente, se accesa vía enlaces _/var/lib/mediawiki_

* _/var/lib/mediawiki_ corresponde al sitio e incluye enlaces a los archivos de configuracion _/etc/mediawiki_

## Wikifarm
 
* _/usr/share/mediawikifarm_ contiene el código fuente, se accesa vía enlaces en _/var/lib/mediawiki_

* _/usr/share/mediawikifarm/_ contiene el código fuente, se accesa vía enlaces en _/var/lib/mediawiki_

* _/usr/share/mediawikifarm-extensions_ contiene el código fuente, se accesa vía enlaces en _/var/lib/mediawiki/extensions_

* _/usr/share/mediawikifarm/vendor_ dirección donde se instalan las extensiones empleando _composer.phar_
