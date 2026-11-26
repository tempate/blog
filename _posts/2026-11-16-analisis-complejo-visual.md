---
title: Análisis Complejo Visual
date: 2026-11-16
---

Mi hermana está cursando su primera asignatura de análisis complejo. Ella odia el análisis, y la verdad es que no es difícil odiarlo. Es un coñazo. Todo está lleno de números irracionales, derivadas, integrales, fórmulas absurdas que memorizar y que cuesta entender. Todo es mucho más fácil en álgebra, donde los objetos son tangibles. Pero el análisis complejo es diferente. 

No me acuerdo de cómo ni de por qué, pero mientras yo cursaba la asignatura de análisis complejo, me leí el mejor libro de matemáticas que he leído nunca, _Visual Complex Analysis_, de Tristan Needham. Me gustó tanto que hizo que la asignatura que más odiaba se convirtiera en mi asignatura favorita, y desde entonces, siempre pienso que odio el análisis real, pero adoro el análisis complejo. Hoy me gustaría intentar transmitirle ese amor a mi hermana.

## Multiplicar números complejos

Quiero empezar analizando la relación entre los números complejos y el plano. Un número complejo es un número $z = x + iy$ donde $x \in \mathbb{R}$ es la parte real de $z$ y $y \in \mathbb{R}$, la parte imaginaria. Podemos pensar en un número complejo $z$ como en una tupla $\langle x,y \rangle \in \mathbb{R}^2$ y dibujarlo en un plano cartesiano con la parte real en el eje X y la parte imaginaria en el eje Y. 

<figure>
  <img src="../assets/images/multiplicar-numeros-complejos/plano-complejo.svg" alt="Plano complejo con la parte real en el eje horizontal y la parte imaginaria en el vertical. Aparecen los puntos 2 + i, −1 + 2i, −3 − i y 1 − 2i, con líneas discontinuas hasta los ejes.">
  <figcaption>Algunos números complejos en el plano.</figcaption>
</figure>

La esencia del análisis complejo, y lo que lo diferencia del análisis vectorial, aparece en la multiplicación. Multiplicar un número complejo $z = x + iy$ por $i$ da $iz = -y + ix$, y convierte el punto $\langle x, y \rangle$ en $\langle -y, x \rangle$. Es decir, multiplicar por $i$ rota el plano. Por otro lado, multiplicar $z$ por un número real positivo, como $2$, da $2z$, y convierte el punto $\langle x, y \rangle$ en $\langle 2x, 2y \rangle$. Es decir, multiplicar por $2$ estira el plano.

Para entender esta idea mejor, podemos dibujar qué le pasa al plano. Basta con fijarnos en el cuadrado de vértices $0$, $1$, $1 + i$ e $i$, en gris, y ver a dónde lo lleva la multiplicación, en rosa.

<div class="figure-row">
<figure>
  <img src="../assets/images/multiplicar-numeros-complejos/multiplicar-por-i.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por i, en rosa, con vértices 0, i, −1 + i y −1. El cuadrado rosa es el gris girado 90° en sentido antihorario.">
  <figcaption>Multiplicar por c = i gira el plano 90°.</figcaption>
</figure>
<figure>
  <img src="../assets/images/multiplicar-numeros-complejos/multiplicar-por-2.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por 2, en rosa, con vértices 0, 2, 2 + 2i y 2i. El cuadrado rosa es el gris con el doble de lado.">
  <figcaption>Multiplicar por c = 2 estira el plano.</figcaption>
</figure>
</div>

Ahora podemos probar a multiplicar por otros números y ver qué pasa. Si multiplicamos $z$ por $-i$, el plano rota hacia el otro lado, en sentido horario. Y si multiplicamos $z$ por $1/2$, el plano se aplasta hacia el centro.

<div class="figure-row">
<figure>
  <img src="../assets/images/multiplicar-numeros-complejos/multiplicar-por-menos-i.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por −i, en rosa, con vértices 0, −i, 1 − i y 1. El cuadrado rosa es el gris girado 90° en sentido horario.">
  <figcaption>Multiplicar por c = −i gira el plano −90°.</figcaption>
</figure>
<figure>
  <img src="../assets/images/multiplicar-numeros-complejos/multiplicar-por-un-medio.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por 1/2, en rosa, con vértices 0, 1/2, 1/2 + i/2 e i/2. El cuadrado rosa es el gris con la mitad de lado.">
  <figcaption>Multiplicar por c = 1/2 aplasta el plano.</figcaption>
</figure>
</div>

¿Pero qué pasa si multiplicamos $z$ por un número complejo $c$ cualquiera? Para verlo, podemos empezar probando con los números complejos más sencillos, $1$ e $i$. El $1$ va a $c$, e $i$ va a $ic$, que es $c$ girado un cuarto de vuelta. Así que el cuadrado que forman $1$ e $i$ se convierte en otro cuadrado, girado y estirado. Y como 

$$
c\,z = c\,(x + iy) = x \cdot c + y \cdot ic, 
$$

el resto del plano les sigue. Así, multiplicar por $c$ gira el plano el ángulo que forma con el eje real, y lo estira $\lvert c \rvert$ veces, donde $\lvert c \rvert$ es la distancia de $c$ a $0$.

Por ejemplo, $1 + i$ forma un ángulo de 45° y tiene módulo $\sqrt{2}$, así que multiplicar por $1 + i$ gira el plano 45° y lo estira $\sqrt{2}$ veces.

<figure>
  <img src="../assets/images/multiplicar-numeros-complejos/multiplicar-por-1-mas-i.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por c = 1 + i, en rosa, con vértices 0, 1 + i, 2i y −1 + i. El cuadrado rosa es el gris girado 45° y estirado.">
  <figcaption>Multiplicar por c = 1 + i lleva el cuadrado gris al rosa.</figcaption>
</figure>

Y por eso, multiplicar números complejos es girar y estirar (o aplastar).

## Ecuaciones de Cauchy-Riemann

Lo primero que se estudia en análisis es la derivada, pero para poder estudiar la derivada, tenemos que estudiar primero qué funciones podemos derivar. Podemos derivar una función $f: \mathbb{C} \to \mathbb{C}$ en un punto $z_0 \in \mathbb{C}$, y decimos que $f$ es _holomorfa_ en $z_0$, cuando

$$
\lim_{h \to 0} \frac{f(z_0 + h) - f(z_0)}{h} = c
$$

para algún $c \in \mathbb{C}$. Si existe, decimos que la derivada de $f$ en $z_0$ es $c$, $f'(z_0) = c$. 

Si despejamos la definición, obtenemos que $f$ es holomorfa en $z_0$ cuando 

$$
\lim_{h \to 0} f(z_0 + h) = f(z_0) + \lim_{h \to 0} c \, h.
$$

El límite $\lim_{h \to 0} f(z_0 + h)$ analiza cómo transforma $f$ los puntos de cerca de $f(z_0)$. Hace zoom en $f(z_0)$ y ve qué hace $f$, y lo que ve es que $f$ es holomorfa en $z_0$ si y solo si $f$ equivale a multiplicar por un número complejo cerca de $f(z_0)$. En la sección anterior vimos que multiplicar por un número complejo es equivalente a girar y a estirar, así que $f$ es holomorfa cuando transforma un cuadrado pequeño alrededor de $z_0$ en otro cuadrado girado y estirado por $c$. Las funciones holomorfas, por tanto, preservan los ángulos.

Para caracterizar cuándo una función $f$ es holomorfa, vamos a descomponer $f$ usando dos funciones vectoriales reales,

$$
f(x,y) = u(x,y) + i v(x,y),
$$ 

donde $u : \mathbb{R}^2 \to \mathbb{R}$ es la parte real de $f$ y $v : \mathbb{R}^2 \to \mathbb{R}$, la parte imaginaria. Ahora, podemos hacer un cuadrado pequeño centrado en $z_0$ y analizar cómo lo transforma $f$. Supongamos que el cuadrado tiene vértices en $z_0$, $z_0 + \varepsilon$, $z_0 + i \varepsilon$ y $z_0 + \varepsilon + i \varepsilon$. El punto $z_0 + \varepsilon$ desplaza $z_0$ por la tupla $\langle \varepsilon, 0 \rangle$, así que para ver cómo lo transforma $f$, solo tenemos que centrarnos en el eje $X$. Cada vez que movemos $\varepsilon$, la imagen de $f$ se mueve

$$
(\partial_x u + i\, \partial_x v)\, \varepsilon.
$$

El punto $i \varepsilon$, sin embargo, desplaza $z_0$ por la tupla $\langle 0, \varepsilon \rangle$, así que para ver cómo lo transforma $f$, solo tenemos que centrarnos en el eje $Y$. Cada vez que movemos $i \varepsilon$, la imagen de $f$ se mueve

$$
(\partial_y u + i\, \partial_y v)\, \varepsilon.
$$

<figure>
  <img src="../assets/images/cauchy-riemann/cuadrado-holomorfo.svg" alt="A la izquierda, en gris, un cuadrado pequeño con vértices en 0, ε e iε. A la derecha, en rosa, su imagen por f: otro cuadrado con un vértice en f(0), girado y estirado, cuyos lados son (∂ₓu + i∂ₓv)ε y (∂ᵧu + i∂ᵧv)ε y forman un ángulo recto.">
</figure>

Antes hemos dicho que $f$ es holomorfa cuando, al hacer zoom, gira y estira los puntos. Pero girar y estirar solo puede rotar el cuadrado y cambiar su tamaño. No lo puede deformar. Así que $f$ es holomorfa si y solo si transforma el cuadrado en otro cuadrado. El lado vertical del nuevo cuadrado entonces tiene que ser el lado horizontal girado 90°, y como multiplicar por $i$ es como girar 90°, tenemos que

$$
\partial_y u + i\, \partial_y v = i\,(\partial_x u + i\, \partial_x v) = -\partial_x v + i\, \partial_x u.
$$

Igualando la parte real con la real y la imaginaria con la imaginaria, llegamos a las ecuaciones de Cauchy-Riemann,

$$
\partial_x u = \partial_y v \quad \text{y} \quad \partial_y u = -\partial_x v,
$$

que, aunque parezcan misteriosas, solo dicen que una función es holomorfa cuando transforma los cuadrados en cuadrados.

## Teorema integral de Cauchy

Después de la derivada, en análisis se estudia la integral. En análisis real, para integrar una función $f$ entre $a$ y $b$, dividimos el intervalo $(a,b)$ en trozos minúsculos $dx$ y sumamos $f(x)\,dx$ en cada trozo. Cada $f(x)\,dx$ es el área de un rectángulo minúsculo, así que la integral es el área que queda debajo de $f$. 

En análisis complejo, sin embargo, hay muchos caminos posibles entre $a$ y $b$, y la integral cambia, así que para integrar $f$ entre $a$ y $b$ tenemos que elegir uno. Un _camino_ entre $a$ y $b$ es una función continua $\gamma: [0,1] \to \mathbb{C}$ tal que $\gamma(0) = a$ y $\gamma(1) = b$. Para integrar $f$ por un camino $\gamma$, podemos hacer lo mismo que en análisis real, dividimos el camino en pasos minúsculos $dz$ y sumamos $f(z)\,dz$ en cada paso. 

Vamos a empezar por la integral más sencilla, la integral de $f$ por un camino $\gamma$ que empieza y acaba en un punto $z_0$ tal que $f$ es holomorfa por el camino y en su interior.

<figure>
  <img src="../assets/images/cauchy-riemann/camino-cerrado.svg" alt="Un camino cerrado γ que da la vuelta en sentido antihorario y empieza y acaba en un punto z₀, γ(0) = γ(1) = z₀. En otro punto z del camino sale un paso dz a lo largo de γ. En rosa, las flechas f(z₀), en z₀, y f(z), en z.">
  <figcaption>En cada punto z del camino γ damos un paso dz y sumamos f(z) dz.</figcaption>
</figure>

Como $f$ es holomorfa en $z_0$, en la sección anterior vimos que, cerca de $z_0$, la función $f$ equivale a multiplicar por $c = f'(z_0)$, así que, cerca de $z_0$, $f(z) \approx f(z_0) + c\,(z - z_0)$ y

$$
\begin{aligned}
\int_\gamma f(z)\,dz &\approx \int_\gamma \big(f(z_0) + c\,(z - z_0)\big)\,dz \\
&= f(z_0) \int_\gamma dz + c \int_\gamma z \,dz - c \, z_0 \int_\gamma dz.
\end{aligned}
$$

La integral $\int_\gamma dz$ es la suma de todos los pasos. Si llamamos $z_0, z_1, \dots, z_n$ a los puntos por los que pasamos, con $z_n = z_0$ porque el camino es cerrado, el paso $k$ es $z_k - z_{k-1}$, así que

$$
\begin{aligned}
\int_\gamma dz &= (z_1 - z_0) + (z_2 - z_1) + \dots + (z_n - z_{n-1}) \\
&= z_n - z_0 = z_0 - z_0 = 0.
\end{aligned}
$$

Con $\int_\gamma z\,dz$ no podemos hacer lo mismo, porque lo que sumamos ya no son los pasos de $\gamma$, sino cada paso multiplicado por $z$. Pero si conseguimos encontrar un camino cerrado cuyos pasos sean $z\,dz$, podemos aplicar el mismo razonamiento de antes. 

Por cada paso $dz$ de $\gamma$, la función $z^2$ da un paso

$$
(z + dz)^2 - z^2 = 2z\,dz + dz^2.
$$

El paso es minúsculo, así que $dz^2$ es despreciable, por lo que cada $z\,dz$ es la mitad de un paso de $z^2$. Es decir,

$$
\begin{aligned}
\int_\gamma z\,dz &\approx \tfrac{1}{2}\big((z_1^2 - z_0^2) + (z_2^2 - z_1^2) + \dots + (z_n^2 - z_{n-1}^2)\big) \\
&= \tfrac{1}{2}\,(z_n^2 - z_0^2) = \tfrac{1}{2}\,(z_0^2 - z_0^2) = 0.
\end{aligned}
$$

Así, $\int_\gamma z\,dz = \int_\gamma dz = 0$, por lo que $\int_\gamma f(z)\,dz \approx 0$.

La integral $\int_\gamma f(z)\,dz$ no es exactamente $0$ porque $f(z) \approx f(z_0) + c\,(z - z_0)$ es solo una aproximación que solo funciona cerca de $z_0$. Pero si $\gamma$ es minúsculo, el error es mucho más pequeño que el área que encierra $\gamma$.

Si $f$ es holomorfa en $\gamma$ y en todo lo que encierra, podemos integrar alrededor de cualquier camino cerrado $\gamma$ dividiendo el interior en cuadrados minúsculos y dando la vuelta a cada uno en sentido antihorario, empezando y acabando en uno de sus vértices. Cada lado interior lo recorren dos cuadrados vecinos, uno en cada sentido, así que se cancelan, como los pasos de $\int_\gamma dz$, y solo quedan los lados de fuera, que forman $\gamma$. Es decir, la integral alrededor de $\gamma$ es la suma de las integrales alrededor de todos los cuadrados.

<figure>
  <img src="../assets/images/cauchy-riemann/cuadricula.svg" alt="El interior de un camino cerrado γ dividido en cuadrados minúsculos, cada uno recorrido en sentido antihorario. En rosa, un lado que comparten dos cuadrados vecinos: uno lo recorre hacia la derecha y el otro hacia la izquierda. Solo los lados de fuera, que forman γ, se recorren una vez.">
  <figcaption>Los lados interiores se recorren dos veces, una en cada sentido, y se cancelan. Solo queda γ.</figcaption>
</figure>

Cada una es mucho más pequeña que el área de su cuadrado, y las áreas de todos los cuadrados suman el área que encierra $\gamma$, así que la suma es mucho más pequeña que esa área. Al hacer los cuadrados cada vez más pequeños, la suma se acerca a $0$, pero la integral alrededor de $\gamma$ no cambia, así que tiene que ser $0$. Si $\gamma$ no está hecho de lados de cuadrados, los cuadrados del borde se recortan para seguir $\gamma$, pero el razonamiento es el mismo. 

Por tanto, tenemos el _teorema integral de Cauchy_, si $f$ es holomorfa en un camino cerrado $\gamma$ y en todo lo que encierra,

$$
\int_\gamma f(z)\,dz = 0.
$$