Un hecho contable será toda compra, venta o pago que realice una empresa. Estos hechos contables serán registrados mediante el **libro diario** y el **libro mayor**. De estos libros se podrán obtener **estados financieros**, **estados de resultado**, **balance**, **v. patrimonio**, **flujo efectivo** y **notas explicativas**.

### EERR
Para realizar un estado de resultado (EERR) se comenzará realizando un balance, utilizando una estructura de tabla con 8 columnas, en donde las columnas se nombrarán como:
- Cuenta (no se cuenta dentro de las 8 columnas)
- Débito
- Crédito
- Deudor
- Acreedor
- Activo
- Pasivo
- Pérdida
- Ganancia
Entre estas distintas columnas existirán algunas propiedades, tales como:
- Débito y crédito deben sumar lo mismo.
- Deudor y acreedor deben sumar lo mismo.
- Activo y pasivo deben sumar distinto.
- Pérdida y ganancia deben sumar distinto.
Luego de realizar el balance, el estado de resultado se obtendrá como:
```
EERR
--------------------------------
Venta
(-) costo de venta
--------------------------------
Márgen bruto
(-) Gastos asociados a la venta
--------------------------------
Valor antes de impuestos $
Impuesto a la renta
--------------------------------
Resultado $
```
### Balance clasificado
Activo corriente      Pasivo corriente
Casa/Bco/P. plazo
### Depreciación
En términos simples, la depreciación no es una salida de dinero en efectivo, sino la distribución sistemática del costo de una activo fijo a lo largo de su vida útil estimada. La depreciación servirá para repartir un gasto realizado en un producto a lo largo de su vida útil, considerando así su desgasto u obsolescencia, permitiendo así que los gastos se asocien correctamente a los ingresos que este producto ayuda a generar.
#### Principales métodos y fórmulas
Para el fenómeno de la depreciación tendremos distintos modelos matemáticos que nos ayudarán a calcular el desgate, en donde dependerá de cómo el activo pierde el valor.
##### Método de línea recta (el más común)
Se asume que el activo se desgasta de manera uniforme todos los años. es el estándar por defecto en la mayoría de los ejercicios académicos.
$$D=\frac{V_{0}-V_{r}}{n}$$
- $D:$ Gasto por depreciación anual.
- $V_{0}:$ Costo inicial o valor de adquisición del activo.
- $V_{r}:$ Valor residual (el valor de salvamento que tendrá el activo al final de su vida útil, por ejemplo, si vender el servidor por piezas)
- $n:$ Vida útil del activo en años.
##### Método de saldos decrecientes (Depreciación acelerada)
Se asume que el activo pierde más valor en sus primeros años (como ocurre al comprar un auto nuevo o tecnología de punta). Aquí se aplica una tasa fija sobre el valor en libros, el cual va disminuyendo año a año.
$$
\begin{align}
Tasa\,\,de\,\,Depreciación = \frac{1}{n}\cdot F\\
D_{t}=V_{t-1}\cdot Tasa\,\,de\,\,Depreciación
\end{align}
$$
- $F:$ Factor de aceleración (usualmente 2, conocido como doble saldo creciente).
- $D_{t}:$ Depreciación en el año $t$.
- $V_{t-1}:$ Valor en libros del activo al inicio del año (costo inicial menos la depreciación acumulada hasta ese momento).
- *nota*: En este método no se resta el valor residual al principio, pero la depreciación se detiene cuando el valor en libros alcanza el valor residual.
##### Método de unidades de producción
Asocia el desgaste no al tiempo, sino al uso real. Es ideal para maquinarias industriales.
$$
D_{t}=\frac{V_{0}-V_{r}}{P_{total}}\cdot P_{t}
$$
- $P_{total}:$ Producción total estimada durante toda la vida útil.
- $P_{t}:$ Unidades producidas en el periodo $t$.

Cuenta obligada: pasivo 