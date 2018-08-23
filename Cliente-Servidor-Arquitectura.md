# Arquitectura Cliente/Servidor
Modelo de arquitectura en la cual las diferentes ejecuciones se reparten entre **servidores** y los que necesitan estos recursos llamados **clientes**. 

Esta arquitectura permite separar a los demandantes de recursos con los proveedores de estos, ayudando a **centralizar la lógica del negocio y diferentes ámbitos de la capa del sistema**, como la autenticación y el manejo de los datos sensibles, en una sóla aplicación en ejecución.

**Más precisión** en la división de responsabilidades y **menos dependencia** en cada módulo.

**Cliente**: Nodo de red que realiza peticiones al servidor, solicitando información específica de acuerdo a unos parámetros dados en los diferentes request.

**Servidor**: Nodo de red que está disponible para escuchar las diferentes solicitudes de clientes, autenticando la validez de la conexión y entregando una respuesta a cada request dependiendo de los parámetros entregados.

![](http://prescom.cl/images/Arquitectura_ClienteServidor4.png)

## Sockets
Los sockets son conectores de red que permite intercambiar cualquier flujo de datos de manera íntegra entre diversos nodos de la red, generalmente fiable y ordenadamente.

## Puertos
Los puertos de red, son interfaces de tipo físicas o lógicas a través de la cuales se pueden enviar y recibir los diferentes tipos de datos entre los nodos de una conexión a red.

![](http://2.bp.blogspot.com/-Hx6dwtBYaI8/Vp7dPlpVQOI/AAAAAAAAClg/Gg8aMV0eeYw/s1600/09%2BSockets%2By%2Bpuertos.png)

_Recursos gráficos de: http://2.bp.blogspot.com/-Hx6dwtBYaI8, http://prescom.cl_