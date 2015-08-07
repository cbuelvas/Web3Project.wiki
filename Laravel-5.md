##Laravel 5

Antes de instalar Laravel 5 en muestro proyecto debemos clonar el proyecto en la carpeta de destino (para estos pasos debe tener configurado las claves ssh en GitHub), para ello hacemos uso del comando **git clone** en la terminal, Git tiene que ser instalado con anterioridad (Vea el apartado Herramientas).

> `git clone git@github.com:cbuelvas/Web3Project.git`

Luego, nos movemos a la carpeta del proyecto usando la terminal

> `cd Web3Project`

Descargamos en esta ubicación **Composer** y lo usaremos para instalar **Laravel 5**

> `curl -sS https://getcomposer.org/installer | php`

Luego se mueve Composer al PATH del sistema para que sea accesible desde cualquier carpeta.

> `sudo mv composer.phar /usr/bin/composer`

Se procede ahora a instalar en nuestro proyecto el framework Laravel 5

> `composer create-project laravel/laravel --prefer-dist`

Y con esto estamos listos para iniciar.
