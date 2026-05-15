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
![[Pasted image 20260415224234.png]]
###### Cable
La tecnología del cable utiliza la infraestructura de la empresa de televisión por cable. Esta tecnología consta de un módem por cable en el hogar y un sistema de terminación de modelo de cables (CMTS) en el extremo de cabecera del cable.

Es un medio de transmisión compartido, en el cual por cada nodo de fibra se tendrán entre 500 a 5000 hogares. Utiliza fibra coaxial híbrida (HFC), es decir, utiliza fibra y cable coaxial. Mediante el cable se transmiten datos y TV utilizando diferentes frecuencias para cada una de estas (necesitaremos coordinar el acceso y evitar colisiones).

Se tendrán velocidades de bajada de $30$*Mbps*, mientras que se tendrán $2$*Mbps* de velocidad de subida, convirtiendo a este método de conexión en un método de velocidad **asimétrica**.
![[Pasted image 20260415224248.png]]
###### FTTH
Fiber to the Home proporcionará una ruta de fibra desde la oficina central hasta el hogar. Su característica principal será que proporciona una ruta de fibra óptica ininterrumpida.

Para que este método de transmisión funcione se necesitarán:
- **OLT (Optical Line Terminator)**: Se ubica en la oficina central del ISP. Es el equipo que envía la señal hacia los barrios.
- **ONT (Optical Network Terminator)**: Se ubica en el hogar. Es el dispositivo que recibe los pulsos de luz y los traduce en señales eléctricas que los equipos puedan entender.
- **Optical Splitter**: Es un componente pasivo que permite "dividir" una sola fibra que viene de la central para servir a múltiples hogares (típicamente menos de 100).

Se manejaran velocidad potenciales de **Gigabits por segundo.**
![[Pasted image 20260415224722.png]]
###### Ethernet
Esta tecnología es la dominante para redes cableadas en entornos locales. Se utiliza ampliamente tanto en hogares como en empresas.

Esta tecnología utiliza cables de cobre de par trenzado para conectar lo dispositivos a un router o switch. Se caracteriza por ser generalmente simétrico, en donde los usuarios al conectarse suelen manejar $100$*Mbps*, mientras que los servidores podrán alcanzar entre $1$ y $10$*Gbps*.
![[Pasted image 20260415230343.png]]
###### Wireless LAN (WLAN /WiFi)
Permite la conexión inalámbrica dentro de un área geográfica muy limitada. Este tipo de conexiones se basa en la tecnología IEEE 802.11. Como ya se menciono, su alcance estará distribuido en un radio de pocas decenas de metros desde el punto de acceso.

Manejará velocidades de hasta $54$*Mbps* y será el principal componente de las redes domésticas inalámbricas.
![[Pasted image 20260415230329.png]]
###### Wide-Area Wireless Access (Acceso Celular)
A diferencia del WiFi, esta tecnología está diseñada para la movilidad en áreas extensas. Las tecnologías derivadas de este método de conexión incluyen 3G, 4G y LTE (Long Term Evolution).

Se utilizará la infraestructura de la red de telefonía celular existente para proporcionar datos, por lo que el alcance que puede tener esta tecnología se extiende a varias decenas de kilómetros de la estación base. 

Manejará velocidad entre $1$ y $10$*Mbps* e involucrará tecnologías complejas como el *RAN Network* y el *Evolved Packet Core* para su funcionamiento.
![[Pasted image 20260415230359.png]]
#### Network Core
Este otro conjunto, a diferencia del anterior, hará referencia a los componentes que interconectan los network edge.