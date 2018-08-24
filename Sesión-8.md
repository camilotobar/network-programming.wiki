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

