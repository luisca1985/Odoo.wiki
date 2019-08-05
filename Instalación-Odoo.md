# PostgreSQL

Fuente: [How To Install and Use PostgreSQL on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04)

## [Instalación de PostgreSQL](https://youtu.be/pmmd6ZCTriE)

Los repositorios por defecto de Ubuntu contienen paquetes Postgres, por lo tanto puedes instalarlos utilizando el sistema apt packaging.

Dado que es la primera vez que se utiliza apt en esta sesión,se debe refrescar el package index local, instalar el paquete Postgres a través de un paquete -contrib que agregará algunas utilidades y funcionalidades adicionales.

    sudo apt update
    sudo apt install postgresql postgresql-contrib

[Ver video](https://youtu.be/pmmd6ZCTriE)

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

### [Acceder a un Postgres prompt sin cambiar de cuenta](https://youtu.be/pmmd6ZCTriE)

También puede ejecutar el comando que desee con la cuenta de **postgres** directamente con `sudo`.

Por ejemplo, en lo último, se le indicó que llegara al prompt de Postgres cambiando primero al usuario **postgres** y luego ejecutando `psql` para abrir el indicador de Postgres. Puede hacer esto en un solo paso ejecutando el comando único `psql` como usuario de **postgres** con `sudo`, de esta manera:

    $ sudo -u postgres psql

Esto lo registrará directamente en Postgres sin el shell `bash` intermedio.

Nuevamente, puede salir de la sesión interactiva de Postgres escribiendo:

    postgres=# \q

[Ver video](https://youtu.be/pmmd6ZCTriE)

# Odoo 10 Community

Fuente: [Installing Odoo 10 Community on Ubuntu 16.04](https://www.vultr.com/docs/installing-odoo-10-community-on-ubuntu-16-04)

## Instalación Odoo 10 Community

### [Agregar el repositorio de paquetes de Odoo](https://youtu.be/VTNQGacm-iU)

Esto le permite instalar y actualizar Odoo sin tener que configurar todas las dependencias manualmente.

    sudo wget -O - https://nightly.odoo.com/odoo.key | apt-key add -
    sudo echo "deb http://nightly.odoo.com/10.0/nightly/deb/ ./" >> /etc/apt/sources.list.d/odoo.list
    sudo apt-get update

### [Instalar Odoo](https://youtu.be/VTNQGacm-iU)

Para instalar Odoo ingrese el siguiente comando:

    sudo apt-get install odoo

[Ver video](https://youtu.be/VTNQGacm-iU)

### [Configurar Odoo](https://youtu.be/7A_M06i2ZgQ)

Ahora puede acceder a Odoo usando su navegador web en la siguiente dirección.

    http://[your-vultr-instance-IP]:8069

Reemplace `[your-vultr-server-IP]` con la dirección IP de su instancia Vultr y no olvide agregar el número de puerto `8069` al final de la dirección.

Elija un nombre para la base de datos que creará Odoo, ingrese su dirección de correo electrónico y elija una contraseña para el usuario `admin`. continúe haciendo clic en el botón `Create database (Crear base de datos)`.

Una vez que se haya configurado la base de datos, accederá a la interfaz de usuario de Odoo, donde puede personalizar su sistema Odoo instalando aplicaciones.

[Ver video](https://youtu.be/VTNQGacm-iU)

### [Instalar Nginx para facilitar el acceso del usuario](https://youtu.be/XiCA0nfxBc8)

Fuente: [run odoo with nginx at port 80](https://www.digitalocean.com/community/questions/run-odoo-with-nginx-at-port-80)

Puede redirigir el tráfico en el `puerto HTTP (80)` y el `puerto HTTPS (443)` a Odoo (que se ejecuta en el `puerto 8069`) para que los usuarios ya no tengan que agregar el número de `puerto 8069` cada vez que acceden al sistema. El uso de Nginx también le permite asegurar Odoo usando un certificado SSL, el proceso para instalar un certificado SSL para Nginx se describe [aquí](https://www.vultr.com/docs/how-to-secure-your-nginx-powered-website-using-ssl-and-secure-ciphers).

**Instalar Nginx**

    $ sudo apt-get install nginx

Editar el archivo de configuración del sitio Nginx usando un editor de texto, como nano.

    nano /etc/nginx/sites-available/default

Encontrar las siguientes líneas.

    location / {
        try_files $uri $uri/ =404;
    }

Agregar el siguiente segmento.

    location / {
        proxy_pass http://localhost:8069;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

Guarde el archivo y cierre su editor de texto. Puede verificar los archivos de configuración de Nginx para asegurarse de que estén escritos correctamente:

    $ sudo nginx -t

Debería ver resultados que mencionan que las pruebas se pasan con éxito.

    Output
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful

Por último, para poner cambios en el efecto, vuelva a cargar Nginx.

    $ sudo systemctl reload nginx

Ahora se puede visitar el sistema Odoo desde el puerto 8069 y el puerto 80.

     http://[your-vultr-instance-IP]:8069
     http://[your-vultr-instance-IP]

[Ver video](https://youtu.be/XiCA0nfxBc8)

### [Odoo on Nginx without 8069 and SSL Secure Certificate](https://youtu.be/E2FPWK81pUc)

[https://www.youtube.com/watch?v=7bHSUCKt3SE](https://www.youtube.com/watch?v=7bHSUCKt3SE)

P1

    ubuntu@ip-172-31-4-14:~$ cat /etc/rc.local

P2

    root@ip-172-31-4-14:~# apt install nginx

P3

    root@ip-172-31-4-14:~# cd /etc/nginx 

P4

    root@ip-172-31-4-14:/etc/nginx# ls
    conf.d          koi-utf     nginx.conf    sites-available  uwsgi_params
    fastcgi.conf    koi-win     proxy_params  sites-enabled    win-utf
    fastcgi_params  mime.types  scgi_params   snippets

P5

    root@ip-172-31-4-14:/etc/nginx# cd sites-available/

P6

    root@ip-172-31-4-14:/etc/nginx/sites-available# ls
    default

P7

    root@ip-172-31-4-14:/etc/nginx/sites-available# nano default 

P8

    # Add index.php to the list if you are using PHP
    index index.html index.htm index.nginx-debian.html;

    server_name _;

    #location / {
            # First attempt to serve request as file, then
            # as directory, then fall back to displaying a 404.
            #try_files $uri $uri/ =404;
    #}
    
    # PORT 8069 to PORT 80
    location / {
        proxy_pass http://localhost:8069;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

P9

    root@ip-172-31-4-14:/etc/nginx/sites-available# nginx -t
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful

P10

    root@ip-172-31-4-14:/etc/nginx/sites-available# systemctl reload nginx.service 

P11 Ingresar a

https://letsencrypt.org/es/

P12

    root@ip-172-31-4-14:/etc/nginx/sites-available# apt update 

P13

    root@ip-172-31-4-14:/etc/nginx/sites-available# apt install python-certbot-nginx

P14

    # Add index.php to the list if you are using PHP
    index index.html index.htm index.nginx-debian.html;
    
    server_name chicharronesdelabuelo.com www.chicharronesdelabuelo.com;


P15

    root@ip-172-31-4-14:/etc/nginx/sites-available# nginx -t
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful
    root@ip-172-31-4-14:/etc/nginx/sites-available# ufw status
    Status: inactive
        
    root@ip-172-31-4-14:/etc/nginx/sites-available# cd //
    root@ip-172-31-4-14://# cd /etc/default/
    root@ip-172-31-4-14:/etc/default# 

    root@ip-172-31-4-14:/etc/default# ufw allow 'Nginx Full'
    Rules updated
    Rules updated (v6)
    root@ip-172-31-4-14:/etc/default# ufw status
    Status: inactive
    root@ip-172-31-4-14:/etc/default# ufw enable
    Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
    Firewall is active and enabled on system startup
    root@ip-172-31-4-14:/etc/default# ufw status
    Status: active
    
    To                         Action      From
    --                         ------      ----
    Nginx Full                 ALLOW       Anywhere                  
    Nginx Full (v6)            ALLOW       Anywhere (v6) 

    root@ip-172-31-4-14:/etc/default# ufw allow 'OpenSSH'
    Rule added
    Rule added (v6)
    root@ip-172-31-4-14:/etc/default# ufw status
    Status: active
    
    To                         Action      From
    --                         ------      ----
    Nginx Full                 ALLOW       Anywhere                  
    OpenSSH                    ALLOW       Anywhere                  
    Nginx Full (v6)            ALLOW       Anywhere (v6)             
    OpenSSH (v6)               ALLOW       Anywhere (v6)  

P15

    root@ip-172-31-4-14:/etc/default# certbot --nginx -d chicharronesdelabuelo.com
    Saving debug log to /var/log/letsencrypt/letsencrypt.log
    Plugins selected: Authenticator nginx, Installer nginx
    Enter email address (used for urgent renewal and security notices) (Enter 'c' to
    cancel): ventas@chicharronesdelabuelo.com
    Starting new HTTPS connection (1): acme-v02.api.letsencrypt.org

    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Please read the Terms of Service at
    https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf. You must
    agree in order to register with the ACME server at
    https://acme-v02.api.letsencrypt.org/directory
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    (A)gree/(C)ancel: A

    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Would you be willing to share your email address with the Electronic Frontier
    Foundation, a founding partner of the Let's Encrypt project and the non-profit
    organization that develops Certbot? We'd like to send you email about our work
    encrypting the web, EFF news, campaigns, and ways to support digital freedom.
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    (Y)es/(N)o: N
    Obtaining a new certificate
    Performing the following challenges:
    http-01 challenge for chicharronesdelabuelo.com
    Waiting for verification...
    Cleaning up challenges
    Resetting dropped connection: acme-v02.api.letsencrypt.org
    Deploying Certificate to VirtualHost /etc/nginx/sites-enabled/default
    
    Please choose whether or not to redirect HTTP traffic to HTTPS, removing HTTP access.
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    1: No redirect - Make no further changes to the webserver configuration.
    2: Redirect - Make all requests redirect to secure HTTPS access. Choose this for
    new sites, or if you're confident your site works on HTTPS. You can undo this
    change by editing your web server's configuration.
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Select the appropriate number [1-2] then [enter] (press 'c' to cancel): 2
    Redirecting all traffic on port 80 to ssl in /etc/nginx/sites-enabled/default
    
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Congratulations! You have successfully enabled https://chicharronesdelabuelo.com
    
    You should test your configuration at:
    https://www.ssllabs.com/ssltest/analyze.html?d=chicharronesdelabuelo.com
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    
    IMPORTANT NOTES:
     - Congratulations! Your certificate and chain have been saved at:
       /etc/letsencrypt/live/chicharronesdelabuelo.com/fullchain.pem
       Your key file has been saved at:
       /etc/letsencrypt/live/chicharronesdelabuelo.com/privkey.pem
       Your cert will expire on 2019-11-03. To obtain a new or tweaked
       version of this certificate in the future, simply run certbot again
       with the "certonly" option. To non-interactively renew *all* of
       your certificates, run "certbot renew"
     - Your account credentials have been saved in your Certbot
       configuration directory at /etc/letsencrypt. You should make a
       secure backup of this folder now. This configuration directory will
       also contain certificates and private keys obtained by Certbot so
       making regular backups of this folder is ideal.
     - If you like Certbot, please consider supporting our work by:

       Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
       Donating to EFF:                    https://eff.org/donate-le

P16

    root@ip-172-31-4-14:/etc/default# certbot --nginx -d chicharronesdelabuelo.com -d 
    www.chicharronesdelabuelo.com
    Saving debug log to /var/log/letsencrypt/letsencrypt.log
    Plugins selected: Authenticator nginx, Installer nginx
    Starting new HTTPS connection (1): acme-v02.api.letsencrypt.org
    
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    You have an existing certificate that contains a portion of the domains you
    requested (ref: /etc/letsencrypt/renewal/chicharronesdelabuelo.com.conf)
    
    It contains these names: chicharronesdelabuelo.com
    
    You requested these names for the new certificate: chicharronesdelabuelo.com,
    www.chicharronesdelabuelo.com.
    
    Do you want to expand and replace this existing certificate with the new
    certificate?
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    (E)xpand/(C)ancel: E
    Renewing an existing certificate
    Performing the following challenges:
    http-01 challenge for www.chicharronesdelabuelo.com
    Waiting for verification...
    Cleaning up challenges
    Resetting dropped connection: acme-v02.api.letsencrypt.org
    Deploying Certificate to VirtualHost /etc/nginx/sites-enabled/default
    Deploying Certificate to VirtualHost /etc/nginx/sites-enabled/default
    
    Please choose whether or not to redirect HTTP traffic to HTTPS, removing HTTP access.
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    1: No redirect - Make no further changes to the webserver configuration.
    2: Redirect - Make all requests redirect to secure HTTPS access. Choose this for
    new sites, or if you're confident your site works on HTTPS. You can undo this
    change by editing your web server's configuration.
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Select the appropriate number [1-2] then [enter] (press 'c' to cancel): 2
    Traffic on port 80 already redirecting to ssl in /etc/nginx/sites-enabled/default
    No matching insecure server blocks listening on port 80 found.
    
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Your existing certificate has been successfully renewed, and the new certificate
    has been installed.
    
    The new certificate covers the following domains:
    https://chicharronesdelabuelo.com and https://www.chicharronesdelabuelo.com
    
    You should test your configuration at:
    https://www.ssllabs.com/ssltest/analyze.html?d=chicharronesdelabuelo.com
    https://www.ssllabs.com/ssltest/analyze.html?d=www.chicharronesdelabuelo.com
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    
    IMPORTANT NOTES:
     - Congratulations! Your certificate and chain have been saved at:
       /etc/letsencrypt/live/chicharronesdelabuelo.com/fullchain.pem
       Your key file has been saved at:
       /etc/letsencrypt/live/chicharronesdelabuelo.com/privkey.pem
       Your cert will expire on 2019-11-03. To obtain a new or tweaked
       version of this certificate in the future, simply run certbot again
       with the "certonly" option. To non-interactively renew *all* of
       your certificates, run "certbot renew"
     - If you like Certbot, please consider supporting our work by:
    
       Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
       Donating to EFF:                    https://eff.org/donate-le

P17

    # PORT 8069 to PORT 80
    location / {
         proxy_pass http://localhost:8069;
         proxy_http_version 1.1;
         proxy_set_header Upgrade $http_upgrade;
         proxy_set_header Connection 'upgrade';
         proxy_set_header Host $host;
         proxy_cache_bypass $http_upgrade;
    }

P18

    server {
        if ($host = chicharronesdelabuelo.com) {
            return 301 https://$host$request_uri;
        } # managed by Certbot
    
        if ($host = www.chicharronesdelabuelo.com) {
            return 301 https://$host$request_uri;
        } # managed by Certbot
    
            listen 80 default_server;
            listen [::]:80 default_server;
    
            server_name chicharronesdelabuelo.com www.chicharronesdelabuelo.com;
        return 404; # managed by Certbot
    }

### [Instalar wkhtmltopdf Ubuntu 16.04](https://youtu.be/47fFDLfBtKg)

Fuente: [wkhtmltopdf 0.12.5 - Ubuntu 16.04 x64](https://gist.github.com/srmds/2507aa3bcdb464085413c650fe42e31d)

    $ wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.xenial_amd64.deb
    $ sudo dpkg -i wkhtmltox_0.12.5-1.xenial_amd64.deb
    $ sudo apt -f install

**Problemas de instalación**

Fuente: [Unable to install wk .deb](https://askubuntu.com/questions/651244/unable-to-install-wk-deb/651247)

Para solucionar problemas en la instalación como el siguiente, puede instalar gdebi:

    dpkg: dependency problems prevent configuration of wkhtmltox:
     wkhtmltox depends on fontconfig; however:
      Package fontconfig is not installed.
     wkhtmltox depends on libjpeg-turbo8; however:
      Package libjpeg-turbo8 is not installed.
     wkhtmltox depends on xfonts-base; however:
      Package xfonts-base is not installed.
     wkhtmltox depends on xfonts-75dpi; however:
      Package xfonts-75dpi is not installed.

Para instalar gdebi

    sudo apt-get install gdebi

Si tienes problemas ingresa:

    sudo apt-get -f install

Y nuevamente `sudo apt-get install gdebi`

Luego utiliza `gdebi` para instalar `wkhtmltox`.

    sudo gdebi wkhtmltox_0.12.5-1.xenial_amd64.deb
    sudo apt -f install

[Ver video](https://youtu.be/47fFDLfBtKg)

### Configuración Odoo

El archivo de configuración se puede encontrar en `/etc/odoo/odoo.conf`

Cuando se edita el archivo de configuración, Odoo debe reiniciarse utilizando `service`:

    $ sudo service odoo restart
    Restarting odoo: ok

# Ajustar Dominio
[Ver video]()