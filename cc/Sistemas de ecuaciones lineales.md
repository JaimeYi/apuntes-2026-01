Dado un sistema de ecuaciones como el siguiente: $$
\begin{align}
x+y+z=1\\
3x+y+2z=1\\
-4x+3y-z=4
\end{align}
$$Tendremos el siguiente producto de matrices asociado:$$
\begin{align}
\begin{bmatrix} 1 && 1 && 1 \\ 3 && 1 && 2  \\ -4 && 3 && -1
\end{bmatrix}
\begin{bmatrix} x \\ y  \\ z
\end{bmatrix}
=
\begin{bmatrix} 1 \\ 1 \\ 4
\end{bmatrix}\\\\
\textbf{Forma Matricial}\\
\Downarrow \\
A\textbf{x}=\textbf{b}
\end{align}
$$
De está manera, existirán distintas maneras de resolver el problema modelado con la matriz dependiendo del método a ocupar. (**No invertir JAMÁS la raíz**).
### Eliminación Gaussiana
Dada la matriz ampliada: 
$$
\begin{bmatrix}
1 && 1 && 1 &&|&&1 \\
3 && 1 && 2 &&|&&1  \\ 
-4 && 3 && -1 &&|&&4
\end{bmatrix}
$$
La escalonaremos para buscar un sistema equivalente, quedando con el siguiente modelado:
$$
\begin{bmatrix} 1 && 1 && 1 \\ 0 && -2 && -1  \\ 0 && 0 && -\frac{1}{2}
\end{bmatrix}
\begin{bmatrix} x \\ y  \\ z
\end{bmatrix}
=
\begin{bmatrix} 1 \\ -2 \\ 1
\end{bmatrix}
$$**back substitution:** resolver las ecuaciones desde la parte inferior hacia la superior.
$$
\begin{align}
-\frac{1}{2}z=1\rightarrow z=-2\\
-2y-z=-2\rightarrow -2y=-4\rightarrow y=2 \\
x+y+z=1 \rightarrow x+2-2=1 \rightarrow x=1 \\
\textbf{x}=
\begin{bmatrix}
x  \\ 
y  \\ 
z
\end{bmatrix}
=
\begin{bmatrix} 1 \\ 2 \\ -2
\end{bmatrix}
\end{align}
$$
El problema de este método es que si se cambia algún 