# PostgreSQL

Fuente: [How To Install and Use PostgreSQL on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04)

## [Instalación de PostgreSQL](https://youtu.be/3PzaD1x5P0E)

Los repositorios por defecto de Ubuntu contienen paquetes Postgres, por lo tanto puedes instalarlos utilizando el sistema apt packaging.

Dado que es la primera vez que se utiliza apt en esta sesión,se debe refrescar el package index local, instalar el paquete Postgres a través de un paquete -contrib que agregará algunas utilidades y funcionalidades adicionales.

    sudo apt update
    sudo apt install postgresql postgresql-contrib

[Ver video](https://youtu.be/3PzaD1x5P0E)

## Utilizando Roles y Bases de Datos de Postgres

Por defecto, Postgres utiliza un concepto llamado **roles (roles)** para manejar la autenticación y autorización. Éstas son, de alguna manera, similar al estilo regular de las cuentas de Unix, sin embargo, Postgres no distingue entre usuarios y grupos y envés de esto se prefiere el término flexible de **role (rol)**.

Dentro de la instalación, Postgres está configurado como identidad de autenticación, lo cual significa que se asocian los roles de Postgres con una cuenta de sistemas Unix/Linux. Si un rol existe dentro de Postgres, un nombre de usuario Unix/Linux con el mismo nombre se habilita para para iniciar sesión con ese rol.

El proceso de instalación crea una cuenta de usuario llamada postgres que está asociada con el rol por defecto de Postgres. Con el fin de utilizar Postgres, puede iniciar sesión utilizando dicha cuenta.

Hay algunas formas para utilizar esta cuenta para acceder a Postgres.

### Cambiar a la cuenta de postgres

Cambie a la cuenta de **postgres** dentro de su servidor 

Cambie a la cuenta de postgres dentro de servidor escribiendo:

    $ sudo -i -u postgres

You can now access a Postgres prompt immediately by typing:

Ahora puede acceder a un Postgres prompt de manera inmediata escribiendo:

    $ psql

Esto lo conectará al PostgreSQL prompt, y desde aquí puede interactuar con el sistema de administración de la base de datos de inmediato.

Puede salir del PostgreSQL prompt escribiendo:

    postgres=# \q

Esto lo llevara de vuelta al `postgres` command prompt de Linux.

### [Acceder a un Postgres prompt sin cambiar de cuenta](https://youtu.be/3PzaD1x5P0E)

También puede ejecutar el comando que desee con la cuenta de **postgres** directamente con `sudo`.

For instance, in the last example, you were instructed to get to the Postgres prompt by first switching to the postgres user and then running psql to open the Postgres prompt. You could do this in one step by running the single command psql as the postgres user with sudo, like this:


Por ejemplo, en el último ejemplo, se le indicó que llegara al prompt de Postgres cambiando primero al usuario **postgres** y luego ejecutando `psql` para abrir el indicador de Postgres. Puede hacer esto en un solo paso ejecutando el comando único `psql` como usuario de **postgres** con `sudo`, de esta manera:

    $ sudo -u postgres psql

Esto lo registrará directamente en Postgres sin el shell `bash` intermedio.

Nuevamente, puede salir de la sesión interactiva de Postgres escribiendo:

    postgres=# \q

[Ver video](https://youtu.be/3PzaD1x5P0E)

# Python

## Instalar Python

Fuente: [How to Install Pip on Ubuntu 18.04](https://linuxize.com/post/how-to-install-pip-on-ubuntu-18.04/)

### Instalar pip para Python 2

Python 2 no está instalado por defecto en Ubuntu 18.04. Para instalar Python 2 y pip para Python 2, complete los siguientes pasos:

1. Actualice el índice del paquete ejecutando el siguiente comando:

       $ sudo apt update

2. Instale pip para Python 2 con:

       $ sudo apt install python-pip

    El comando anterior instalará Python2, Pip y todas las dependencias necesarias para construir módulos de Python.

3. Verifique la instalación imprimiendo la versión de pip:

       $ pip --version

   
   La versión puede variar, pero se verá más o menos así:

       Output
       pip 9.0.1 from /usr/lib/python2.7/dist-packages (python 2.7)

## Librerías de Python

Fuente: [Odoo 10 iusse on ubuntu 18.04](https://www.odoo.com/es_ES/forum/ayuda-1/question/odoo-10-iusse-on-ubuntu-18-04-142313)

Si ha descargado el paquete odoo_10.0.latest_all.deb del sitio odoo.com en Linux Ubuntu 18.04, y cuando intenta instalar el paquete .deb con apt-get, recibe un mensaje de error que dice que las bibliotecas "python-imaging" y "python-pypdf" no son instalables.

Puede actualizar su biblioteca de Python una por una. Por ejemplo:

    pip install pyPdf
    pip install python-pillow
    pip install python-pypdf2

También puede utilizar:

    apt-get install python3-pypdf2

# Odoo 10 Community

Fuente: [Installing Odoo 10 Community on Ubuntu 16.04](https://www.vultr.com/docs/installing-odoo-10-community-on-ubuntu-16-04)

## Instalación Odoo 10 Community

### Agregar el repositorio de paquetes de Odoo

Esto le permite instalar y actualizar Odoo sin tener que configurar todas las dependencias manualmente.

    sudo wget -O - https://nightly.odoo.com/odoo.key | apt-key add -
    sudo echo "deb http://nightly.odoo.com/10.0/nightly/deb/ ./" >> /etc/apt/sources.list.d/odoo.list
    sudo apt-get update

### Instalar Odoo

Para instalar Odoo ingrese el siguiente comando:

    sudo apt-get install odoo