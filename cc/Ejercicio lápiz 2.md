## Algoritmo propuesto
Para lograr obtener el dato $\hat{Z}(\alpha_{0})$ se deberá comenzar en obtener el vector $\omega$. Sin embargo, para obtener el vector $\omega$ deberemos resolver el sistema de ecuaciones descrito por la ecuación matricial $K\omega=\textbf{b}$.

Sabemos que la matriz $K$ es definida al evaluar distintas distancias euclidianas en una función $\gamma$ dada, lamentablemente esta función $\gamma$ se puede utilizar $m$ veces (siendo $m<n$), por lo que no podremos evaluarla las suficientes veces como para poder completar la matriz $K$ ni para poder completar el vector $\textbf{b}$. Para solucionar este problema tendremos que realizar una interpolación polinomial de la función $\gamma$ para de esta manera poder armar la matriz $K$ y el vector $\textbf{b}$.

En resumidas cuentas, para obtener el dato estimado solicitado se realizará el siguiente proceso:
1. Interpolar función $\gamma$.
2. Armar matriz $K$ y vector $\textbf{b}$.
3. Resolver ecuaciones matricial $K\omega=\textbf{b}$.
4. Obtener valor $\hat{Z}$.
### Interpolar función $\gamma$
Para realizar esta interpolación se utilizara la interpolación polinomial en su forma baricéntrica, se escoge este método por sobre Vandermonde y Lagrange estándar por las siguientes razones:
- **Evaluaciones:** Por la estructura de la ecuación matricial presentada podemos notar como la función $\gamma$ se llama para armar cada valor de la matriz $K$ y del vector $\textbf{b}$ lo que significarían $n^{2}+n$ llamadas a la función. Este escenario nos "grita" no utilizar el método de Lagrange estándar, dado que este método recalcula todos los polinomios base por cada punto nuevo que se le entregue, lo que generaría que nuestro algoritmo sea extremadamente lento.
- **Errores de redondeo:** Si decidiéramos utilizar Vandermonde para realizar esta interpolación caeríamos en el problema de sufrir errores de redondeo graves a medida que fuera aumentando la cantidad de puntos a utilizar, esto debido al mal condicionamiento que sufre este método lo que nos llevaría a obtener resultados erróneos. Este problema no ocurre si utilizamos interpolación baricéntrica.
Una vez definida la interpolación que se utilizará, resta escoger que puntos se utilizarán para realizar la interpolación. La opción más sencilla sería utilizar puntos equiespaciados dentro del dominio escalar $[0, h_{max}]$ pero esto nos generaría el fenómeno de Runge en los bordes de la interpolación. Por lo tanto, se utilizarán los nodos de Chebyshev mapeados al intervalo escalar $[0,h_{max}]$, donde $h_{max}$ es la máxima distancia Euclidiana calculada entre los puntos dados, garantizando así minimizar el error máximo de interpolación de la función $\gamma(h)$.
### Armar matriz $K$ y vector $\textbf{b}$
Sea $P_{n-1}(h_{i,j})$ la interpolación obtenida de la función $\gamma$, la matriz $K$ estimada la llamaremos $\hat{K}$ y nos quedaría de la manera:
$$
\begin{pmatrix}
P_{n-1}(h_{1,1}) & \dots & P_{n-1}(h_{1,n}) \\ 
\vdots & \ddots & \vdots \\ 
P_{n-1}(h_{n,1}) & \dots & P_{n-1}(h_{n,n})
\end{pmatrix}
$$Mientras que el vector $\textbf{b}$ estimado lo llamaremos $\hat{\textbf{b}}$ y nos quedaría:
$$
\begin{pmatrix}
P_{n-1}(\alpha_{1},\alpha_{0}) \\ 
\vdots \\ 
P_{n-1}(\alpha_{n},\alpha_{0})
\end{pmatrix}
$$De esta manera, la ecuación matricial con los valores estimados nos queda:
$$
\begin{pmatrix}
P_{n-1}(\alpha_{1},\alpha_{1}) & \dots & P_{n-1}(\alpha_{1},\alpha_{n}) \\ 
\vdots & \ddots & \vdots \\ 
P_{n-1}(\alpha_{n},\alpha_{1}) & \dots & P_{n-1}(\alpha_{n},\alpha_{n})
\end{pmatrix}

\begin{pmatrix}
\omega_1 \\ 
\vdots \\ 
\omega_{n}
\end{pmatrix}

=

\begin{pmatrix}
P_{n-1}(\alpha_{1},\alpha_{0}) \\ 
\vdots \\ 
P_{n-1}(\alpha_{n},\alpha_{0})
\end{pmatrix}
$$
Logrando así armar nuestra ecuación matricial sin sufrir por la restricción impuesta en la función $\gamma$.
### Resolver ecuación matricial $\hat{K}\omega=\hat{\textbf{b}}$
Para poder resolver esta ecuación matricial utilizaremos la factorización LU. Se tomó esta decisión por los siguientes motivos:
- Descartamos el uso del método iterativo de Jacobi ya que nuestra matriz de distancias $\hat{K}$ es densa (no tiene ceros, ya que todos los puntos están a alguna distancia de los demás). Jacobi es ineficiente en matrices densas comparado con un método directo como la factorización LU.
- Se dice que la función $\gamma$ cumple la desigualdad $\gamma(0)>\sum_{\substack{j=1 \\ j \neq i}}^{n} \gamma (x_{i}, x_{j})$, lo cual nos indicará que los elementos en la diagonal de la matriz $K$ siempre serán los mayores valores dentro de su columna. Asumiendo que esta propiedad se mantiene para la interpolación obtenida y que el error de interpolación no romperá esta propiedad, podremos prescindir del uso de un pivote parcial para la resolución de la ecuación matricial. (en caso de no cumplirse esta propiedad en la interpolación solo bastaría agregar el pivote parcial y seguir con el resto del desarrollo igual).
- Por la estructura de la ecuación matricial podemos notar como es un sistema lineal, por lo que se descarta el uso del método de Newton-Raphson en $\mathbb{R}^{n}$.
Considerar que se podría utilizar perfectamente un pivote parcial en la resolución del ejercicio y se llegaría al mismo resultado, pero considerando la propiedad proporcionada y considerando que siempre se intenta buscar el algoritmo más eficiente se decidió por ahorrar poder de cómputo y quedarnos con únicamente la factorización LU para resolver la ecuación matricial.
### Obtener valor $\hat{Z}(\alpha_{0})$
Ya habiendo obtenido el vector $\omega$ se puede llevar a cabo la combinación lineal:
$$
\hat{Z}(\alpha_{0})=\sum_{i=1}^{n}\omega_{i}\cdot Z(\alpha_{i})
$$La cual de manera extendida se vería así:
$$
\hat{Z}(\alpha_{0})=\omega_{1}\cdot Z(\alpha_{1})+\omega_{2}\cdot Z(\alpha_{2})+\dots+\omega_{n}\cdot Z(\alpha_{n})
$$Y como $Z(\alpha_{i})$ y $\omega_{i}$ son valores conocidos en este punto, ya es posible realizar esta operación y obtener así el valor del dato estimado $\hat{Z}(\alpha_{0})$.
## Implementación del algoritmo con NumPy
```python title:chuquicamata
def estimador_Cu(alphas, Z, alpha_0, gamma):
	n = len(alphas)
	m = int(0.5 * (n**0.5))
	
	# === INTERPOLAR FUNCION GAMMA ===#
	points = np.zeros((n+1, 2))
	points[:n] = alphas
	points[n] = alpha_0
	
	# Busqueda de mayor distancia Euclidiana
	h_max = 0.0
	for i in np.arange(n+1):
		diffs = points - points[i]
		distance = np.linalg.norm(diffs, axis=1)
		
		max_local = np.max(distance)
		if max_local > h_max:
			h_max = max_local
			
	nodes_chebyshev = myChebyshev(0, h_max, m)
	y_chebyshev = gamma(nodes_chebyshev)
	
	p = BarycentricInterpolation(nodes_chebyshev, y_chebyshev)
	
	#=== ARMAR MATRIZ K Y VECTOR B ===#
	k = np.zeros((n,n))
	b = np.zeros(n)
	
	diffs_b = alphas-alpha_0
	distances_b = np.linalg.norm(diffs_b, axis=1)
	b = p(diffs_b)
	
	for i in np.arange(n):
		diffs_k = alphas-alphas[i]
		distances_k = np.linalg.norm(diffs_k, axis=1)
		k[i, :] = p(distances_k)
		
	#=== RESOLVER ECUACION MATRICIAL ===#
	l, u = lu(k)
	y = solve_triangular(l, b, lower=True)
	w = solve_triangular(u, y, lower=False)
	
	#=== OBTENER VALOR Z ===#
	Z_alpha_0 = np.dot(w,Z)
```