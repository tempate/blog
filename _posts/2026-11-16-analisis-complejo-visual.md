---
title: Análisis Complejo Visual
date: 2026-11-16
---

Mi hermana está cursando su primera asignatura de análisis complejo. Ella odia el análisis, y la verdad es que no es difícil odiarlo. Es un coñazo. Todo está lleno de números irracionales, derivadas, integrales, fórmulas absurdas que memorizar y que cuesta entender. Todo es mucho más fácil en álgebra, donde los objetos son tangibles. Pero el análisis complejo es diferente.

No me acuerdo de cómo ni de por qué, pero mientras yo cursaba la asignatura de análisis complejo, me leí el mejor libro de matemáticas que he leído nunca, _Visual Complex Analysis_, de Tristan Needham. Me gustó tanto que hizo que la asignatura que más odiaba se convirtiera en mi asignatura favorita, y desde entonces, siempre pienso que odio el análisis real, pero adoro el análisis complejo. Hoy me gustaría intentar transmitirle ese amor a mi hermana.

## Multiplicar números complejos

Quiero empezar analizando la relación entre los números complejos y el plano. Un número complejo es un número $z = x + iy$, donde $x \in \mathbb{R}$ es la parte real de $z$ y $y \in \mathbb{R}$, la parte imaginaria. Podemos pensar en un número complejo $z$ como en una tupla $\langle x,y \rangle \in \mathbb{R}^2$ y dibujarlo en un plano cartesiano con la parte real en el eje X y la parte imaginaria en el eje Y.

<figure>
  <img src="../assets/images/analisis-complejo-visual/plano-complejo.svg" alt="Plano complejo con la parte real en el eje horizontal y la parte imaginaria en el vertical. Aparecen los puntos 2 + i, −1 + 2i, −3 − i y 1 − 2i, con líneas discontinuas hasta los ejes.">
  <figcaption>Algunos números complejos en el plano.</figcaption>
</figure>

La esencia del análisis complejo, y lo que lo diferencia del análisis vectorial, aparece en la multiplicación. Multiplicar un número complejo $z = x + iy$ por $i$ da $iz = -y + ix$, y convierte el punto $\langle x, y \rangle$ en $\langle -y, x \rangle$. Es decir, multiplicar por $i$ gira el plano. Por otro lado, multiplicar $z$ por un número real positivo, como $2$, da $2z$, y convierte el punto $\langle x, y \rangle$ en $\langle 2x, 2y \rangle$. Es decir, multiplicar por $2$ estira el plano.

Para entender esta idea mejor, podemos dibujar qué le pasa al plano. Basta con fijarnos en el cuadrado de vértices $0$, $1$, $1 + i$ e $i$, en gris, y ver a dónde lo lleva la multiplicación, en rosa.

<div class="figure-row">
<figure>
  <img src="../assets/images/analisis-complejo-visual/multiplicar-por-i.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por i, en rosa, con vértices 0, i, −1 + i y −1. El cuadrado rosa es el gris girado 90° en sentido antihorario.">
  <figcaption>Multiplicar por c = i gira el plano 90°.</figcaption>
</figure>
<figure>
  <img src="../assets/images/analisis-complejo-visual/multiplicar-por-2.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por 2, en rosa, con vértices 0, 2, 2 + 2i y 2i. El cuadrado rosa es el gris con el doble de lado.">
  <figcaption>Multiplicar por c = 2 estira el plano.</figcaption>
</figure>
</div>

Ahora podemos probar a multiplicar por otros números y ver qué pasa. Si multiplicamos $z$ por $-i$, el plano gira hacia el otro lado, en sentido horario. Y si multiplicamos $z$ por $1/2$, el plano se aplasta hacia el centro.

<div class="figure-row">
<figure>
  <img src="../assets/images/analisis-complejo-visual/multiplicar-por-menos-i.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por −i, en rosa, con vértices 0, −i, 1 − i y 1. El cuadrado rosa es el gris girado 90° en sentido horario.">
  <figcaption>Multiplicar por c = −i gira el plano −90°.</figcaption>
</figure>
<figure>
  <img src="../assets/images/analisis-complejo-visual/multiplicar-por-un-medio.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por 1/2, en rosa, con vértices 0, 1/2, 1/2 + i/2 e i/2. El cuadrado rosa es el gris con la mitad de lado.">
  <figcaption>Multiplicar por c = 1/2 aplasta el plano.</figcaption>
</figure>
</div>

¿Pero qué pasa si multiplicamos $z$ por un número complejo $c$ cualquiera? Para verlo, podemos empezar probando con los números complejos más sencillos, $1$ e $i$. El $1$ va a $c$, e $i$ va a $ic$, que es $c$ girado un cuarto de vuelta. Así que el cuadrado que forman $1$ e $i$ se convierte en otro cuadrado, girado y estirado. Y como

$$
c\,z = c\,(x + iy) = x \cdot c + y \cdot ic,
$$

el resto del plano les sigue. Así, multiplicar por $c$ gira el plano el ángulo que forma $c$ con el eje real, y lo estira $\lvert c \rvert$ veces, donde $\lvert c \rvert$ es la distancia de $c$ a $0$.

Por ejemplo, $1 + i$ forma un ángulo de 45° y tiene módulo $\sqrt{2}$, así que multiplicar por $1 + i$ gira el plano 45° y lo estira $\sqrt{2}$ veces.

<figure>
  <img src="../assets/images/analisis-complejo-visual/multiplicar-por-1-mas-i.svg" alt="El cuadrado de vértices 0, 1, 1 + i e i, en gris, y su imagen al multiplicar por c = 1 + i, en rosa, con vértices 0, 1 + i, 2i y −1 + i. El cuadrado rosa es el gris girado 45° y estirado.">
  <figcaption>Multiplicar por c = 1 + i lleva el cuadrado gris al rosa.</figcaption>
</figure>

Y por eso, multiplicar números complejos es girar y estirar (o aplastar).

## Ecuaciones de Cauchy-Riemann

Lo primero que se estudia en análisis es la derivada, pero para poder estudiar la derivada, tenemos que estudiar primero qué funciones podemos derivar. Podemos derivar una función $f: \mathbb{C} \to \mathbb{C}$ en un punto $z_0 \in \mathbb{C}$, y decimos que $f$ es _holomorfa_ en $z_0$ cuando

$$
\lim_{h \to 0} \frac{f(z_0 + h) - f(z_0)}{h} = c
$$

para algún $c \in \mathbb{C}$. En ese caso, decimos que la derivada de $f$ en $z_0$ es $c$, $f'(z_0) = c$.

Si despejamos la definición, obtenemos que $f$ es holomorfa en $z_0$ cuando, para $h$ pequeño,

$$
f(z_0 + h) \approx f(z_0) + c \, h,
$$

con un error mucho más pequeño que $h$.

Esta aproximación analiza cómo transforma $f$ los puntos cercanos a $z_0$. Hace zoom en $z_0$ y ve qué hace $f$, y lo que ve es que $f$ es holomorfa en $z_0$ si y solo si, cerca de $z_0$, $f$ equivale a multiplicar el desplazamiento $h$ por un número complejo. En la sección anterior vimos que multiplicar por un número complejo es equivalente a girar y estirar, así que $f$ es holomorfa cuando transforma un cuadrado pequeño alrededor de $z_0$ en otro cuadrado girado y estirado por $c$. Las funciones holomorfas, por tanto, preservan los ángulos allí donde $c \neq 0$. Si $c = 0$, el cuadrado se aplasta en un punto.

Para caracterizar cuándo una función $f$ es holomorfa, vamos a descomponer $f$ en dos funciones reales,

$$
f(x,y) = u(x,y) + i v(x,y),
$$

donde $u : \mathbb{R}^2 \to \mathbb{R}$ es la parte real de $f$ y $v : \mathbb{R}^2 \to \mathbb{R}$, la parte imaginaria. Ahora podemos tomar un cuadrado pequeño con un vértice en $z_0$ y analizar cómo lo transforma $f$. Supongamos que el cuadrado tiene vértices en $z_0$, $z_0 + \varepsilon$, $z_0 + i \varepsilon$ y $z_0 + \varepsilon + i \varepsilon$. El punto $z_0 + \varepsilon$ está desplazado de $z_0$ por la tupla $\langle \varepsilon, 0 \rangle$, así que para ver cómo lo transforma $f$, solo tenemos que centrarnos en el eje $X$. Al avanzar $\varepsilon$ en horizontal, la imagen por $f$ se mueve

$$
(\partial_x u + i\, \partial_x v)\, \varepsilon.
$$

El punto $z_0 + i \varepsilon$, sin embargo, está desplazado de $z_0$ por la tupla $\langle 0, \varepsilon \rangle$, así que para ver cómo lo transforma $f$, solo tenemos que centrarnos en el eje $Y$. Al avanzar $\varepsilon$ en vertical, la imagen por $f$ se mueve

$$
(\partial_y u + i\, \partial_y v)\, \varepsilon.
$$

<figure>
  <img src="../assets/images/analisis-complejo-visual/cuadrado-holomorfo.svg" alt="A la izquierda, en gris, un cuadrado pequeño con vértices en 0, ε e iε. A la derecha, en rosa, su imagen por f: otro cuadrado con un vértice en f(0), girado y estirado, cuyos lados son (∂ₓu + i∂ₓv)ε y (∂ᵧu + i∂ᵧv)ε y forman un ángulo recto.">
</figure>

Antes hemos dicho que $f$ es holomorfa cuando, al hacer zoom, gira y estira los puntos. Pero girar y estirar solo puede girar el cuadrado y cambiar su tamaño. No lo puede deformar. Así que $f$ es holomorfa si y solo si transforma el cuadrado en otro cuadrado. El lado vertical del nuevo cuadrado entonces tiene que ser el lado horizontal girado 90°, y como multiplicar por $i$ es girar 90°, tenemos que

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

En análisis complejo, sin embargo, hay muchos caminos posibles entre $a$ y $b$, y la integral puede cambiar según el camino, así que para integrar $f$ entre $a$ y $b$ tenemos que elegir uno. Un _camino_ entre $a$ y $b$ es una función continua $\gamma: [0,1] \to \mathbb{C}$ tal que $\gamma(0) = a$ y $\gamma(1) = b$. Para integrar $f$ por un camino $\gamma$, podemos hacer lo mismo que en análisis real, dividir el camino en pasos minúsculos $dz$ y sumar $f(z)\,dz$ en cada paso.

Vamos a empezar por la integral más sencilla, la integral de $f$ por un camino cerrado $\gamma$, que empieza y acaba en un punto $z_0$, cuando $f$ es holomorfa en el camino y en su interior.

<figure>
  <img src="../assets/images/analisis-complejo-visual/camino-cerrado.svg" alt="Un camino cerrado γ que da la vuelta en sentido antihorario y empieza y acaba en un punto z₀, γ(0) = γ(1) = z₀. En otro punto z del camino sale un paso dz a lo largo de γ. En rosa, las flechas f(z₀), en z₀, y f(z), en z.">
  <figcaption>En cada punto z del camino γ damos un paso dz y sumamos f(z) dz.</figcaption>
</figure>

Como $f$ es holomorfa en $z_0$, por la sección anterior sabemos que, cerca de $z_0$, $f$ equivale a multiplicar por $c = f'(z_0)$. Es decir, cerca de $z_0$, $f(z) \approx f(z_0) + c\,(z - z_0)$, y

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

La integral $\int_\gamma f(z)\,dz$ no es exactamente $0$ porque $f(z) \approx f(z_0) + c\,(z - z_0)$ es una aproximación que solo funciona cerca de $z_0$. Pero si $\gamma$ es minúsculo, el error es mucho más pequeño que el área que encierra $\gamma$.

Si $f$ es holomorfa en $\gamma$ y en todo lo que encierra, podemos integrar alrededor de cualquier camino cerrado $\gamma$ dividiendo el interior en cuadrados minúsculos y dando la vuelta a cada uno en sentido antihorario, empezando y acabando en uno de sus vértices. Cada lado interior lo recorren dos cuadrados vecinos, uno en cada sentido, así que se cancelan, como los pasos de $\int_\gamma dz$, y solo quedan los lados de fuera, que forman $\gamma$. Es decir, la integral alrededor de $\gamma$ es la suma de las integrales alrededor de todos los cuadrados.

<figure>
  <img src="../assets/images/analisis-complejo-visual/cuadricula.svg" alt="El interior de un camino cerrado γ dividido en cuadrados minúsculos, cada uno recorrido en sentido antihorario. En rosa, un lado que comparten dos cuadrados vecinos: uno lo recorre hacia la derecha y el otro hacia la izquierda. Solo los lados de fuera, que forman γ, se recorren una vez.">
  <figcaption>Los lados interiores se recorren dos veces, una en cada sentido, y se cancelan. Solo queda γ.</figcaption>
</figure>

La integral alrededor de cada cuadrado es mucho más pequeña que su área, y las áreas de todos los cuadrados suman el área que encierra $\gamma$, así que la suma es mucho más pequeña que esa área. Al hacer los cuadrados cada vez más pequeños, la suma se acerca a $0$, pero la integral alrededor de $\gamma$ no cambia, así que tiene que ser $0$. Si $\gamma$ no está hecho de lados de cuadrados, los cuadrados del borde se recortan para seguir $\gamma$, pero el razonamiento es el mismo.

Por tanto, llegamos al _teorema integral de Cauchy_: si $f$ es holomorfa en un camino cerrado $\gamma$ y en todo lo que encierra,

$$
\int_\gamma f(z)\,dz = 0.
$$

## Campo de Pólya

Para entender las integrales visualmente, tenemos que dar un paso atrás. Hasta ahora hemos pensado en las funciones complejas como movimientos de puntos en un plano, pero también podemos pensar en ellas como conjuntos de vectores. Un vector puede representar una velocidad, así que podemos pensar en una función compleja como en la corriente de un río. Formalmente, el _campo vectorial_ de $f$ es el conjunto de vectores que van de $z$ a $z + f(z)$. El campo vectorial es complicado de dibujar. Para que sea más fácil, dibujamos todas las flechas con el mismo módulo, aunque perdamos la velocidad del agua.

<div class="figure-row">
<figure>
  <img src="../assets/images/analisis-complejo-visual/campo-z-mas-1.svg" alt="Campo vectorial de f(z) = z + 1 con todos los vectores de longitud uno. Cada flecha empieza en z y apunta en la dirección de f(z).">
  <figcaption>Campo vectorial de f(z) = z + 1.</figcaption>
</figure>
<figure>
  <img src="../assets/images/analisis-complejo-visual/campo-iz.svg" alt="Campo vectorial de f(z) = iz con todos los vectores de longitud uno. Las flechas giran alrededor de 0 en sentido antihorario.">
  <figcaption>Campo vectorial de f(z) = iz.</figcaption>
</figure>
</div>

Ahora podemos intentar estudiar las funciones complejas a partir de sus dibujos.
La corriente que hay en un punto $z_0 \in \mathbb{C}$ es un vector $F = P + iQ$.
Si damos desde $z_0$ un paso minúsculo $dz = dx + i\,dy$, ¿cuánta agua pasa a lo largo de $dz$? ¿Y cuánta lo atraviesa?

Vamos a empezar por el caso más fácil. Supongamos que la corriente va hacia la derecha con velocidad $1$, es decir, $F = 1$. A lo largo de $dz$ pasa tanta agua como avanzamos hacia la derecha, $dx$, y lo atraviesa tanta como subimos, $dy$. Así que el agua que pasa a lo largo de $dz$ y la que lo atraviesa son la parte real y la parte imaginaria de $dz$.

<div class="figure-row">
<figure>
  <img src="../assets/images/analisis-complejo-visual/paso-lejos.svg" alt="Campo vectorial de f(z) = 1: todas las flechas rosas apuntan hacia la derecha. En negro, un paso pequeño dz que sube en diagonal.">
  <figcaption>Campo vectorial de f(z) = 1 y un paso dz.</figcaption>
</figure>
<figure>
  <img src="../assets/images/analisis-complejo-visual/paso.svg" alt="Flechas rosas que van hacia la derecha, la corriente, y un paso dz en gris que sube en diagonal. Con líneas discontinuas se marca lo que avanza hacia la derecha, dx, y lo que sube, dy.">
  <figcaption>De cerca, el agua pasa dx a lo largo del paso y lo atraviesa dy.</figcaption>
</figure>
</div>

Ahora podemos pensar en una función cualquiera.
Si la corriente es $F = P + iQ$, lo más fácil es girar el dibujo hasta que $F$ apunte hacia la derecha.
El vector $\overline{F} = P - iQ$ es $F$ reflejado con respecto al eje X, así que $F \cdot \overline{F}$ cancela los ángulos y apunta a la derecha. Para que gire todo el dibujo, y no solo la corriente, tenemos que multiplicar también $dz$ por $\overline{F}$.

<div class="figure-row">
<figure>
  <img src="../assets/images/analisis-complejo-visual/conjugado-lejos.svg" alt="Campo vectorial constante F = 1 + i: todas las flechas rosas suben en diagonal hacia la derecha. En negro, un paso pequeño dz que sube inclinado hacia la izquierda.">
  <figcaption>Campo vectorial de f(z) = 1 + i y un paso dz.</figcaption>
</figure>
<figure>
  <img src="../assets/images/analisis-complejo-visual/conjugado-girado.svg" alt="El mismo campo vectorial, multiplicado por el conjugado de F y por tanto girado 45 grados en sentido horario: los ejes no cambian, pero todas las flechas rosas apuntan hacia la derecha. En negro, el paso girado, F̅ dz, que sube inclinado hacia la derecha.">
  <figcaption>El mismo dibujo multiplicado por F̅.</figcaption>
</figure>
</div>

Como $\overline{F}$ tiene el mismo módulo que $F$, también estira $dz$ tanto como de rápida va la corriente. Así que el agua que pasa a lo largo de $dz$ y la que lo atraviesa son la parte real y la parte imaginaria de $\overline{F}\,dz$.

La integral $\int_\gamma f(z)\,dz$ suma $f(z)\,dz$ en cada paso, así que, para que cada $f(z)\,dz$ sea un $\overline{F}\,dz$, la corriente en cada punto $z$ tiene que ser $F = \overline{f(z)}$. Por eso, en vez del campo vectorial de $f$, dibujamos el de $\overline{f}$, que tiene en cada punto $z$ un vector de $z$ a $z + \overline{f(z)}$. Este campo vectorial se llama el _campo de Pólya_ de $f$.

<div class="figure-row">
<figure>
  <img src="../assets/images/analisis-complejo-visual/polya-z-mas-1.svg" alt="Campo de Pólya de f(z) = z + 1, es decir, el campo del conjugado de f(z), con todos los vectores de longitud uno. Las flechas se alejan de −1 en horizontal y se acercan en vertical.">
  <figcaption>Campo de Pólya de f(z) = z + 1.</figcaption>
</figure>
<figure>
  <img src="../assets/images/analisis-complejo-visual/polya-iz.svg" alt="Campo de Pólya de f(z) = iz, es decir, el campo del conjugado de f(z), con todos los vectores de longitud uno. Las flechas forman un punto de silla en 0.">
  <figcaption>Campo de Pólya de f(z) = iz.</figcaption>
</figure>
</div>

El campo de Pólya tiene muchas ventajas, pero la más evidente tiene que ver con la integral. Por cómo lo hemos construido, la parte real de $\int_\gamma f(z)\,dz$ es el agua del campo de Pólya que pasa a lo largo de $\gamma$, y la parte imaginaria, el agua que lo atraviesa.

Por ejemplo, el campo de Pólya de $f(z) = 1$ es $\overline{1} = 1$, así que el agua va hacia la derecha a la misma velocidad en todas partes. Si $\gamma$ es un camino cerrado, el agua entra en lo que encierra por la izquierda y sale por la derecha, y como la corriente es igual en todas partes, sale tanta como entra. Así que el agua que atraviesa $\gamma$ es $0$. Al dar la vuelta en sentido antihorario, por abajo vamos hacia la derecha y la corriente nos empuja, y por arriba vamos hacia la izquierda y nos frena lo mismo. Así que el agua que pasa a lo largo de $\gamma$ también es $0$, y $\int_\gamma 1\,dz = 0$, como ya vimos al demostrar el teorema integral de Cauchy.

<figure>
  <img src="../assets/images/analisis-complejo-visual/polya-camino-uno.svg" alt="Campo de Pólya de f(z) = 1: todas las flechas rosas apuntan hacia la derecha. Un camino cerrado γ alrededor de 0, recorrido en sentido antihorario. El agua entra en γ por la izquierda y sale por la derecha.">
  <figcaption>Campo de Pólya de $f(z) = 1$ y un camino cerrado $\gamma$.</figcaption>
</figure>

Para generalizar esta idea a cualquier función, tenemos que hablar de la divergencia y del rotacional del campo de Pólya. La _divergencia_ de mide la diferencia entre el agua que entra y el agua que sale de cada región. Una región en la que entra más agua de la que sale es un _pozo_, y una de la que sale más de la que entra es una _fuente_. El _rotacional_ mide cuánto gira el agua de una región, y una región en la que el agua gira más en un sentido que en otro es un _remolino_. 

<figure>
  <img src="../assets/images/analisis-complejo-visual/polya-camino.svg" alt="Campo de Pólya de f(z) = z + 1, con todos los vectores de longitud uno, y un camino cerrado γ alrededor de −1 recorrido en sentido antihorario. Las flechas rosas entran en γ por arriba y por abajo y salen por la izquierda y por la derecha.">
  <figcaption>Campo de Pólya de $f(z)$ y un camino cerrado $\gamma$.</figcaption>
</figure>

Ahora podríamos calcular la divergencia y el rotacional del campo de Pólya, pero para no desviarnos demasiado del tema, os voy a pedir que me creáis: son $\operatorname{div} \overline{f} = \partial_x u - \partial_y v$ y $\operatorname{rot} \overline{f} = - \partial_x v - \partial_y u$. Las ecuaciones de Cauchy-Riemann dicen que $f$ es holomorfa si y solo si $\partial_x u = \partial_y v$ y $\partial_x v = -\partial_y u$, por lo que en las regiones en las que $f$ es holomorfa, $\operatorname{div} \overline{f} = \operatorname{rot} \overline{f} = 0$, es decir, no hay ni fuentes ni pozos ni remolinos. Así, si $f$ es holomorfa en un camino cerrado $\gamma$ y en todo lo que encierra, dentro de $\gamma$ no hay fuentes ni pozos, por lo que entra tanta agua en $\gamma$ como sale, pero tampoco hay remolinos, por lo que el agua que pasa a lo largo de $\gamma$ se cancela, y 

$$
\int_\gamma f(z)\,dz = 0.
$$
