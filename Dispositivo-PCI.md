## Dispositivo PCI
El nombre PCI Express significa Peripheral Component Interconnect o Componente Periférico Interconexión en español. También puedes encontrártelo abreviado por sus siglas a PCI. Se trata de un bus, que en informática es como se le llama al conjunto de conexiones físicas que se utilizan para conectar componentes de hardware entre sí para que se comuniquen y asi conectar dispositivos periféricos directamente a la placa base.
Es importante saber cómo se modela un dispositivo PCI en Simics. Por ejemplo; el acceso a la configuración, la memoria y el espacio de E/S que se dirige a espacios de memoria individuales.
### Objetos necesarios para modelar un bus PCI:
1. Pci-bus
1. memory-space
1. El **sample_cmp0**, es el componente que envuelve el dispositivo PCI de muestra.
1. Configuración de espacio
1. Memory and I/O Spaces


## Configuration Space
Para configurar los accesos a el espacio de un dispositivo PCI se llena este espacio con el objeto pci-bus según la lista proporcionada por el atributo pci_devices. 
   ### Datos necesarios para la configuración de espacio:
       1. Base
       1. Objeto
       1. Fn
       1. Offset
       1. Length

## Memory and I/O Spaces
El software emitiría para mapear el espacio controlado por el registro de dirección base 0 del objeto **sample_cmp0.sample_dev** 