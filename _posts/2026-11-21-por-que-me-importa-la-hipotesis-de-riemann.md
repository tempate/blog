---
title: ¿Por qué me importa la hipótesis de Riemann?
date: 2026-11-21
---

Ayer Levent Alpöge dijo que había resuelto la hipótesis de Riemann con Claude.

Yo me enteré por WhatsApp mientras volvía de la uni y casi me caigo de la bici. No me lo podía creer. Mi madre y mi tía han venido a pasar el fin de semana a Viena, así que cuando llegué estaban en casa. Se lo expliqué como pude, pero no lo entendieron, o lo entendieron y no les importó. Para la gente fuera del universo matemático no es difícil de creer. Un teorema más. Les parece lo mismo que los problemas de Erdős o que Navier-Stokes. Pero no es lo mismo.

Aún estoy intentando entender mi reacción. Nunca me había pasado nada parecido. Cuando llegué a casa, el corazón me latía a mil y cada minuto tenía que dar bocanadas de aire para no ahogarme. El problema con el que yo, como tantos otros matemáticos, había soñado desde pequeño lo había demostrado Claude.

La primera vez que intenté entender la hipótesis de Riemann tendría como 17 años. Estaba en segundo de bachillerato y vi una explicación en un vídeo de YouTube. Cuando entré en la universidad, me leí varios libros sobre el tema y, como la mayoría de los estudiantes de matemáticas, me pasaba los viajes en bus de vuelta a casa soñando que la resolvía, sintiendo una ilusión difícil de explicar. 

Ahora hago un doctorado en lógica aplicada, que no tiene nada que ver con la hipótesis de Riemann, y aun así todo el mundo de mi entorno la conoce. Es el problema más difícil del mundo. Llevamos desde 1859 intentando resolverlo sin éxito. En 1900, Hilbert lo puso en su lista de los problemas más importantes, y en el 2000, el Instituto Clay ofreció un millón de dólares a quien lo resolviera.

Así por encima, la hipótesis de Riemann hace una predicción sobre la distribución de los números primos. Euler vio que la función

$$
\zeta(s) = 1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{4^s} + \dots
$$

se puede escribir como un producto con un factor por cada número primo,

$$
\zeta(s) = \frac{1}{1 - 2^{-s}} \cdot \frac{1}{1 - 3^{-s}} \cdot \frac{1}{1 - 5^{-s}} \cdot \dots.
$$

Riemann la extendió a los números complejos y predijo que todos sus ceros no triviales tienen parte real un medio. El primer paso para entender una función es entender sus ceros, así que, si la hipótesis de Riemann es cierta, entendemos dónde están todos los ceros de $\zeta$ y, con ello, la distribución de los primos.

En los últimos años, la comunidad matemática ha creado un lenguaje de programación para verificar teoremas. Se llama Lean, y la idea es que puedes escribir demostraciones y, si compilan, están bien. Usando Lean, la comunidad matemática también ha creado Mathlib, una librería con gran parte de las matemáticas que conocemos. El objetivo es escribir todas las matemáticas, desde Euclides hasta hoy, en Mathlib, para poder citar resultados ya conocidos y no tener que demostrar todo desde los axiomas.

A pesar de tener Lean y Mathlib, aún no sabemos si la demostración del otro problema del Milenio que la IA supuestamente ha resuelto, Navier-Stokes, está bien. Está formalizada en Lean, así que sabemos que no tiene errores, pero no sabemos si el teorema que demuestra es el original. Mathlib no tiene muchas de las definiciones que necesita Navier-Stokes, y si alguna está mal, se derrumba todo.

En cambio, de la demostración de la hipótesis de Riemann sí estamos seguros. Está formalizada en Lean, y Mathlib tiene todas las definiciones que necesita. Llevan años publicadas y las han revisado muchísimos matemáticos, así que no hay errores posibles. Las definiciones están bien y la demostración está bien. Hemos demostrado la hipótesis de Riemann.

Para mí, esto significa que la IA puede resolver cualquier problema. Ya no es IA. Es SIA, *superinteligencia artificial*.