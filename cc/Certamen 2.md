## Sistema de ecuaciones lineales
Un sistema de ecuaciones surge de la necesidad de encontrar valores comunes que satisfagan múltiples restricciones lineales simultáneamente.
- **Geometría:** En $\mathbb{R}^3$, resolver un sistema de 3x3 equivale a encontrar el punto de intersección de tres planos en el espacio.
- **Forma matricial:** Para facilitar su manipulación computacional, escribimos el sistema como $A\vec{x}=\vec{b}$, donde:
	- $A:$ Matriz de coeficientes.
	- $x:$ Vector de incógnitas.
	- $b:$ Vector de términos independientes.
Para la resolución de sistemas de ecuaciones lineales tendremos distintos métodos.
### Eliminación Gaussiana
Este es el método directo por excelencia para resolver el sistema $Ax=b$. El objetivo es transformar la matriz original en una versión equivalente que sea trivial de resolver.
- **Matriz aumentada:** Se trabaja con la matriz que incluye los coeficientes y el vector de resultados: $[A|b]$.
- **Transformación:** Mediante operaciones elementales (multiplicar una fila por un escalar y sumarla a otra), se eliminan los valores por debajo de la diagonal principal. La matriz original se convierte en una matriz triangular superior.
- **Sustitución hacia atrás (*Back Substitution)*:** Una vez que la matriz es triangular superior, la última ecuación del sistema queda con una sola incógnita (por ejemplo, $-1\frac{1}{2}z=1$). Se despeja esa variable y se sustituye su valor en la ecuación de arriba, repitiendo el proceso hasta llegar a la primera variable.
### Factorización LU y Pivote Parcial
La factorización $LU$ es una evolución computacional de la eliminación Gaussiana. En lugar de procesar el vector $b$ al mismo tiempo que la matriz $A$, este método separa la matriz en dos componentes.
#### Descomposición
La matriz $A$ se expresa como el producto $A=LU$.
- **$L$ (Lower):** Matriz triangular inferior que almacena los multiplicadores usados en la eliminación (con 1s en la diagonal principal).
- **$U$ (Upper):** Matriz triangular superior resultante de la eliminación Gaussiana.
#### Resolución en dos pasos
Para resolver $Ax=b$, se reescribe como $LUx=b$.
1. Se resuelve $Ly=b$ para encontrar el vector temporal $y$ (mediante sustitución hacia adelante).
2. Se resuelve $Ux=y$ Para encontrar el vector final $x$ (mediante back substitution).
#### Pivoteo Parcial $PA=LU$
A veces, el elemento en la posición de pivote (en la diagonal) es muy cercano a cero, lo que arruinaría el cálculo. El pivoteo parcial compara los elementos de una columna y permuta las filas para color el elemento de mayor valor absoluto en la posición del pivote. Esto asegura que los elementos de la matriz $L$ nunca sean mayores que 1 en valor absoluto, estabilizando  el método. La matriz $P$ simplemente lleva el registro de estos intercambios de filas.
### Métodos iterativos
Los métodos de resolución iterativa para sistemas de ecuaciones lineales ($Ax=b$) surgen como una alternativa muy eficiente frente a los métodos directos (como Eliminación Gaussiana o la factorización LU).
#### ¿Por qué preferir métodos iterativos?
los métodos directos tienen un costo computacional cúbico ($\sim O(n^3)$), lo cual vuelve prohibitivo resolver sistemas con una cantidad de variables ($n$) gigantesca. En cambio, un método iterativo comienza con una estimación inicial ($x_{0}$) y mejora la aproximación paso a paso, teniendo un costo aproximado de $I\cdot n^2$ (donde $I$ es la cantidad de iteraciones). Si la cantidad de iteraciones es mucho menor a $n$, el método iterativo será drásticamente más rápido, y es aún más veloz si la matriz $A$ es dispersa (con muchos ceros), ya que el costo cae a $\sim O(n)$ por iteración.
Para comprender los métodos iterativos clásicos, **la matriz $A$ se descompone en tres partes:** $A = L+D+U$, donde $L$ es la parte triangular inferior estricta, $D$ es la matriz diagonal, y $U$ es la parte triangular superior estricta. A partir de esto, se derivan los siguientes métodos: 
##### Método de Jacobi
Este algoritmo re-ordena la ecuación dejando la matriz diagonal $D$ al lado izquierdo, ya que es una matriz muy fácil y rápida de invertir.
- **Fórmula:** $x_{n+1}=D^{-1}(b-(L+U)x_{n})$.
- Alternativamente, se puede interpretar utilizando el residuo de cada iteración ($r_{n}=b-Ax_{n}$), escribiéndose como iteración de punto fijo $x_{n+1}=x_{n}+D^{-1}r_{n}$.
- Básicamente, la matriz inversa $D^{-1}$ actúa ajustando el residuo para acercarse paso a paso a la solución.
##### Método de Newton en $R^{n}$
Debido que lamentablemente no todo es tan bonito en la vida, existirán casos en los cuales los sistemas de ecuaciones que busquemos resolver dejaran de ser lineales. Para cubrir estos casos podremos utilizar el método de Newton en $R^{n}$. 
Para este tipo de situaciones, el problema ahora se define como encontrar un vector $x$ tal que $F(x) =0$, donde $F$ es un vector de funciones. Utilizando la ecuación de circunferencia y la ecuación de la parábola, el nuevo problema se estructuraría así: 
$$
F(x)=
\begin{bmatrix}
f_1(x_{1}, x_{2}) \\ 
f_2(x_{1}, x_{2}) 
\end{bmatrix}
=
\begin{bmatrix}
x_{1}^{2}+x_{2}^{2}-1 \\ 
x_2-x_1^2
\end{bmatrix}
 =
 \begin{bmatrix}
 0 \\ 0
 \end{bmatrix}
 $$Para que el método "vea" la pendiente de estas curvas multidimensionales, utilizamos la **Matriz Jacobiana (J)**. La Jacobiana agrupa todas las derivadas parciales de primer orden del sistema: 
 $$
 J(x)=
 \begin{bmatrix}
 \frac{\partial f_{1}}{\partial x_{1}}  &  \frac{\partial f_{1}}{\partial x_{2}} \\ 
 \frac{\partial f_{2}}{\partial x_{1}} &  \frac{\partial f_{2}}{\partial x_{2}}
 \end{bmatrix}
 =
 \begin{bmatrix}
 2x_{1}  & 2x_{2} \\ -2x_1 & 1
 \end{bmatrix}
 $$La fórmula teórica de actualización iterativa es idéntica a la de una variable, pero matricial:
 $$
 x_{k+1}=x_{k}-J^{-1}(x_{k})F(x_{k})
$$
Sin embargo, **en la práctica computacional nunca se calcula explícitamente la matriz inversa $J^{-1}$**, ya que es una operación ineficiente y costosa. En su lugar, el algoritmo correcto transforma la iteración en la resolución de un sistema de ecuaciones lineales estándar en cada paso.
El algoritmo computacional opera así:
1. Partimos de una estimación inicial matricial $x_{0}$.
2. En cada iteración $i$, se evalúa el vector $F(x_{i})$ y la matriz Jacobiana $J(x_{i})$.
3. **Se resuelve el sistema de ecuaciones lineales:** $J(x_{i})w = -F(x_{i})$ para encontrar el vector de paso $w$. Esto se puede resolver usando cualquiera de los métodos conocidos (como factorización LU o iterativos).
4. **Se actualiza la estimación:** $x_{i+1}=x_{i}+ w$.
## Interpolación Polinomial
### ¿Qué es la interpolación polinomial?
Dada una serie de puntos o "nodos" conocidos $(x_{1},y_{1}), (x_{2},y_{2}),...,(x_{n}, y_{n})$, la interpolación polinomial consiste en encontrar una función $P(x)$ (un polinomio) que pase **exactamente** por cada uno de esos puntos. Matemáticamente, esto significa que $P(x)=y_{i}$ para todo $i$. Sirve para predecir valores intermedios, reconstruir señales o aproximar funciones matemáticas costosas.

Existen distintas formas de construir este mismo polinomio, cada una con sus ventajas y problemas en el computador
### Métodos de Construcción
#### Matriz de Vandermonde (el enfoque algebraico)
Este método plantea el problema directamente como un sistema de ecuaciones lineales $Ax=b$. Asumimos un polinomio de grado $n-1: P(x)=a_{0}+a_{1}x+a_{2}x^{2}+...+a_{n-1}x^{n-1}$. Al evaluar cada punto conocido en este polinomio, se forma la **Matriz de Vandermonde**:
$$
\begin{bmatrix}
1  &  x_{1}  & x_{1}^{2} & ...  & x_{1}^{n-1} \\ 
1  &  x_{2}  & x_{2}^{2} & ...  & x_{2}^{n-1} \\ 
\vdots & \vdots & \vdots & \ddots & \vdots \\ 
1  &  x_{n}  & x_{n}^{2} & ...  & x_{n}^{n-1} \\ 
\end{bmatrix}

\begin{bmatrix}
a_{0} \\ 
a_{1}  \\ 
\vdots \\ 
a_{n-1}
\end{bmatrix}
=
\begin{bmatrix}
y_{1} \\ y_2 \\ \vdots \\ y_n
\end{bmatrix}
$$
- **Problema:** Aunque es fácil de entender, esta matriz es "mal condicionada". Cuando aumenta la cantidad de puntos, las potencias altas ($x^{n}$) causan que el computador pierda muchísima precisión por errores de redondeo. Casi nunca se usa en la práctica profesional.
#### Interpolación de Lagrange (el enfoque clásico)
Lagrange no resuelve sistema de ecuaciones; en su lugar, construye el polinomio sumando "polinomios base" $\ell_{i}(x)$.
$$
P(x)=\sum_{i=1}^{n}y_{i}\ell_{i}(x)
$$Cada base $\ell_{i}(x)$ está diseñada ingeniosamente para valer 1 en $x_i$ y 0 en todos los demás nodos. $\ell_{i}(x)$ estará definida como:
$$
\ell_{i}(x)=\frac{\prod_{k\neq i} (x-x_k)}{\prod_{k\neq i} (x_i-x_k)}
$$
- **Problema:** Evaluar este polinomio requiere muchísimas multiplicaciones. Además, si agregas un nuevo punto a tu set de datos, tienes que recalcular todos los polinomios base desde cero. A medida que aumentan los nodos, genera inestabilidad numérica (*overflow/underflow*).
#### Interpolación Baricéntrica (el enfoque estable y eficiente)
Es una reformulación matemática del polinomio de Lagrange para resolver sus problemas computacionales. Se reescribe el polinomio utilizando **pesos baricéntricos** ($w_i$):
$$
P(x)=\frac{\sum_{i=1}^{n}\frac{w_{i}}{x-x_{i}}y_{i}}{\sum_{i=1}^{n}\frac{w_{i}}{x-x_{i}}}
$$En donde cada peso $w_{i}$ se definirá como: 
$$
w_{i}=\frac{1}{\prod_{k\neq i}(x_{i}-x_{k})}
$$
- **Ventaja:** Los pesos $w_{i}$ dependen únicamente de la distribución espacial de los nodos ($x_i$), no de sus valores en $y$. Se pueden calcular una sola vez al inicio del programa y reutilizarse. Es extremadamente estable numéricamente y mucho más rápido de evaluar en la máquina.
### Errores, Fenómenos y Soluciones
#### El Error de Interpolación Teórico
Incluso si el polinomio pasa perfectamente por los nodos, puede equivocarse en los espacios intermedios. Si estamos aproximando una función conocida $f(x)$, el error teórico está acotado por la siguiente fórmula:
$$
f(x)-P(x)=\frac{(x-x_{1})(x-x_{2})...(x-x_{n})}{n!}f^{(n)}(c)
$$
*(Donde $f^{(n)}(c)$ es la n-ésima derivada evaluada en algún punto del intervalo).* 
#### El Fenómeno de Runge (El gran problema)
Nuestra intuición nos dice que, para mejorar una aproximación, simplemente debemos agregar más puntos repartidos equitativamente (equiespaciados). Sin embargo, al interpolar con polinomios de grado alto sobre **puntos equiespaciados**, ocurre un desastre matemático: el polinomio comienza a **oscilar violentamente en los bordes del intervalo**. Esto arruina completamente cualquier predicción en los extremos.
##### La solución: Nodos de Chebyshev
Para solucionar el Fenómeno de Runge, debemos abandonar la cuadrícula de puntos regulares. En su lugar, utilizamos las raíces del polinomio de Chebyshev para ubicar nuestros puntos. La fórmula para el intervalo $[-1,1]$ es:
$$
x_{k}=cos\left(\frac{(2k-1)\pi}{2n}\right)
$$Estos nodos **se agrupan densamente en los bordes y se separan en el centro**. Esta distribución geométrica actúa como "clavos" que estabilizan la función en los extremos, mitigando completamente las oscilaciones de Runge y minimizando la cota de error teórica de la interpolación.

En el caso de querer generar puntos de Chebyshev fuera del intervalo $[-1,1]$ se aplicará la siguiente fórmula:
$$
x_{i}=\frac{b+a}{2}+\frac{b-a}{2}cos\left(\frac{(2i-1)\pi}{2n}\right)
$$
## Mínimos cuadrados y QR
### Sistemas sobredeterminados
Hasta ahora, nos habíamos enfocado en resolver sistemas $Ax=b$ donde la matriz $A$ era cuadrada ($n\times n$). Pero en la vida real, solemos tener muchísimas más mediciones (ecuaciones) que variables a descubrir.
Esto genera una matriz rectangular $A\in \mathbb{R}^{m\times n}$ con $m > n$. A esto se le llama un sistema **sobredeterminado**.
Geométricamente, esto significa que el vector $b$ casi nunca pertenece al espacio columna de $A$. Por lo tanto, **no existe una solución exacta**. El sistema $Ax=b$ es inconsistente.
### El problema de mínimos cuadrados
Como no podemos encontrar un $x$ que haga que $Ax$ sea exactamente igual a $b$, buscamos el "mejor $x$ posible". Definimos el **vector residual** $r$ como la diferencia entre nuestra aproximación y el dato real: $$
r=b-Ax
$$El objetivo de mínimos cuadrados es encontrar el vector $\overline{x}$ que haga que la magnitud de ese error (su Norma 2) sea lo más pequeña posible:
$$
\overline{x}=argmin_{x}\left\lVert b-Ax \right\rVert^{2}_{2}
$$
### La solución teórica: Ecuaciones Normales
Si aplicamos cálculo multivariable y derivamos la función de error respecto a $x$ e igualamos a cero, llegamos a la solución analítica clásica: 
$$
A^{T}A\overline{x} = A^{T}b
$$
- **El problema informático:** Aunque esta ecuación es matemáticamente perfecta, computacionalmente es **un desastre**. Al multiplicar $A^{T}A$, el número de condición de la matriz se eleva al cuadrado ($\kappa \left(A^{T}A\right) = \kappa \left(A\right)^2$). Si tu matriz original era un poco inestable, $A^{T}A$ destruirá casi todos los decimales de precisión debido a los errores de redondeo del punto flotante (*double precision*). **Jamás se deben usar las Ecuaciones Normales en software profesional.**
### La solución computacional: Factorización QR
Para evitar multiplicar $A^{T}A$, los matemáticos idearon una forma de desarmar la matriz $A$ en dos piezas que preserven la precisión numérica. Descomponemos $A=\hat{Q}\hat{R}$, donde:
- **Matriz $\hat{Q}$ (Ortogonal):** Es una matriz $m\times n$ cuyas columnas son vectores ortonormales (perpendiculares entre si y de largo 1). La propiedad mágica de $\hat{Q}$ es que $\hat{Q}^{T}\hat{Q}=I$. Las matrices ortogonales **no amplifican el error numérico** $(\kappa (Q)=1)$.
- **Matriz $\hat{R}$ (Triangular superior):** Es una matriz cuadrada de $n \times n$, con ceros por debajo de su diagonal principal.
#### ¿Por qué QR resuelve Mínimos Cuadrados mágicamente?
Tomemos el problema original y reemplacemos $A$:
$$
\left\lVert b-Ax \right\rVert_{2}^{2}= \left\lVert b-\hat{Q}\hat{R}x \right\rVert_{2}^{2}
$$Multiplicar por una matriz ortogonal transpuesta ($\hat{Q}^{T}$) actúa como una rotación en el espacio; cambia las coordenadas pero **no cambia la longitud (norma)** del vector. Así que multiplicamos todo por $\hat{Q}^{T}$:
$$
\left\lVert \hat{Q}^{T}b-\hat{Q}^T\hat{Q}\hat{R}x \right\rVert_2^2
$$
Como $\hat{Q}^T\hat{Q}=I$, la ecuación colapsa hermosamente a un simple sistema de ecuaciones lineales cuadrado:
$$
\hat{R}\overline{x} = \hat{Q}^{T}b
$$**¡Y listo!** como $\hat{R}$ es triangular superior, solo necesitar utilizar *Backward Substitution* para despejar $\overline{x}$ en tiempo $O(n^{2})$. Nunca elevaste el error al cuadrado.
### ¿Cómo construye la máquina las matrices Q  y R?
Existen varios métodos (como las Reflexiones de Householder o Rotaciones de Givens), pero el más intuitivo y exigido en evaluación es el algoritmo de **Gram-Schmidt**.
El objetivo de Gram-Schmidt es tomar las columnas originales de $A$ (que son linealmente independientes pero apuntan en cualquier dirección) y enderezarlas una por una para que formen ángulos de 90 grados entre sí, guardando en $\hat{R}$ el registro de cómo las fuimos modificando.
#### Gram-Schmidt clásico vs. Modificado (El detalle crítico)
- **Clásico (CGS):** Tomas un vector, y le restas su proyección sobre todos los vectores ortogonales anteriores *al mismo tiempo*. En la matemática de papel funciona bien, pero en el computador, la acumulación de errores de redondeo hace que los últimos vectores pierdan su ortogonalidad (ya no forman 90 grados exactos).
- **Modificado (MGS):** Tomas un vector ortogonal recién creado y, de inmediato, le restas su proyección a **todos los vectores que aún faltan por procesar**. Al actualizar los vectores restantes paso a paso, el error de redondeo se mantiene bajo control estricto. **Este es el algoritmo que siempre debes implementar en código**.