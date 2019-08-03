# Instalación de PostgreSQL

Los repositorios por defecto de Ubuntu contienen paquetes Postgres, por lo tanto puedes instalarlos utilizando el sistema apt packaging.

Dado que es la primera vez que se utiliza apt en esta sesión,se debe refrescar el package index local, instalar el paquete Postgres a través de un paquete -contrib que agregará algunas utilidades y funcionalidades adicionales.

       sudo apt update
       sudo apt install postgresql postgresql-contrib
       Now that the software is installed, we can go over how it works and how it may be different from similar 
       database management systems you may have used.
