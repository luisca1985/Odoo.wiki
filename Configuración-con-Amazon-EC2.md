Si ya se ha inscrito en Amazon Web Services (AWS), puede comenzar a utilizar Amazon EC2 de inmediato. Puede abrir la consola de Amazon EC2, elegir **Launch Instance (Lanzar instancia)** y seguir los pasos del asistente de lanzamiento para lanzar la primera instancia.

Si todavía no se ha inscrito en AWS, o si necesita asistencia para lanzar la primera instancia, realice las siguientes tareas para prepararse para utilizar Amazon EC2:

Inscripción en AWS

Creación de un usuario de IAM

Creación de un par de claves

Crear una nube virtual privada (VPC)

Creación de un grupo de seguridad

# Inscripción en AWS

[Ver video](http://youtu.be/iUyZxiTv8hM)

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