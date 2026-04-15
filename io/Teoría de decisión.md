### Introducción
La teoría de decisión es un enfoque el cual proporciona reglas y marcos claros para elegir la mejor alternativa entre varias opciones, buscando así maximizar los resultados bajos condiciones de riesgo o incertidumbre. Busca racionalizar el proceso de elección, definiendo problemas, identificando alternativas y evaluando consecuencias para empresas e individuos.
### Conceptos
#### Cursos de acción
Serán las alternativas que podemos escoger. $$A=\{a_0,a_1,...,a_n\}$$
##### Ejemplo
Si se tienen los distintos medios de transporte asociados a un tiempo de viaje:

|                  | Metro | Bicicleta | Taxi | Uber |
| ---------------- | ----- | --------- | ---- | ---- |
| **Costo ($)**    | 800   | 0         | 1500 | 1000 |
| **Tiempo (min)** | 30    | 150       | 15   | 20   |
**¿Cuáles serían los cursos de acción?**
Los cursos de acción estarán definidos por:$$A=\{Metro,Bicicleta, Taxi, Uber\}$$
#### Estados de la naturaleza
Son los eventos que influyen en el resultado de nuestra decisión.$$S=\{s_0,s_1,...,s_n\}$$Los estados de la naturaleza son **incontrolables**
#### Resultado
Es la ganancia o pérdida total $r_{ij}$ relacionada a una acción $a_i$ bajo el efecto del estado de la naturaleza $s_j$. Este puede ser representado en una **matriz de ganancias o pérdidas.**
![[Pasted image 20260306153817.png]]
#### Modelo de decisión
Un modelo de decisión incluirá:
- Objetivo
- Cursos de acción
- Estados de la naturaleza
- Matriz de ganancias o pérdidas
#### Acciones dominadas
Una acción $a_i$ está dominada por una acción $a_j$ cuando en ningún estado de la naturaleza, la ganancia obtenida en $a_i$ sea mejor que $a_j$ y exista al menos un estado de la naturaleza donde $a_j$ obtenga mayor ganancia.
### Toma de decisiones
Al momento de tomar una decisión, podemos enfrentarnos a diferentes escenario según la información que se tiene sobre los estados de la naturaleza. Estos pueden ser:
#### Certeza
Una decisión se dirá que fue tomada con **certeza** cuando se tiene la seguridad de qué estado de la naturaleza va a ocurrir en el futuro. Este caso se considera como el **caso ideal**, el cual implica que podemos decidir por aquella acción que maximiza nuestras ganancias o minimiza las pérdidas.
##### Ejemplos
- Si supiéramos la cantidad de diarios que vamos a vender, elegimos comprar la cantidad que tenga la mayor ganancia.
- Si supiéramos qué transporte va a presentar problemas, escogemos aquel que no los tendrá y minimice los costos o tiempos de viaje.
#### Incertidumbre
Se dirá que una decisión sufre incertidumbre cuando no se tiene información sobre la ocurrencia de los estaos de la naturaleza. Para estos casos se decidirá bajo algún criterio del decisor (persona que toma las decisiones).
##### Ejemplos
- Podríamos pensar que siempre vamos a vender la menor cantidad de diarios posibles y tomar una decisión sobre eso.
- Podríamos pensar que no van a existir problemas de transporte y escoger el transporte más adecuado.
Existirán cuatro criterios para tomar una decisión.
##### Criterio de Laplace
Como no sabemos con qué probabilidad suceder+an los estados de la naturaleza, se consideran todos los eventos equiprobables. La decisión a tomar será aquella que proporcione un mejor *Valor Esperado* (o esperanza).$$E[a_{i}] = \frac{1}{M}\cdot\sum\limits_{j=1}^M{r_{ij}}$$
##### Criterio Pesimista o Conservador
El decisor piensa/imagina que siempre ocurrirá el estado de la naturaleza con peor resultado posible. A partir de los peores *resultados* posibles (para cada decisión), selecciona la **mejor opción** posible. $$E[a_{i}]=min_{a\le j \le M}(r_{ij})$$Luego, elegimos $max_{1 \le i \le N}\{E[a_{i}]\}$. Este criterio también es conocido como MaxiMin.
##### Criterio Optimista
El decisor piensa/imagina que siempre ocurrirá el estado de la naturaleza  con mejor resultado posible. A partir de los mejores *resultados* posibles (para cada decisión), selecciona la mejor opción posible. $$E[a_{i}] = max_{1 \le j \le M}(r_{ij})$$Luego, elegimos $max_{1 \le i \le N}\{E[a_{i}]\}$. Este criterio también es conocido como Maximax.
##### Costo de oportunidad
El costo de oportunidad será lo que dejo de ganar por haber tomado una decisión diferente (o lo que pago extra). Es la diferencia obtenida entre el resultado real obtenido y el resultado que se hubiese obtenido al escoger otro curso de acción. Por cada estado de la naturaleza $s_{j}$, se busca aquella acción $a_{m}$ que **optimice** el objetivo, en este caso le llamaremos $r_{mj}$. Suponiendo que el decisor escogió la acción $i$, el costo de oportunidad es:$$CO_{ij}=r_{mj}-r_{ij}$$Este modelo intenta **minimizar el arrepentimiento**, es decir, **elegir aquella opción que minimiza las pérdidas de entre las máximas que podrían ocurrir.**
#### Riesgo
Corresponde al valor de saber qué estado de la naturaleza ocurrirá con 100% de certeza
### Árboles de decisión