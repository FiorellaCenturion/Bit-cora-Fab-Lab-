---
icon: route
cover: ../.gitbook/assets/1cefd2bbae28ad1949034b65edc7e39d.gif
coverY: 0
coverHeight: 700
layout:
  width: default
  cover:
    visible: true
    size: full
    mask: radial
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Test de velocidad y precisión

El test de velocidad y precisión es una prueba que se realiza para comprobar cómo trabaja la fresadora CNC y qué tan precisos son los resultados. A través de este ejercicio podemos probar diferentes operaciones, como perforados y perfilados, y observar cómo responde la máquina según los parámetros que configuramos.

{% stepper %}
{% step %}
### <mark style="color:$primary;">**Preparación del archivo**</mark>

Para comenzar, descargué el archivo de prueba desde la página [CNC Router Performance Test File](https://am.co.za/router/test), que ya se encontraba en formato DXF. Luego lo abrí en Rhinoceros para realizar algunas modificaciones.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (12).png" alt=""><figcaption><p>Modificaciones realizadas en el archivo original descargado.</p></figcaption></figure></div>

En mi caso, agregué una estrella al diseño original y algunos círculos en las puntas y en el centro. La idea era probar tanto el perforado como el perfilado de la máquina.

También revisé que todas las líneas estuvieran correctamente unidas para evitar problemas al momento de realizar los recorridos. Otro punto importante fue tener en cuenta el diámetro de la fresa que íbamos a utilizar, de 1/4 de pulgada (6,35 mm), especialmente para definir las dimensiones de los perforados y por último, ajusté el diseño para trabajar dentro de un área de 15 × 15 cm.

{% file src="../.gitbook/assets/test cnc.fiorella.3dm" %}
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Preparación del material**</mark>

Una vez listo el archivo, pasé a preparar la madera que iba a utilizar. En este caso, trabajé con una placa de 20 × 20 cm y 10 mm de espesor, que corté previamente con una caladora.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.37.05 PM (1).jpeg" alt=""><figcaption><p>Marcamos la parte a cortar</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.37.31 PM (3).jpeg" alt=""><figcaption><p>Utilizamos el sargento para fijar nuestra placa a la hora de cortar</p></figcaption></figure></div>

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.38.36 PM (3).jpeg" alt=""><figcaption><p>Guiándonos de las líneas trazadas cortamos con la caladora</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.37.31 PM.jpeg" alt=""><figcaption><p>Finalmente obtenemos la pieza de madera para realizar el fresado </p></figcaption></figure></div>

Después, coloqué la placa sobre la cama de sacrificio de la router CNC y la fijé utilizando tornillos y un taladro, asegurándome de que quedara bien sujeta para evitar movimientos durante el mecanizado.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Preparación de la máquina**</mark>

Con el material ya colocado, encendimos la máquina y preparamos la fresadora desde el programa de control de la CNC. Primero, levantamos el cabezal para facilitar la preparación de la herramienta y luego establecimos los puntos de origen de los ejes X, Y y Z.

<figure><img src="../.gitbook/assets/tile-software.webp" alt=""><figcaption><p>Con el sofware de la Shopbot ajustamos los <strong>ejes Z,X e Y</strong></p></figcaption></figure>

Estos puntos nos permiten indicarle a la máquina desde dónde debe comenzar a trabajar y cuál es la posición inicial de la fresa respecto al material.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Configuración en VCarve**</mark>

Una vez preparada la máquina, abrí el archivo en VCarve para configurar las operaciones que iba a realizar.

Primero seleccioné los círculos para asignarles la operación de perforado y luego seleccioné las líneas y las demás formas para realizar el perfilado. Después, elegí la fresa de 1/4 de pulgada (6,35 mm) y configuré los parámetros de trabajo.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.43.30 PM.jpeg" alt=""><figcaption><p>Seleccionamos los vectores para asignarle cada proceso</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.43.28 PM.jpeg" alt=""><figcaption><p>Editamos cada perfil según el proceso que queremos realizar y lo vamos guardando</p></figcaption></figure></div>

Los valores que utilicé fueron los siguientes:

| **Parámetros**     | **Valor**                      |
| ------------------ | ------------------------------ |
| Fresa              | 1/4" (6,35 mm)                 |
| Cutting Parameters | 40 %                           |
| Feed Units         | Milímetros por minuto (mm/min) |
| Feed Rate          | 13.200                         |

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.43.37 PM.jpeg" alt=""><figcaption><p>Seleccionamos la fresa</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.43.32 PM.jpeg" alt=""><figcaption><p>Editamos los parámetros de perforado y perfilado</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.43.29 PM.jpeg" alt=""><figcaption><p>Chequeamos el preview de como va a trabajar la máquina cada perfl</p></figcaption></figure></div>

Una vez configuradas las operaciones, calculé los recorridos y revisé el _Preview_ para ver cómo iba a trabajar la máquina antes de iniciar el mecanizado.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Ejecución del mecanizado**</mark>

Con el archivo y los parámetros listos, iniciamos el trabajo en la máquina. La fresadora comenzó a realizar las operaciones de perforado y perfilado siguiendo los recorridos que habíamos preparado en VCarve.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmmZfqI6qWYrsfAE2fZxj%2Fuploads%2FpYqhkDQDmcVt1A11sTnn%2FWhatsApp%20Video%202026-11-30%20at%209.38.18%20PM.mp4?alt=media&token=6e4aaa72-7320-4903-ab7f-82c06752d333" %}

De esta manera, pudimos observar cómo trabajaba la máquina y cómo respondía durante las diferentes operaciones del test.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Retiro del material y resultado final**</mark>

Cuando terminó el mecanizado, retiré los tornillos que sujetaban la placa a la cama de sacrificio utilizando nuevamente el taladro. Después, con ayuda de una caladora, corté el excedente de madera que había quedado alrededor de la pieza y por último fui lijando las imperfecciones que quedaban en la pieza para dejarla totalmente limpia.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.38.41 PM (1).jpeg" alt=""><figcaption><p>Cortamos el exdente del material </p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.46 PM.jpeg" alt=""><figcaption><p>Imperfecciones que lijamos</p></figcaption></figure></div>

Finalmente, obtuve el resultado del test de velocidad y precisión, en el que pude probar las operaciones de perforado y perfilado y observar el funcionamiento de la router CNC.

<figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.56 PM.jpeg" alt=""><figcaption><p>Resultado final de nuestro test</p></figcaption></figure>
{% endstep %}
{% endstepper %}
