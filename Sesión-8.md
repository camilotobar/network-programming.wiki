# Constructores
Para crear un ServerSocket, se necesita el número del puerto, la longitud de la cola y la dirección específica.

Métodos de Instancia:
Accept()
Close()
GetInetAddress()
GetLocalPort()

Componente de Servidor que debe:
* **a.** Establecer un ServerSocket asociado al puerto por el cual va a atender.
* **b.** Utilizar el método accept() para escuchar las solicitudes del cliente y con él crear un socket asociado.
* **c.** Crear los flujos I/O que actuarán como canal de comunicaciones.

Componente de cliente que debe:
* **a.** Crear un socket asociado al servidor y al puerto donde se encuentra el servicio requerido
* **b.** Crear los flujos I/O que actuarán como canal de comunicaciones del lado del cliente.
* **c.** Enviar al servidor los datos que necesite para procesar su solicitud.
* **d.** Recibir la respuesta del servidor.

# Medios de transmisión
* Medios de transmisión guiados: Como cable de cobre y fibra óptica.
* Medios de transmisión inalámbricos: Como radio terrestre.
* Medios de transmisión satélites.

## Medios de transmisión guiados
### Medios magnéticos
Se almacenan en cintas o medios removibles (Ej DVD), se transportan físicamente y se leen. La ventaja radica en su eficiencia en aplicaciones en las que el ancho de banda o el costo por bit transportado es factor clave.

### Par Trenzado
Consta de dos cables de cobre aislados, se encuentran trenzados de forma helicoidal, como una molécula de ADN, aquellos se pueden usar para transmitir la información analógica o digital. Su ancho de banda depende del grosor del cable y de la distancia que cubre.

Una aplicación común es el sistema telefónico, donde se conectan a una central municipal telefónica.

**Tipos de enlaces:** Full-Duplex (Ambas direcciones), Half-Duplex (No ambas direcciones a la vez) y Simplex (Un sólo sentido).

**UTP:** Par Trenzado sin Blindaje, que están constituidos tan sólo de alambres y aislantes. El blindaje reduce la susceptibilidad a interferencias externas  con las especificaciones más exigentes de rendimiento.

### Cable Coaxial
Tiene **mejor blindaje y mayor ancho de banda** que los UTP, por lo que puede abarcar mayores distancias a velocidades más altas. 

Hay dos tipos de cable coaxial que se utilizan ampliamente: **50 ohms** es uno de ellos y se utiliza por lo general cuando se tiene pensado emplear una transmisión digital desde el inicio; **75 ohms** y se utiliza para la transmisión analógica y la televisión por cable.