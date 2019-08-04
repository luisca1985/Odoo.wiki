Para revisar la documentación fuente se puede dirigir a la [Documentación de AWS](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html)

Si ya se ha inscrito en Amazon Web Services (AWS), puede comenzar a utilizar Amazon EC2 de inmediato. Puede abrir la consola de Amazon EC2, elegir **Launch Instance (Lanzar instancia)** y seguir los pasos del asistente de lanzamiento para lanzar la primera instancia.

Si todavía no se ha inscrito en AWS, o si necesita asistencia para lanzar la primera instancia, realice las siguientes tareas para prepararse para utilizar Amazon EC2:

1. [Inscripción en AWS](https://github.com/luisca1985/Odoo/wiki/Configuraci%C3%B3n-con-Amazon-EC2#inscripci%C3%B3n-en-aws)
2. [Creación de un usuario de IAM](https://github.com/luisca1985/Odoo/wiki/Configuraci%C3%B3n-con-Amazon-EC2#creaci%C3%B3n-de-un-usuario-de-iam)
3. [Creación de un par de claves](https://github.com/luisca1985/Odoo/wiki/Configuraci%C3%B3n-con-Amazon-EC2#creaci%C3%B3n-de-un-par-de-claves)
4. [Crear una nube virtual privada (VPC)](https://github.com/luisca1985/Odoo/wiki/Configuraci%C3%B3n-con-Amazon-EC2#crear-una-nube-virtual-privada-vpc)
5. [Creación de un grupo de seguridad](https://github.com/luisca1985/Odoo/wiki/Configuraci%C3%B3n-con-Amazon-EC2#creaci%C3%B3n-de-un-grupo-de-seguridad)

# [Inscripción en AWS](http://youtu.be/iUyZxiTv8hM)

Al inscribirse en *Amazon Web Services (AWS)*, su cuenta de AWS se inscribe automáticamente en todos los servicios de AWS, incluido Amazon EC2. Solo se le cobrará por los servicios que utilice.

Con Amazon EC2 paga únicamente por lo que usa. Si es cliente nuevo de AWS, puede comenzar con Amazon EC2 de forma gratuita. Para obtener más información, consulte [Capa gratuita de AWS](https://aws.amazon.com/es/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc).

Si ya dispone de una cuenta de AWS, pase a la siguiente tarea. Si no dispone de una cuenta de AWS, utilice el siguiente procedimiento para crear una.

**Para crear una cuenta de AWS**

Abra https://portal.aws.amazon.com/billing/signup.

Siga las instrucciones en línea.

Parte del procedimiento de inscripción consiste en recibir una llamada telefónica e indicar un código de verificación en el teclado del teléfono.

Anote su número de cuenta de AWS porque lo necesitará en la siguiente tarea.

[Ver video](http://youtu.be/iUyZxiTv8hM)

# [Creación de un usuario de IAM](https://youtu.be/UN4w_EvlzNY)

Cuando obtenga acceso a los servicios de AWS, como Amazon EC2, debe proporcionar las credenciales para que estos puedan determinar si tiene permiso de acceso a sus recursos. La consola requiere que especifique la contraseña. Puede crear claves de acceso para su cuenta de AWS para tener acceso a la interfaz de línea de comandos o API. No obstante, no recomendamos que tenga acceso a AWS con las credenciales de su cuenta de AWS; es mejor que utilice AWS *Identity and Access Management (IAM)* en su lugar. Cree un usuario de IAM y añádalo a un grupo de IAM con permisos administrativos, o conceda al usuario permisos administrativos. A continuación, puede tener acceso a AWS mediante una dirección URL especial y las credenciales del usuario de IAM.

Si se ha inscrito en AWS, pero no ha creado un usuario de IAM para usted, puede crearlo en la consola de IAM. Si no está familiarizado con el uso de la consola, consulte [Trabajar con la Consola de administración de AWS](https://docs.aws.amazon.com/es_es/awsconsolehelpdocs/latest/gsg/getting-started.html) para obtener una visión general.

Para crearse usted mismo un usuario administrador y agregarlo a un grupo de administradores (consola)

1. Utilice la dirección de correo electrónico y la contraseña de su cuenta de AWS para iniciar sesión como _[Usuario de la cuenta raíz de AWS](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/id_root-user.html)_ en la consola de IAM en https://console.aws.amazon.com/iam/.

**nota**

Le recomendamos que siga la práctica recomendada de utilizar el usuario de IAM **Administrator** como se indica a continuación y guardar de forma segura las credenciales de usuario raíz. Inicie sesión como usuario raíz únicamente para realizar algunas [tareas de administración de servicios y de cuentas](https://docs.aws.amazon.com/es_es/general/latest/gr/aws_tasks-that-require-root.html).

2. En el panel de navegación, elija **Users (Usuarios)** y, a continuación, elija **Add user (Añadir usuario)**.

3. En **User name (Nombre de usuario)**, escriba **Administrator**.

4. Marque la casilla situada junto a **Consola de administración de AWS access (Acceso a la Consola de administración de AWS)**. A continuación, seleccione **Custom password (Contraseña personalizada)** y luego escriba la nueva contraseña en el cuadro de texto.

5. (Opcional) De forma predeterminada, AWS requiere al nuevo usuario que cree una nueva contraseña la primera vez que inicia sesión. Puede quitar la marca de selección de la casilla de verificación situada junto a **User must create a new password at next sign-in (El usuario debe crear una nueva contraseña en el siguiente inicio de sesión)** para permitir al nuevo usuario restablecer su contraseña después de iniciar sesión.

6. Elija **Next: Permissions**.

7. En **Set permissions (Establecer persmisos)**, elija **Add user to group (Añadir usuario a grupo)**.

8. Elija **Create group (Crear grupo)**.

9. En el cuadro de diálogo **Create group (Crear grupo)**, en **Group name (Nombre del grupo)** escriba **Administrators**.

10. Elija **Filter policies (Filtrar políticas)** y, a continuación, seleccione **AWS managed -job function (Función de trabajo administrada por AWS)** para filtrar el contenido de la tabla.

11. En la lista de políticas, active la casilla de verificación **AdministratorAccess**. A continuación, elija **Create group (Crear grupo)**.

**nota**

Debe activar el acceso de usuarios y roles de IAM a Facturación para poder utilizar la los permisos **AdministratorAccess** para el acceso a la consola de AWS Billing and Cost Management. Para ello, siga las instrucciones que se indican en el [paso 1 del tutorial sobre cómo delegar el acceso a la consola de facturación](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/tutorial_billing.html).

12. Retroceda a la lista de grupos y active la casilla de verificación del nuevo grupo. Elija **Refresh** si es necesario para ver el grupo en la lista.

13. Elija **Next: Tags (Siguiente: Etiquetas)**.

14. (Opcional) Añadir metadatos al rol asociando las etiquetas como pares de clave-valor. Para obtener más información sobre el uso de etiquetas en IAM, consulte Etiquetado de entidades de IAM en la _Guía del usuario de IAM_.

15. Elija **Next: Review** para ver la lista de suscripciones a grupos que se van a añadir al nuevo usuario. Cuando esté listo para continuar, elija **Create user (Crear usuario)**.

Puede usar este mismo proceso para crear más grupos y usuarios y para conceder a los usuarios acceso a los recursos de la cuenta de AWS. Para obtener información sobre cómo usar las políticas que restringen los permisos de los usuarios a recursos de AWS específicos, consulte [Administración de acceso](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/access.html) y [Políticas de ejemplo](https://docs.aws.amazon.com/es_es/IAM/latest/UserGuide/access_policies_examples.html).

Para iniciar sesión como este nuevo usuario de IAM, cierre la sesión de la consola de AWS y después utilice la siguiente dirección URL, donde _su_id_de_cuenta_de_aws_ es su número de cuenta de AWS sin los guiones (por ejemplo, si su número de cuenta de AWS es 1234-5678-9012, su ID de cuenta de AWS será 123456789012):

       https://your_aws_account_id.signin.aws.amazon.com/console/

Especifique el nombre de usuario de IAM (no su dirección de correo electrónico) y la contraseña que acaba de crear. Cuando haya iniciado sesión, en la barra de navegación se mostrará "_su_nombre_de_usuario @ su_id_de_cuenta_de_aws_".

Si no desea que la dirección URL de la página de inicio de sesión contenga el ID de su cuenta de AWS, puede crear un alias de cuenta. En la consola de IAM, elija **Dashboard (Panel)** en el panel de navegación. En el panel, elija **Customize (Personalizar)** y especifique un alias, como el nombre de su empresa. Para iniciar sesión después de crear un alias de cuenta, use la siguiente dirección URL:

       https://your_account_alias.signin.aws.amazon.com/console/

Para verificar el enlace de inicio de sesión de los usuarios de IAM de su cuenta, abra la consola de y compruebe **el enlace de inicio de sesión de los usuarios de IAM** en el panel.

Para obtener más información acerca de IAM, consulte [IAM y Amazon EC2](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/UsingIAM.html#intro-to-iam).

[Ver video](https://youtu.be/UN4w_EvlzNY)

# [Creación de un par de claves](https://youtu.be/j-g866HB8OQ)

AWS utiliza una criptografía de clave pública para proteger la información de acceso de la instancia. Una instancia de Linux no tiene contraseñas; en su lugar, se utiliza un par de claves para iniciar sesión en su instancia de manera segura. Usted especifica el nombre del par de claves cuando lanza la instancia, luego proporciona la clave privada cuando inicia sesión con SSH.

Si aún no ha creado un par de claves, puede crear uno con la consola de Amazon EC2. Recuerde que si pretende lanzar instancias en varias regiones deberá crear un par de claves en cada una de ellas. Para obtener más información acerca de las regiones, consulte [Regiones y zonas de disponibilidad](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/using-regions-availability-zones.html).

**Para crear un par de claves**

1. Inicie sesión en AWS con la URL que ha creado en la sección anterior.

2. Desde el panel de AWS, elija **EC2** para abrir la consola de Amazon EC2.

3. En la barra de navegación, seleccione una región para el par de claves. Puede seleccionar cualquier región disponible, independientemente de su ubicación. Sin embargo, los pares de claves son específicos de una región; por ejemplo, si tiene pensado lanzar una instancia en Región EE.UU Este (Ohio), debe crear un par de claves para la instancia en Región EE.UU Este (Ohio).
					
4. En el panel de navegación, en **NETWORK & SECURITY**, seleccione **Key Pairs**.

**sugerencia**

El panel de navegación se encuentra en el lado izquierdo de la consola. Si no ve el panel, puede que este se haya minimizado; elija la flecha para ampliar el panel. Puede que tenga que desplazarse hacia abajo para ver el enlace **Key Pairs (Pares de claves)**.

5. Seleccione **Create Key Pair**.

6. Escriba un nombre para el nuevo par de claves en el campo **Key pair name (Nombre del par de claves)** del cuadro de diálogo **Create Key Pair (Crear par de claves)** y, a continuación, seleccione **Create (Crear)**. Utilice un nombre fácil de recordar, como su nombre de usuario de IAM, seguido de -key-pair y del nombre de la región. Por ejemplo, _me-key-pairuseast2_.

7. Su navegador descargará el archivo de clave privada automáticamente. El nombre de archivo base es el nombre que especificó como nombre del par de claves, y la extensión del archivo es .pem. Guarde el archivo de clave privada en un lugar seguro.

**importante**

Esta es la única oportunidad para guardar el archivo de clave privada. Deberá proporcionar el nombre de su par de claves al lanzar una instancia, y la clave privada correspondiente cada vez que se conecte a dicha instancia.

8. Si va a usar un cliente SSH en un equipo Mac o Linux para conectarse a su instancia de Linux, utilice el comando a continuación para establecer los permisos de su archivo de clave privada de manera que solo usted pueda leerlo.

       chmod 400 your_user_name-key-pair-region_name.pem

Si no configura estos permisos, no podrá conectarse a la instancia con este par de claves. Para obtener más información, consulte [Error: Unprotected Private Key File](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#troubleshoot-unprotected-key).

Para obtener más información, consulte [Pares de claves de Amazon EC2](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/ec2-key-pairs.html).

**Para conectarse a la instancia mediante el par de claves**

Para conectarse a la instancia de Linux desde un equipo que ejecute Mac o Linux, especificará el archivo .pem a su cliente SSH con la opción -i y la ruta a su clave privada.

* [Ver video](https://youtu.be/j-g866HB8OQ)
* [Ver video 2. Para  Linux](https://youtu.be/Zp2z8NBN0zA)

# [Crear una nube virtual privada (VPC)](https://youtu.be/Myz7-Mi4sq0)

Amazon VPC le permite lanzar recursos de AWS en la red virtual que ha definido, lo que se conoce como una nube virtual privada (VPC). Los tipos de instancias EC2 más recientes requiere que lance las instancias en una VPC. Si dispone de una VPC predeterminada, puede omitir esta sección y pasar a la siguiente tarea [Creación de un grupo de seguridad](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html#create-a-base-security-group). Para determinar si tiene una VPC predeterminada, abra la consola de Amazon EC2 y busque **Default VPC (VPC predeterminada)** en **Account Attributes (Atributos de cuenta)** en el panel. Si no tiene una VPC predeterminada en el panel, puede crear una VPC no predeterminada siguiendo los pasos que se indican a continuación.

**Para crear una VPC no predeterminada**

1. Abra la consola de Amazon VPC en https://console.aws.amazon.com/vpc/.

2. En la barra de navegación, seleccione una región para la VPC. Cada VPC corresponde a una región específica, así que deberá seleccionar la región en la que creó el par de claves.

3. En el panel de VPC, elija **Launch VPC Wizard (Lanzar el asistente de VPC)**.

4. En la página **Step 1: Select a VPC Configuration (Paso 1: Seleccionar una configuración de la VPC)**, asegúrese de que esté seleccionada la opción **VPC with a Single Public Subnet (VPC con una única subred pública)** y elija **Select (Seleccionar)**.

5. En la página **Step 2: VPC with a Single Public Subnet (Paso 2: VPC con una única subred pública)**, escriba un nombre fácil de recordar para la VPC en el campo **VPC name (Nombre de la VPC)**. Deje los valores predeterminados en las demás opciones de configuración y elija **Create VPC (Crear VPC)**. En la página de confirmación, elija **OK (Aceptar)**.

Para obtener más información sobre las VPC, consulte la [Guía del usuario de Amazon VPC](https://docs.aws.amazon.com/es_es/vpc/latest/userguide/what-is-amazon-vpc.html).

[Ver video](https://youtu.be/Myz7-Mi4sq0)

# [Creación de un grupo de seguridad](https://youtu.be/jjhJc1rmbSI)

Los grupos de seguridad actúan como firewall para las instancias asociadas al controlar el tráfico entrante y saliente en el ámbito de la instancia. Debe agregar reglas a un grupo de seguridad que le permita conectarse a la instancia desde su dirección IP mediante SSH. También se pueden añadir reglas que permitan HTTP de entrada y salida y acceso HTTPS desde cualquier lugar.

Recuerde que si pretende lanzar instancias en varias regiones, deberá crear un grupo de seguridad por región. Para obtener más información sobre las regiones, consulte [Regiones y zonas de disponibilidad](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/using-regions-availability-zones.html).

**Requisitos previos**

Necesitará la dirección IPv4 pública de su equipo local. El editor de grupos de seguridad en la consola de Amazon EC2 puede detectar la dirección IPv4 pública automáticamente. También puede buscar la frase "cuál es mi dirección IP" en un navegador de Internet o utilizar el siguiente servicio: [Check IP](http://checkip.amazonaws.com/). Si se conecta a través de un proveedor de Internet (ISP) o protegido por un firewall sin una dirección IP estática, deberá identificar el rango de direcciones IP utilizadas por los equipos cliente.

**Para crear un grupo de seguridad con los privilegios mínimos**

1. Abra la consola de Amazon EC2 en https://console.aws.amazon.com/ec2/.

**sugerencia**

También puede utilizar la consola de Amazon VPC para crear un grupo de seguridad. Sin embargo, las instrucciones de este procedimiento no coinciden con la consola de Amazon VPC. Por consiguiente, si ha cambiado a la consola de Amazon VPC en la sección anterior, vuelva a cambiar a la consola de Amazon EC2 y siga estas instrucciones, o bien siga las instrucciones de [Configuración de un grupo de seguridad para la VPC](https://docs.aws.amazon.com/es_es/vpc/latest/userguide/what-is-amazon-vpc.html) en la _Guía de introducción a Amazon VPC_.

2. En la barra de navegación, seleccione una región para el grupo de seguridad. Cada grupo de seguridad corresponde a una región específica, así que deberá seleccionar la región en la que creó el par de claves.
					
3. Elija **Security Groups** en el panel de navegación.

4. Elija **Create Security Group**.

5. Escriba un nombre y una descripción para el nuevo grupo de seguridad. Utilice un nombre fácil de recordar, como su nombre de usuario de IAM, seguido de _SG_ y del nombre de la región. Por ejemplo, _yo_SG_uswest2_.

6. En la lista **VPC**, seleccione la VPC. Si dispone de una VPC predeterminada, es la que se marca con un asterisco (*).

7. En la pestaña **Inbound (Entrada)**, cree las siguientes reglas (elija **Add Rule (Añadir regla)** para cada nueva regla) y, a continuación, elija **Create (Crear)**:

   * Seleccione **HTTP** en la lista **Type** y asegúrese de que **Source** está ajustado en **Anywhere** (0.0.0.0/0).

   * Seleccione **HTTPS** en la lista **Type** y asegúrese de que **Source** está ajustado en **Anywhere** (0.0.0.0/0).

   * Elija **SSH** en la lista **Type (Tipo)**. En el cuadro **Source (Origen)**, elija **My IP (Mi IP)** para rellenar automáticamente el campo con la dirección IPv4 pública de su equipo local. O bien, elija **Custom (Personalizada)** y especifique la dirección IPv4 pública de su equipo o su red en notación CIDR. Para especificar una dirección IP individual en notación CIDR, añada el sufijo de enrutamiento /32, por ejemplo, 203.0.113.25/32. Si su empresa asigna direcciones de un rango, especifíquelo; por ejemplo, 203.0.113.0/24.

**aviso**

Por motivos de seguridad, recomendamos que no permita el acceso SSH desde todas las direcciones IPv4 (0.0.0.0/0) a la instancia, excepto con fines de prueba y solamente durante un breve periodo de tiempo.

Para obtener más información, consulte [Grupos de seguridad de Amazon EC2 para las instancias de Linux](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/using-network-security.html).

[Ver video](https://youtu.be/jjhJc1rmbSI)

# [Lanzamiento de una instancia](https://youtu.be/-gR8uZXCcH8)

Puede lanzar una instancia de Linux mediante la Consola de administración de AWS, tal como se describe en el procedimiento siguiente. Este tutorial tiene por objetivo ayudarle a lanzar su primera instancia rápidamente, por lo que no cubre todas las opciones posibles. Para obtener más información sobre las opciones avanzadas, consulte [Lanzamiento de una instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/launching-instance.html).

**Para lanzar una instancia**

1. Abra la consola de Amazon EC2 en https://console.aws.amazon.com/ec2/.

2. En el panel de la consola, elija **Launch Instance**.

3. En la página **Elegir una imagen de máquina de Amazon (AMI)**, se muestra una lista de configuraciones básicas denominadas _imágenes de máquina de Amazon (AMI)_, que sirven como plantillas para la instancia. Seleccione una versión HVM de Ubuntu (Amazon Linux 2). Observe que estas AMI están marcadas como "Free tier eligible" (Apta para la capa gratuita).

4. En la página **Choose an Instance Type (Elegir un tipo de instancia)**, puede seleccionar la configuración de hardware de la instancia. Seleccione el tipo t2.micro, que es la opción predeterminada. Observe que este tipo de instancia es apta para la capa gratuita.

5. Elija **Review and Launch (Revisar y lanzar)** para dejar que el asistente rellene los demás valores de configuración automáticamente.

6. En la página **Review Instance Launch (Revisar lanzamiento de instancia)**, en **Security Groups (Grupos de seguridad)**, verá que el asistente ha creado y seleccionado un grupo de seguridad. Puede usar este grupo de seguridad o, como opción, puede seleccionar el grupo de seguridad que creó durante la configuración inicial con los siguientes pasos:

   a. Elija **Edit security groups**.

   b. En la página **Configure Security Group**, asegúrese de que **Select an existing security group** está seleccionado.

   c. Seleccione el grupo de seguridad en la lista de grupos de seguridad existentes y, a continuación, elija **Review and Launch (Revisar y lanzar)**.

7. En la página **Review Instance Launch**, elija **Launch**.

8. Cuando se le solicite un par de claves, seleccione **Choose an existing key pair (Elegir un par de claves existente)** y, a continuación, seleccione el par de claves que creó durante la configuración inicial.

Como opción, puede crear un nuevo par de claves. Seleccione **Create a new key pair (Crear un nuevo par de claves)**, escriba un nombre para el par de claves y elija **Download Key Pair (Descargar par de claves)**. Esta es la única oportunidad para guardar el archivo de clave privada, así que asegúrese de descargarlo. Guarde el archivo de clave privada en un lugar seguro. Deberá proporcionar el nombre de su par de claves al lanzar una instancia, y la clave privada correspondiente cada vez que se conecte a dicha instancia.

**aviso**

No seleccione la opción **Proceed without a key pair**. Si lanza la instancia sin un par de claves, no podrá conectarse a ella.

Cuando esté listo, seleccione la casilla de confirmación y después elija **Launch Instances**.

9. Verá una página de confirmación que indicará que la instancia se está lanzando. Elija **View Instances** para cerrar la página de confirmación y volver a la consola.

10. Puede ver el estado del lanzamiento en la pantalla **Instances (Instancias)**. La instancia tarda poco tiempo en lanzarse. Al lanzar una instancia, su estado inicial es pending. Una vez iniciada la instancia, el estado cambia a running y recibe un nombre de DNS público. (Si la columna **Public DNS (IPv4) (DNS público (IPv4))** está oculta, elija **Show/Hide Columns (Mostrar/ocultar columnas)** (el icono con forma de engranaje) en la esquina superior derecha de la página y, a continuación, seleccione **Public DNS (IPv4) (DNS público (IPv4))**).

11. Puede que transcurran unos minutos hasta que la instancia esté lista para conectarse a ella. Compruebe que la instancia haya superado las comprobaciones de estado; puede ver esta información en la columna **Status Checks**.

* [Ver video - Ubuntu 16.04 LTS](https://youtu.be/-gR8uZXCcH8)
* [Ver video - Ubuntu](https://youtu.be/uakD2P3wc0U)
* [Ver video - Amazon Linux 2](https://youtu.be/py4YCJy0HUw)

# Conexión con la instancia de Linux

Conéctese a las instancias de Linux que lanzó y transfiera archivos entre el equipo local y la instancia.

## Cliente SSH
[Conexión a la instancia de Linux mediante SSH](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)

Las siguientes instrucciones explican cómo conectarse a la instancia mediante un cliente SSH. Si aparece un error al intentar conectarse a la instancia, consulte [Solución de problemas con la conexión a la instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html).

Después de lanzar la instancia, puede conectarse a ella y usarla como si fuera un equipo.

**nota**

Una vez lanzada la instancia, pueden transcurrir unos minutos hasta que esté lista para conectarse. Compruebe que la instancia ha superado las comprobaciones de estado. Puede ver esta información en la columna **Status Checks** de la página **Instances**.

### [Requisitos previos](https://youtu.be/CWvCygThtOM)
Antes de conectarse a la instancia de Linux, se deben completar los siguientes requisitos previos:

* **Verifique los requisitos previos generales para conectarse a la instancia.** Para obtener más información, consulte [Requisitos previos generales para conexión a la instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/connection-prereqs.html).

* **Instale un cliente SSH en el equipo local.** Su equipo local muy probablemente tiene un cliente SSH instalado de forma predeterminada. Puede comprobar si tiene un cliente SSH escribiendo ssh en la línea de comandos. Si su equipo local no reconoce el comando, puede instalar un cliente SSH. Para obtener información sobre la instalación de un cliente SSH en Linux o macOS X, consulte http://www.openssh.com.

[Ver video](https://youtu.be/CWvCygThtOM)

### [Conexión a la instancia de Linux mediante un cliente SSH](https://youtu.be/85DWskVBhbM)

Para conectarse a la instancia de Linux mediante un cliente SSH, use el siguiente procedimiento. Si aparece un error al intentar conectarse a la instancia, consulte [Solución de problemas con la conexión a la instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html).

**Para conectarse a la instancia mediante SSH**

1. En una ventana de terminal, utilice el comando ssh para conectarse a la instancia. Especifique el archivo de clave privada (.pem), el nombre de usuario de la AMI y el nombre de DNS público de la instancia. Por ejemplo, si ha utilizado Ubuntu el nombre de usuario es `ubuntu`, o si es Amazon Linux 2 o la AMI de Amazon Linux, el nombre de usuario es `ec2-user`. Para obtener más información acerca de cómo buscar el nombre de usuario de una AMI y el nombre de DNS de una instancia, consulte [Obtenga información sobre su instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/connection-prereqs.html#connection-prereqs-get-info-about-instance).

       ssh -i /path/chicharrones-key-pairs-sa-east-1.pem ubuntu@ec2-54-233-65-80.sa-east-1.compute.amazonaws.com

Debería ver una respuesta como lo siguiente:

       The authenticity of host 'ec2-54-233-65-80.sa-east-1.compute.amazonaws.com (10.254.142.33)'` 
       can't be established.
       RSA key fingerprint is 1f:51:ae:28:bf:89:e9:d8:1f:25:5d:37:2d:7d:b8:ca:9f:f5:f1:6f.
       Are you sure you want to continue connecting (yes/no)?

2. (Solo IPv6) También puede conectarse a la instancia mediante su dirección IPv6. Especifique el comando ssh con la ruta al archivo de clave privada (.pem), el nombre de usuario adecuado y la dirección IPv6. Por ejemplo, si ha utilizado Ubuntu el nombre de usuario es `ubuntu`, si se utilizado Amazon Linux 2 o la AMI de Amazon Linux, el nombre de usuario es `ec2-user`.

       ssh -i /path/chicharrones-key-pairs-sa-east-1.pem ubuntu@2001:db8:1234:1a00:9691:9503:25ad:1761

3. (Opcional) Verifique que la huella digital en la alerta de seguridad coincide con la huella digital que obtuvo anteriormente en (Opcional) Obtenga la huella digital de la instancia. Si estas huellas digitales no coinciden, alguien podría intentar un ataque man-in-the-middle (MITM). Si coinciden, continúe con el siguiente paso.

4. Escriba yes. Debería ver una respuesta como lo siguiente:

       Warning: Permanently added 'ec2-54-233-65-80.sa-east-1.compute.amazonaws.com' (RSA)
       to the list of known hosts.

* [Ver video - Ubuntu 16.04 LTS](https://youtu.be/85DWskVBhbM)
* [Ver video - Ubuntu](https://youtu.be/3PzaD1x5P0E)
* [Ver video - Amazon Linux 2](https://youtu.be/UuPJnvcdPi8)