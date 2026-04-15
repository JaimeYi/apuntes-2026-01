### A)
En cada suma de la sumatoria se comenzará realizando la operación $I-B$, la cual resultará en una matriz de la forma 
$$\begin{equation}
\begin{bmatrix} 1-2^{-1} && 0 && ... && ... && ... && 0 \\ 0 && 1-2^{-2} && 0 && \ddots && \ddots && \vdots \\ \vdots && 0 && \ddots && \ddots && \ddots && \vdots \\ \vdots && \ddots && \ddots && 1-2^{-i} && \ddots && \vdots \\ \vdots && \ddots && \ddots && \ddots && \ddots && 0 \\ 0 && \dots && \dots && \dots && 0 && 1-2^{-m} \end{bmatrix}
\end{equation}$$
Es fácil notar que, naturalmente, el primer punto en donde puede producirse pérdida de importancia al realizar esta operación será en la operación $1-2^{-m}$. Sabemos que cuando se realizan sumas/restas se producirá pérdida de importancia cuando la diferencia de magnitudes entre los operando sea demasiado grande.

Dado que estamos trabajando con doble precisión, sabemos que el *machine epsilon* ($e_{mach}$) es igual a $2^{-52}$, valor que representa la distancia existente entre 1 y el siguiente número representable mayor. Sin embargo, debido a que restaremos un valor muy pequeño al número 1, el exponente binario disminuirá, esto genera que la densidad de los números se duplique. A partir de lo anterior, se implica que la distancia entre 1 y el siguiente número representable será la mitad del Epsilon (ya que en lugar de trabajar con $2^0$ trabajaremos con $2^{-1}$).

Por lo anteriormente mencionado, la perdida de importancia se generará cuando se cumpla la siguiente desigualdad: $$2^{-m}\le \frac{1}{2}(\frac{\epsilon _{mach}}{2})$$Donde al sustituir $\epsilon _{mach}$, tendremos:$$2^{-m}\le \frac{1}{2}\cdot\frac{2^{-52}}{2}\Rightarrow 2^{-m}\le \frac{2^{-52}}{2^{2}} \Rightarrow 2^{-m}\le 2^{-54} \Rightarrow m\ge 54$$De esta forma, podemos concluir que el mínimo valor $m$ para el que se producirá perdida de importancia será $m=54$.
### B)
Con la nueva función propuesta se mantendrá el caso borde, es decir, que el término donde ocurrirá perdida de importancia será aquel en donde se opera con $2^{-m}$. Con la nueva formulación $\hat{F}_{n}(D)$, nos quedará la siguiente resta para el caso de $2^-m$:$$\frac{1}{2^{k}}-\frac{2^{-m}}{2^{k}}=2^{-k}-2^{-(m+k)}$$Con esto, ahora la mínima distancia representable escalará de la manera: $$\frac{\epsilon_{mach}}{2}\cdot2^{-k}=\frac{2^{-52}}{2}\cdot 2^{-k}=2^{-(53+k)}$$Ahora, por regla de redondeo al par más cercano, sufriremos de perdida de importancia si el término que se está restando es menor o igual a la mitad de la distancia que se calculo recién. De esta forma, nos queda la siguiente inecuación: $$
\begin{align}
2^{-(m+k)}\le \frac{1}{2}(2^{-(53+k)}) \\
2^{-(m+k)}\le 2^{-1}\cdot2^{-(53+k)} \\
2^{-m}\cdot2^{-k}\le 2^{-54}\cdot2^{-k} \\
2^{-m} \le 2^{-54} \\
m \ge 54 \\
\end{align}
$$Volviendo de esta manera al mismo resultado obtenido con la primera formulación propuesta, es decir, con esta nueva formulación **no existe una mejora en la precisión de los resultados**, dado que se sufre de perdida de importancia a partir del mismo valor $m$.
### C)
Para proponer un algoritmo que asegura que la suma se realice de forma adecuada comenzaremos desentrañando la $F_{n}$. Partiremos con la función original dada en el enunciado:$$F_{n}(D)=\sum\limits_{k=1}^{n}\frac{I-D}{2^k}$$Donde, dado que el término $I-D$ no es dependiente de $k$ podremos factorizarlo y retirarlo de la sumatoria:$$F_{n}(D)=(I-D)\sum\limits_{k=1}^n\frac{1}{2^k}$$Ahora, la sumatoria que nos queda es una **serie geométrica** con razón $r=\frac{1}{2}$, la cual tiene la estructura:$$\sum\limits_{k=1}^{n}r^{k}=\frac{r(1-r^{n})}{1-r}$$Sustituyendo $r=\frac{1}{2}$.$$\sum\limits_{k=1}^{n}(\frac{1}{2})^{k} = \frac{0.5(1-0.5^n)}{1-0.5}=\frac{0.5(1-0.5^{n})}{0.5}=1-0.5^{n} $$Reemplazando este resultado en la función original llegamos a:$$F_{n}(D) = (I-D)(1-0.5^{n})$$Pero ahora que hemos modificado la función hasta este punto surge la duda, ¿Esta re-estructuración de la función nos asegura que la sumatoria se realizará de forma adecuada?

Respondiendo la pregunta recién propuesta, este algoritmo si será mejor que la sumatoria planteada originalmente dado que se reducirá el error de redondeo que introduce el ir sumando todos los términos de forma iterativa, en donde redujimos $n$ operaciones aritméticas de la función original a simplemente tres operaciones, minimizando así el error en la operación y obteniendo una mejor aproximación.
### D)
```python
'''
input :
	n: (int) number of terms in the sum.
	D: (ndarray) diagonal matrix D.
output:
	D_out: (ndarray) array of size m of the diagonal values of Fn(D)
'''
def F_n(n, D):
	#Your own code.
	I = np.ones(D.shape[0])
	D_out = (I - D) * (1 - 2**(-n))
	return D_out
```








