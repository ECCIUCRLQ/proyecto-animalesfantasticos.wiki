Un driver es un software que funciona como intermediario y permite que el sistema operativo(SO) se comunique con los dispositivos.
Los sistemas operativos se componen de tres espacios:
     1. Espacio de usuario
     1. El kernel
     1. El espacio de hardware

Para la creación de los drivers nos interesa saber que es el kernel, este es el código funcional compilado del SO (es la base del SO), este provee seguridad y aislamiento a las aplicaciones de usuario que interactúan con el hardware.
como parte del kernel se tiene también el modulo, este es un documento de código que puede modificar el kernel en tiempo de ejecución.

Un driver se crea haciendo un syscall que hace llamadas a las aplicaciones de usuario y este a su vez va a hacer un device call y así conectarlo al dispositivo. 

### Character device
Este es el método para poder comunicarse con el driver
### ¿Como implementar un driver?
1. Importar librerías del kernel
1. Para la configuración inicial es necesario seguir la plantilla guiá
1. Listar los PCI devices
      * Ispci
1. Instalar diver
      * insmod
1. Listar driver
      * Ismod
1. Remover Driver
      * rmmod
