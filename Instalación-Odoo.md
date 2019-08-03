# PostgreSQL

Fuente: [How To Install and Use PostgreSQL on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04)

## Instalación de PostgreSQL

Los repositorios por defecto de Ubuntu contienen paquetes Postgres, por lo tanto puedes instalarlos utilizando el sistema apt packaging.

Dado que es la primera vez que se utiliza apt en esta sesión,se debe refrescar el package index local, instalar el paquete Postgres a través de un paquete -contrib que agregará algunas utilidades y funcionalidades adicionales.

       sudo apt update
       sudo apt install postgresql postgresql-contrib

## Utilizando Roles y Bases de Datos de Postgres

By default, Postgres uses a concept called "roles" to handle in authentication and authorization. These are, in some ways, similar to regular Unix-style accounts, but Postgres does not distinguish between users and groups and instead prefers the more flexible term "role".

Upon installation, Postgres is set up to use ident authentication, meaning that it associates Postgres roles with a matching Unix/Linux system account. If a role exists within Postgres, a Unix/Linux username with the same name is able to sign in as that role.

The installation procedure created a user account called postgres that is associated with the default Postgres role. In order to use Postgres, you can log into that account.

There are a few ways to utilize this account to access Postgres.

Switching Over to the postgres Account
Switch over to the postgres account on your server by typing:

sudo -i -u postgres
You can now access a Postgres prompt immediately by typing:

psql
This will log you into the PostgreSQL prompt, and from here you are free to interact with the database management system right away.

Exit out of the PostgreSQL prompt by typing:

\q
This will bring you back to the postgres Linux command prompt.

Accessing a Postgres Prompt Without Switching Accounts
You can also run the command you'd like with the postgres account directly with sudo.

For instance, in the last example, you were instructed to get to the Postgres prompt by first switching to the postgres user and then running psql to open the Postgres prompt. You could do this in one step by running the single command psql as the postgres user with sudo, like this:

sudo -u postgres psql
This will log you directly into Postgres without the intermediary bash shell in between.

Again, you can exit the interactive Postgres session by typing:

\q
Many use cases require more than one Postgres role. Read on to learn how to configure these.

