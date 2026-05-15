## 1. Interpolación Polinomial

Busca $P_n(x)$ tal que $P_n(x_i) = y_i$ para $i = 0, \dots, n$.

### Matriz de Vandermonde

**Fórmulas:**

$$V a = y$$

$$\begin{pmatrix} 1 & x_0 & \dots & x_0^n \\ 1 & x_1 & \dots & x_1^n \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_n & \dots & x_n^n \end{pmatrix} \begin{pmatrix} a_0 \\ a_1 \\ \vdots \\ a_n \end{pmatrix} = \begin{pmatrix} y_0 \\ y_1 \\ \vdots \\ y_n \end{pmatrix}$$

$$P_n(x) = \sum_{j=0}^{n} a_j x^j$$

- **💡 Pro-Tip (¿Cuándo usar?):**
    
    - **El caso ideal:** Casi nunca en código de producción. Solo se usa si el ejercicio te pide explícitamente encontrar los coeficientes algebraicos ($a_0, a_1, a_2 \dots$) de la ecuación clásica.
        
    - **Red flag:** Si tienes más de 5 o 6 puntos, ¡huye! Es mal condicionada y destruirá tus resultados por errores de redondeo.
        

---

### Interpolación de Lagrange (Estándar)

**Fórmulas:**

$$P_n(x) = \sum_{i=0}^n y_i \ell_i(x)$$

Polinomio base de Lagrange:

$$\ell_i(x) = \prod_{\substack{j=0 \\ j \neq i}}^n \frac{x - x_j}{x_i - x_j}$$

- **💡 Pro-Tip (¿Cuándo usar?):**
    
    - **El caso ideal:** Tienes tus puntos de datos, y solo necesitas evaluar el polinomio en **un solo punto nuevo** (o muy pocos).
        
    - **Red flag:** No lo uses si necesitas graficar la curva o llenar una matriz densa. Recalcular las bases en tiempo $O(n^2)$ por cada nuevo punto evaluado congelará tu programa.
        

---

### Interpolación Baricéntrica

**Fórmulas:**

$$P_n(x) = \frac{\sum_{i=0}^n \frac{w_i}{x - x_i} y_i}{\sum_{i=0}^n \frac{w_i}{x - x_i}}$$

Pesos Baricéntricos (se pre-calculan una sola vez):

$$w_i = \prod_{\substack{j=0 \\ j \neq i}}^n \frac{1}{x_i - x_j}$$

- **💡 Pro-Tip (¿Cuándo usar?):**
    
    - **El caso ideal:** ¡Siempre que te dejen elegir! Especialmente si debes evaluar el polinomio **muchas veces**. Calculas los pesos una vez, y luego cada evaluación es rapidísima en tiempo $O(n)$. Es el estándar de oro en estabilidad numérica para código.
        

---

### Distribución de Nodos: Equiespaciados vs. Chebyshev

**Fórmulas (Nodos de Chebyshev):**

Raíces estándar en el dominio $[-1, 1]$:

$$x_k = \cos\left( \frac{2k - 1}{2n} \pi \right), \quad k = 1, \dots, n$$

Mapeo de nodos al dominio arbitrario $[a, b]$:

$$x_{mapeado} = \frac{b+a}{2} + \frac{b-a}{2} x_k$$

- **💡 Pro-Tip (¿Cuál usar?):**
    
    - **El caso ideal (Chebyshev):** Si tú tienes el control de dónde poner los sensores o en qué puntos evaluar la función original, **siempre** elige Chebyshev. Minimizan el error máximo.
        
    - **El caso forzado (Equiespaciados):** Solo úsalos si el problema te entrega los datos ya fijos (ej. mediciones históricas cada 1 hora). Si usas equiespaciados con muchos puntos (ej. $n > 10$), ocurrirá el **Fenómeno de Runge** (oscilaciones violentas en los bordes).
        

---

### Teorema del Error de Interpolación

**Fórmula:**

$$f(x) - P_n(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!} \prod_{i=0}^n (x - x_i)$$

## 2. Resolución de Sistemas Lineales ($Ax = b$)

### Condición de Matriz Estrictamente Diagonal Dominante (EDD)

**Fórmula:**

$$|A_{ii}| > \sum_{\substack{j=1 \\ j \neq i}}^n |A_{ij}|, \quad \text{para todo } i$$

_(Garantiza convergencia en Jacobi y estabilidad en LU sin pivoteo)._

---

### Factorización LU (Sin pivoteo)

**Fórmulas:**

$$A = L U$$

$$\begin{cases} L y = b & \text{(Forward substitution)} \\ U x = y & \text{(Backward substitution)} \end{cases}$$

- **💡 Pro-Tip (¿Cuándo usar?):**
    
    - **El caso ideal:** Solo cuando estás 100% seguro de que la matriz cumple con ser Estrictamente Diagonal Dominante (EDD) o Simétrica Definida Positiva.
        
    - **Ventaja:** Al exigir EDD, te ahorras el costo de buscar el valor máximo en cada columna y reordenar filas. Es más eficiente en memoria y procesador.
        

---

### Factorización PA=LU (Con pivoteo parcial)

**Fórmulas:**

$$P A = L U$$

$$\begin{cases} L y = P b \\ U x = y \end{cases}$$

- **💡 Pro-Tip (¿Cuándo usar?):**
    
    - **El caso ideal:** Es tu "vieja confiable" para cualquier matriz cuadrada y densa de la que no conoces sus propiedades analíticas previas. En la industria, es el algoritmo por defecto.
        

---

### Método Iterativo de Jacobi

**Fórmulas:**

$$x_i^{(k+1)} = \frac{1}{A_{ii}} \left( b_i - \sum_{\substack{j=1 \\ j \neq i}}^n A_{ij} x_j^{(k)} \right)$$

Forma matricial ($A = D - L - U$):

$$x^{(k+1)} = D^{-1}(L + U)x^{(k)} + D^{-1}b$$

- **💡 Pro-Tip (¿Cuándo usar?):**
    
    - **El caso ideal:** Tienes una matriz gigante, pero es **rala** (está llena de ceros). Además, es EDD.
        
    - **Red flag:** Jamás lo uses en matrices densas (llenas de números distintos de cero). El costo iterativo superará a los métodos directos como LU y perderás tiempo.
        

---

### Sistemas No Lineales: Newton multidimensional (en $\mathbb{R}^n$)

- **💡 Pro-Tip (¿Cuándo usar?):**
    
    - **El caso ideal:** Cuando tu sistema de ecuaciones tiene curvas. Si ves un $x^2$, un $e^x$, o variables multiplicándose entre sí ($x \cdot y$), despídete de las matrices estáticas y usa Newton evaluando la matriz Jacobiana.
        

## 3. Mínimos Cuadrados y Factorización QR

Sistema sobredeterminado ($m > n$, matriz rectangular).

Aquí tienes la sección de las Ecuaciones Normales modificada. He ajustado el enfoque para explicar exactamente cómo se calcula, en qué escenarios específicos es útil (como en ciertas implementaciones rápidas de regresión) y cuáles son los límites matemáticos que debes vigilar.

Puedes reemplazar la sección correspondiente de tu formulario con este bloque:

### Función Objetivo y Ecuaciones Normales

**Fórmulas:**

Función Objetivo (Minimizar Residual):

$$r = b - A x$$

$$\min_x ||b - A x||_2^2$$

Ecuaciones Normales:

$$A^T A x = A^T b$$

**¿Cómo utilizar este método?**
Para resolver el sistema utilizando las Ecuaciones Normales, se reduce el problema rectangular a uno cuadrado siguiendo estos pasos:
1. Construir la matriz $M = A^T A$ (que siempre será cuadrada y simétrica).
2. Construir el vector $c = A^T b$.
3. Resolver el nuevo sistema lineal cuadrado $M x = c$. Dado que $M$ es simétrica y definida positiva (si las columnas de $A$ son linealmente independientes), el método ideal y más rápido para resolver esto es aplicar la **Factorización de Cholesky**, o en su defecto, una factorización LU.

- **💡 Pro-Tip (¿Cuándo usar y qué riesgos tiene?):**
    - **El caso ideal:** Es útil cuando tienes un sistema sobredeterminado donde el número de incógnitas ($n$) es muy pequeño, los datos están bien escalados y priorizas la velocidad de cálculo (armar y resolver $A^T A$ es computacionalmente más rápido y fácil de programar que un algoritmo QR completo). Es muy común verlo en implementaciones básicas de Machine Learning para Regresión Lineal simple.
    - **El problema principal (El número de condición):** Matemáticamente, calcular $A^T A$ eleva el número de condición de la matriz original al cuadrado ($\kappa(A^T A) = \kappa(A)^2$). Si tu matriz $A$ original era un poco inestable, multiplicarla por su transpuesta amplificará drásticamente los errores de redondeo en la aritmética de punto flotante, perdiendo decimales de precisión.
    - **Red flag:** Evita usar este método si el número de variables es muy grande, si hay diferencias de escala masivas entre tus datos, o si sospechas que algunas columnas de $A$ son casi linealmente dependientes (lo que haría que $A^T A$ se vuelva singular y el sistema colapse). En esos escenarios de alta sensibilidad, debes pasar obligatoriamente a la **Factorización QR**.
---
### Factorización QR: Versión Completa vs. Reducida

Dada una matriz rectangular $A \in \mathbb{R}^{m \times n}$ (con $m > n$, sistema sobredeterminado).

**1. Factorización QR Completa (Full QR)**
**Fórmulas:**

$$A = Q R$$

- **$Q$** es una matriz cuadrada ortogonal de tamaño $m \times m$ ($Q^T Q = I$).
- **$R$** es una matriz rectangular de tamaño $m \times n$. Su parte superior es un triángulo superior y sus últimas $m-n$ filas están llenas exclusivamente de ceros.

**2. Factorización QR Reducida (Thin QR)**
**Fórmulas:**

$$A = \hat{Q} \hat{R}$$

- **$\hat{Q}$** es una matriz rectangular de tamaño $m \times n$ con columnas ortonormales ($\hat{Q}^T \hat{Q} = I$).
- **$\hat{R}$** es una matriz cuadrada triangular superior de tamaño $n \times n$.
- **💡 Pro-Tip (¿Cuál es la diferencia algorítmica?):** * La versión **Completa** calcula una base ortogonal para todo el espacio $\mathbb{R}^m$. Esos vectores "extra" que calcula terminan multiplicándose por las filas de ceros de $R$, lo que computacionalmente es un desperdicio enorme de memoria y tiempo si tu único objetivo es resolver Mínimos Cuadrados.
    - La versión **Reducida** calcula únicamente la base ortogonal para el _espacio columna_ de $A$. Esto es exactamente lo que te entrega de forma natural el algoritmo de **Gram-Schmidt Modificado (MGS)**.
    - Para resolver $Ax \approx b$, siempre se utiliza el sistema colapsado con la versión reducida: $\hat{R} x = \hat{Q}^T b$.