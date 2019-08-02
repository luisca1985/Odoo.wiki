Si ya se ha inscrito en Amazon Web Services (AWS), puede comenzar a utilizar Amazon EC2 de inmediato. Puede abrir la consola de Amazon EC2, elegir **Launch Instance (Lanzar instancia)** y seguir los pasos del asistente de lanzamiento para lanzar la primera instancia.

Si todavía no se ha inscrito en AWS, o si necesita asistencia para lanzar la primera instancia, realice las siguientes tareas para prepararse para utilizar Amazon EC2:

1. [Inscripción en AWS](https://github.com/luisca1985/Odoo/wiki/Configuraci%C3%B3n-con-Amazon-EC2#inscripci%C3%B3n-en-aws)
2. [Creación de un usuario de IAM](https://github.com/luisca1985/Odoo/wiki/Configuraci%C3%B3n-con-Amazon-EC2#creaci%C3%B3n-de-un-usuario-de-iam)
3. Creación de un par de claves
4. Crear una nube virtual privada (VPC)
5. Creación de un grupo de seguridad

# Inscripción en AWS

Al inscribirse en Amazon Web Services (AWS), su cuenta de AWS se inscribe automáticamente en todos los servicios de AWS, incluido Amazon EC2. Solo se le cobrará por los servicios que utilice.

Con Amazon EC2 paga únicamente por lo que usa. Si es cliente nuevo de AWS, puede comenzar con Amazon EC2 de forma gratuita. Para obtener más información, consulte [Capa gratuita de AWS](https://aws.amazon.com/es/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc).

Si ya dispone de una cuenta de AWS, pase a la siguiente tarea. Si no dispone de una cuenta de AWS, utilice el siguiente procedimiento para crear una.

**Para crear una cuenta de AWS**

Abra https://portal.aws.amazon.com/billing/signup.

Siga las instrucciones en línea.

Parte del procedimiento de inscripción consiste en recibir una llamada telefónica e indicar un código de verificación en el teclado del teléfono.

Anote su número de cuenta de AWS porque lo necesitará en la siguiente tarea.

[Ver video](http://youtu.be/iUyZxiTv8hM)

# Creación de un usuario de IAM

Cuando obtenga acceso a los servicios de AWS, como Amazon EC2, debe proporcionar las credenciales para que estos puedan determinar si tiene permiso de acceso a sus recursos. La consola requiere que especifique la contraseña. Puede crear claves de acceso para su cuenta de AWS para tener acceso a la interfaz de línea de comandos o API. No obstante, no recomendamos que tenga acceso a AWS con las credenciales de su cuenta de AWS; es mejor que utilice AWS Identity and Access Management (IAM) en su lugar. Cree un usuario de IAM y añádalo a un grupo de IAM con permisos administrativos, o conceda al usuario permisos administrativos. A continuación, puede tener acceso a AWS mediante una dirección URL especial y las credenciales del usuario de IAM.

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

8. Elija **Create group (Crear grupo)*.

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

`https://your_aws_account_id.signin.aws.amazon.com/console/`

Especifique el nombre de usuario de IAM (no su dirección de correo electrónico) y la contraseña que acaba de crear. Cuando haya iniciado sesión, en la barra de navegación se mostrará "_su_nombre_de_usuario @ su_id_de_cuenta_de_aws_".

Si no desea que la dirección URL de la página de inicio de sesión contenga el ID de su cuenta de AWS, puede crear un alias de cuenta. En la consola de IAM, elija **Dashboard (Panel)** en el panel de navegación. En el panel, elija **Customize (Personalizar)** y especifique un alias, como el nombre de su empresa. Para iniciar sesión después de crear un alias de cuenta, use la siguiente dirección URL:

`https://your_account_alias.signin.aws.amazon.com/console/`

Para verificar el enlace de inicio de sesión de los usuarios de IAM de su cuenta, abra la consola de y compruebe **el enlace de inicio de sesión de los usuarios de IAM** en el panel.

Para obtener más información acerca de IAM, consulte [IAM y Amazon EC2](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/UsingIAM.html#intro-to-iam).

# Creación de un par de claves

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

Su navegador descargará el archivo de clave privada automáticamente. El nombre de archivo base es el nombre que especificó como nombre del par de claves, y la extensión del archivo es .pem. Guarde el archivo de clave privada en un lugar seguro.

importante

Esta es la única oportunidad para guardar el archivo de clave privada. Deberá proporcionar el nombre de su par de claves al lanzar una instancia, y la clave privada correspondiente cada vez que se conecte a dicha instancia.

Si va a usar un cliente SSH en un equipo Mac o Linux para conectarse a su instancia de Linux, utilice el comando a continuación para establecer los permisos de su archivo de clave privada de manera que solo usted pueda leerlo.

chmod 400 your_user_name-key-pair-region_name.pem
Si no configura estos permisos, no podrá conectarse a la instancia con este par de claves. Para obtener más información, consulte Error: Unprotected Private Key File.

Para obtener más información, consulte Pares de claves de Amazon EC2.

Para conectarse a la instancia mediante el par de claves

Para conectarse a la instancia de Linux desde un equipo que ejecute Mac o Linux, especificará el archivo .pem a su cliente SSH con la opción -i y la ruta a su clave privada. Para conectarse a la instancia de Linux desde un equipo que ejecute Windows, puede utilizar MindTerm o PuTTY. Si pretende utilizar PuTTY, deberá instalarlo y utilizar el siguiente procedimiento para convertir el archivo .pem a un archivo .ppk.

Para prepararse para conectarse a una instancia de Linux desde Windows mediante PuTTY (paso opcional)

Descargue PuTTY desde http://www.chiark.greenend.org.uk/~sgtatham/putty/ e instálelo. Asegúrese de instalar el conjunto completo.

Inicie PuTTYgen (por ejemplo, desde el menú Inicio, elija Todos los programas > PuTTY > PuTTYgen).

En Type of key to generate (Tipo de clave a generar), elija RSA.


						Clave SSH-2 RSA en PuTTYgen
					
Elija Load (Cargar). De forma predeterminada, PuTTYgen muestra solo archivos con la extensión .ppk. Para localizar el archivo .pem, seleccione la opción de mostrar todos los tipos de archivo.


						Selección de todos los tipos de archivos
					
Seleccione el archivo de clave privada que creó en el procedimiento anterior y elija Open (Abrir). Elija OK (Aceptar) para descartar el cuadro de diálogo de confirmación.

Elija Save private key (Guardar clave privada). PuTTYgen mostrará una advertencia sobre guardar la clave sin contraseña. Elija Yes (Sí).

Especifique mismo el nombre de clave que utilizó para el par de claves. PuTTY añade automáticamente la extensión de archivo .ppk.

# Conexión con la instancia de Linux

Conéctese a las instancias de Linux que lanzó y transfiera archivos entre el equipo local y la instancia.

## Cliente SSH
[Conexión a la instancia de Linux mediante SSH](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)

Las siguientes instrucciones explican cómo conectarse a la instancia mediante un cliente SSH. Si aparece un error al intentar conectarse a la instancia, consulte [Solución de problemas con la conexión a la instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html).

Después de lanzar la instancia, puede conectarse a ella y usarla como si fuera un equipo.

**nota**

Una vez lanzada la instancia, pueden transcurrir unos minutos hasta que esté lista para conectarse. Compruebe que la instancia ha superado las comprobaciones de estado. Puede ver esta información en la columna **Status Checks** de la página **Instances**.

### Requisitos previos
Antes de conectarse a la instancia de Linux, se deben completar los siguientes requisitos previos:

* **Verifique los requisitos previos generales para conectarse a la instancia.** Para obtener más información, consulte [Requisitos previos generales para conexión a la instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/connection-prereqs.html).

* **Instale un cliente SSH en el equipo local.** Su equipo local muy probablemente tiene un cliente SSH instalado de forma predeterminada. Puede comprobar si tiene un cliente SSH escribiendo ssh en la línea de comandos. Si su equipo local no reconoce el comando, puede instalar un cliente SSH. Para obtener información sobre la instalación de un cliente SSH en Linux o macOS X, consulte http://www.openssh.com.

### Conexión a la instancia de Linux mediante un cliente SSH

Para conectarse a la instancia de Linux mediante un cliente SSH, use el siguiente procedimiento. Si aparece un error al intentar conectarse a la instancia, consulte [Solución de problemas con la conexión a la instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html).

**Para conectarse a la instancia mediante SSH**

1. En una ventana de terminal, utilice el comando ssh para conectarse a la instancia. Especifique el archivo de clave privada (.pem), el nombre de usuario de la AMI y el nombre de DNS público de la instancia. Por ejemplo, si ha utilizado Amazon Linux 2 o la AMI de Amazon Linux, el nombre de usuario es ec2-user. Para obtener más información acerca de cómo buscar el nombre de usuario de una AMI y el nombre de DNS de una instancia, consulte [Obtenga información sobre su instancia](https://docs.aws.amazon.com/es_es/AWSEC2/latest/UserGuide/connection-prereqs.html#connection-prereqs-get-info-about-instance).