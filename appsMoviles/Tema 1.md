## ¿Qué es una aplicación móvil?
Es un software que está diseñado para ser ejecutado en smartphones, tablets y otros dispositivos móviles. Este software es distribuido y se encuentra disponible mediante plataformas de distribución (Google Play Store, App Store, etc.) en donde se puede obtener de manera gratuita o en algunos casos con un pago. Una aplicación móvil tiene diversos objetivos (comunicación, entretenimiento, productividad, etc.) y puede contener compras dentro de la aplicación misma.
## Características
Las aplicaciones móviles se encuentran optimizadas para ser utilizadas en pantallas táctiles o hardware específico, se enfoque se centra en tener una interfaz sencilla y accesible, con énfasis en la experiencia de usuario. Pueden hacer uso de hardware del dispositivo (GPS, cámara, etc.), y la mayoria de estas aplicaciones requiere una conectividad a internet.
## Tipos de aplicaciones móviles
### Nativas
Desarrolladas para un sistema operativo específico, como iOS(con Swift) o Android (Con Java/Kotlin).
#### Características
- Soporte nativo para el sistema operativo.
- Acceso offline.
- Acceso a las funciones del dispositivo.
- Gran experiencia de usuario.
- Óptima seguridad.
#### Ventajas 
- Fácil instalación y actualización.
- Fácil inicio.
- Mejor rendimiento.
### Desventajas 
- Ocupa espacio de almacenamiento.
- Actualizaciones frecuentes.
### Web
No se instalan, se ejecutan en un navegador (desarrolladas con ASP .NET Core, PHP, etc.)
#### Características
- Compatibilidad entre plataformas.
- Fácil mantención y actualizaciones.
- Escalables
- Interfaz de usuario simple.
- Acceso limitado a funciones del dispositivo.
#### Ventajas
- Funciona con multiples sistemas operativos y dispositivos.
- Fácil de mantener.
- No hay limitaciones de almacenamientos.
### Desventajas
- Depende de internet o de conectividad a una red.
- Altos costos de administración.
### Híbridas
Mezclan características de aplicaciones nativas con aplicaciones web (desarrolladas con Flutter, React Native o Ionic).
#### Características
- Rendimiento similar al de una aplicación nativa.
- Compatibilidad entre plataformas.
- Escalabilidad.
- Acceso a funciones del dispositivo.
- Fácil mantención.
#### Ventajas
- Fácil de mantener al disponer una única fuente de código.
- Bajos costos de desarrollo.
- Desarrollo más rápido.
#### Desventajas
- Menor flexibilidad en personalización de elementos.
- Depuración compleja.
### Progressive Web (PWA)
Aplicaciones web que funcionan muy parecidas a las nativas (desarrolladas con WebAssembly)
#### Características
- Diseño responsivo.
- Experiencia similar al de una aplicación nativa.
- Rápida velocidad de carga.
- Notificaciones Push.
- Accesibles a través de URL.
#### Ventajas
- No se requiere software adicional para usar la aplicación.
- Rápido desarrollo.
- Fácilmente adaptable a dispositivos con navegadores.
#### Desventajas
- Alto consumo de batería.
## Modelos de monetización
### Pago único
- Pago único para descargar la aplicación.
- Acceso a todas las funciones sin pagos adicionales.
#### Ventajas
- Ingreso inmediato por cada compra.
- Modelo transparente  sin publicidad o suscripciones.
#### Desventajas
- Algunos usuarios podrían optar por alternativas gratuitas.
- No garantiza ingresos a largo plazo.
### Freemium
- Aplicación gratuita.
- Ofrece funcionalidades avanzadas a cambio de un pago único o recurrente.
#### Ventajas
- Fácil de atraer usuarios.
- Los usuarios pueden pagar por mejoras.
- Posibles ingresos constantes (sin depender de Ads)
#### Desventajas
- Muchos usuarios solo usan la versión gratuita.
- Se debe generar una estrategia que equilibre la utilidad de la versión gratis con el incentivo de compra.
### Suscripción
- Los usuarios pagan un monto fijo mensual o anualmente para acceder a las funciones de la aplicación o contenido premium.
#### Ventajas
- Genera ingresos recurrentes y predecibles.
- Usuarios fidelizados seguirán pagando.
- Adecuado para aplicaciones con contenido en constante evolución.
#### Desventajas
- Requiere mantener el valor de la suscripción con contenido nuevo.
- Los usuarios podrían no querer pagar mes a mes o anualmente.
### Ads (publicidad)
- Aplicación gratuita con anuncios para generar ingresos.
- Los anunciantes pagan por impresiones (CPM), click (CPC) o acción realizada (CPA).
#### Tipos de anuncios
- **Banners:** fijos en la pantalla.
- **Intersticiales:** pantalla completa entre acciones (p.ej. cambio de nivel en juegos)
- **Recompensadas:** los usuarios ganan algo a cambio de ver anuncios (monedas en juegos u otros)
#### Ventajas
- Atrae muchos usuarios al ser gratuita.
- No requiere que los usuarios gasten dinero directamente.
#### Desventajas
- Los anuncios pueden reducir la experiencia de usuario.
- Se requiere una base grande de usuarios para generar ingresos significativos.
### Compras dentro de la aplicación
- Se permiten compras opcionales dentro de la aplicación, como mejoras, contenido exclusivo o artículos digitales.
#### Tipos de compras
- Bienes virtuales.
- Contenido desbloqueable.
- Mejoras temporales.
#### Ventajas 
- Potencial de ingresos altos si el modelo es atractivo.
- Compatible con otros modelos (Ads o suscripción).
#### Desventajas
- Si no se equilibra bien, los usuarios pueden sentirse obligados a pagar para seguir avanzando (pay-to-win).
- Si las compras son agresivas o excesivas, pueden generar rechazo.
### Modelo híbrido
- Combinación de estrategias.
- YouTube: Ads y suscripción (para eliminar Ads).
- Fortnite: compras dentro de la aplicación y suscripción mensual.
#### Ventajas
- Diversificación en las fuentes de ingreso.
- Adaptable a distintos tipos de usuarios.
#### Desventajas
- Se debe implementar adecuadamente para no generar confusión o molestia en el usuario.
### ¿Cuál es la mejor opción?
- Depende del tipo de aplicación.
- Juegos y entretenimiento: freemium + compras dentro de la app + publicidad.
- Productividad: pago único o suscripción.
- Apps para generar contenido: suscripción o Ads.
## Desafíos en el desarrollo
### Compatibilidad de dispositivos
- Diferentes tamaños de pantalla, resoluciones, versiones de sistemas operativos y hardware.
**Fragmentación**
- Android: Distintas versiones del sistema operativo y fabricantes (Samsung, Xiaomi, Huawei, etc.)
- iOS: Diferencias entre iPhone y iPad en tamaño de pantalla y hardware.
**Soluciones**
- Diseño responsivo.
- Pruebas en múltiples dispositivos.
- Frameworks híbridos y multiplataforma.
- Compatibilidad hacia atrás.
### Rendimiento y consumo de recursos
- Aplicaciones rápidas y eficientes , cuidando el consumo de batería, almacenamiento o memoria.
**Causas comunes de bajo rendimiento**
- Carga lenta.
- Uso excesivo de CPU o RAM.
- Procesos en segundo plano que consumen batería.
**Soluciones**
- Optimización de código.
- Carga diferida.
- Compresión de imágenes y archivos.
- Uso eficiente de batería.
### UI/UX
- Usuarios podrían abandonar una aplicación con una experiencia poco intuitiva o complicada.
**Errores comunes**
- Interfaz desordenada o sobrecargada.
- Botones difíciles de presionar.
- Experiencia inconsistente entre dispositivos.
**Soluciones**
- Aplicar principios de diseño móvil.
- Realizar pruebas de facilidad de uso.
- Implementar diseño accesible.
### Seguridad y protección de datos
- Aplicaciones con datos personales, de pago y contraseñas.
**Riesgos comunes**
- Fuga de datos.
- Ataque de inyección SQL o XSS.
- Intercepción de datos en Wi-Fi públicas.
**Soluciones**
- Cifrado de datos.
- Autenticación multifactor (MFA)
- Actualizaciones regulares.
- Permisos controlados.
### Costos y tiempos de desarrollo
**Factores que afectan el costo y tiempo**
- Personalización y funcionalidades avanzadas.
- Desarrollo para Android y iOS simultáneamente.
- Mantenimiento y actualizaciones futuras.
**Soluciones**
- Frameworks híbridos y multiplataforma.
- Producto mínimo viable (MVP).
- Apoyarse en servicios de backend (API, Firebase, APNS)
### Retención y adquisición de usuarios
- Además de lograr que los usuarios descarguen la aplicación, hay que lograr que la usen constantemente.
**Motivos de abandono**
- Requiere demasiados permisos.
- Registro obligatorio.
- Modelo de monetización agresivo o excesivo.
**Soluciones**
- Registro intuitivo.
- Recordatorios no invasivos (Push Notifications)
- Gamificación.
### Publicación en tiendas de aplicaciones
- Cumplimiento de políticas de las tiendas.
**Motivos de rechazo**
- Uso indebido de datos.
- Violación de derechos de autor.
- Falta de contenido adecuado para todas las edades.
**Soluciones**
- Revisar las políticas de publicación de las tiendas.
- Probar en dispositivos reales.
- Responder rápidamente a rechazos.
### Mantenimiento en tiendas de aplicaciones
- Corrección de errores, optimización y agregar/modificar funcionalidades.
**Soluciones**
- Monitoreo constante.
- Actualizaciones periódicas.
- Análisis de métricas.