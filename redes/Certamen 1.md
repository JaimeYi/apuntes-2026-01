### Capítulo 1
#### ¿Qué es Internet?
El internet es una red global que interconecta miles de millones de dispositivos computacionales a lo largo de todo el mundo. Cada dispositivo que sea un usuario final/inicial (Computadores, SmartPhones, Tablets, Tv, SmartWatch, IoT, etc.) serán conocido como **Host** o **End System**.
##### Componentes de Internet
Para poder armar la estructura de internet se tendrán que utilizar diversos componentes, los cuales serán descritos a continuación:
###### Enlaces de comunicación
Estos serán los puentes físicos que conectaran los end system con la infraestructura de internet, estos podrán variar en materiales de composición (fibra, cobre, radio, satélite, etc.) y en velocidad de transmisión, de lo último mencionado nacerá el concepto de **ancho de banda**.
###### Packet Switches
Los packet switches son elementos que se encargan de recibir trozos de datos (paquetes) y re-dirigirlos hacia su destino final. Un par de ejemplos de packet switches serán:
- **Routers:** Son los más complejos y operan principalmente en el núcleo de la red. Su función es conectar diferentes redes entre sí.
- **Link-layer switches:** Normalmente se encuentran en las redes de acceso y conectan dispositivos dentro de una misma red local.
###### Ruta o Path
Esto hará referencia a la secuencia de enlaces de comunicación y packet switches que permitirán el envío de datos al sistema final de recepción.
###### Internet
Será la red de redes, esto dado que es una red inter-conectada de proveedores de servicio de internet (ISP).
###### Protocolos
En el internet existirán los protocolos, los cuales controlarán el envío y la recepción de información. Ejemplos de estos son: TCP, IP, HTTP, 802.11, etc.
#### Network Edge & Network Core
La estructura de internet podrá ser separada en dos grandes grupos, siendo estos el **Network Edge** y el **Network Core**.
#### Network Edge
Este conjunto hará referencia a los "extremos" de esta gran red de redes, estará compuesta principalmente por:
##### Host
Los host, o también denominados como End-System se dividirán (a veces) en clientes y servidor. La mayoria de los servidores residen en Data Centers.
##### Redes de acceso y medios físicos
Estas serán las redes que conectan físicamente un sistema final al primer Router que se encuentre. De manera local (Home Access) se tendrán distintos métodos para conectarse a la red.
###### DSL
La Digital Suscriber Line utilizará la infraestructura de la compañía telefónica local, el módem traduce los datos digitales a tonos de alta frecuencia. Este método de conexión tendrá una velocidad de subida de $2.5$*Mbps* y una velocidad de bajada de $24$*Mbps*, lo cual lo convierte en un método con velocidad **asimétrica**.

Esta tecnología se utiliza principalmente para distancias cortas entre el hogar y la oficina central. En cada central existirá un DSLAM (Multiplexor de acceso a DSL) el cual será el encargado de conectar miles de hogares.
#### Network Core
Este otro conjunto, a diferencia del anterior, hará referencia a los componentes que interconectan los network edge.