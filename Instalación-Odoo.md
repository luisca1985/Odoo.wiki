# Instalación de PostgreSQL

Revisar [fuente](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04)

Los repositorios por defecto de Ubuntu contienen paquetes Postgres, por lo tanto puedes instalarlos utilizando el sistema apt packaging.

Dado que es la primera vez que se utiliza apt en esta sesión,se debe refrescar el package index local, instalar el paquete Postgres a través de un paquete -contrib que agregará algunas utilidades y funcionalidades adicionales.

       sudo apt update
       sudo apt install postgresql postgresql-contrib

