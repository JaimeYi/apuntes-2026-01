## Principios de las aplicaciones en la red
### Creando una red aplicación
Los software se ejecutan en múltiples end-system, para esto se necesita:
- Un lenguaje de programación como C, Java, Python, Go, etc.
- La capacidad de conectarse a través de la red.
- No es necesario implementar software en dispositivos del network-core.
### Arquitectura Cliente-Servidor
#### Servidores
- Siempre está como host.
- Posee una dirección IP permanente.
- Comúnmente está en centro de datos para permitir que escale.
#### Clientes
- Se comunican con el servidor.
- Puede comunicarse con el servidor por medio de un tercero.
- Puede tener una IP dinámica.
### Arquitectura P2P
No necesita tener un *servidor* que este siempre activo. Los end-system se pueden conectar directamente entre sí de forma arbitraria, comúnmente los compañeros de la red solicitan el servicio de otros.
- **Self-scalability:** nuevos miembros traen nuevos recursos pero también demandas de servicio.
Los pares pueden estar conectados intermitentemente y cambiar su dirección IP.
- Esto implica una mayor dificultad en la gestión de la red.
### Comunicación de procesos
#### Proceso
programa que se ejecuta dentro de un host.
- Si ambos están dentro del mismo host, los dos procesos podrán comunicarse usando la comunicación inter-proceso definida por el sistema operativo.
- Si no están dentro del mismo host, estos procesos deberán comunicarse mediante un intercambio de mensajes.
- **Proceso cliente:** Proceso que inicia comunicación.
- **Proceso Servidor:** Proceso que espera ser contactado.
## La Web y HTTP
## Correo Electrónico
## DNS, El directorio de Internet 
## Aplicaciones P2P