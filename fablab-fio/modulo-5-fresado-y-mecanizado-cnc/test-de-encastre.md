---
icon: puzzle-piece
cover: ../.gitbook/assets/descarga (1) (1).gif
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

# Test de Encastre

La prueba de encastre consiste en realizar cortes y uniones entre diferentes piezas para comprobar qué tan bien se ajustan entre sí. Este ejercicio permite observar la precisión de la máquina y trabajar con las medidas y tolerancias necesarias para conseguir una unión firme entre las piezas.

{% stepper %}
{% step %}
### <mark style="color:$primary;">**Búsqueda y selección del encastre**</mark>

Para comenzar, busqué referentes de encastres realizados en pasantías anteriores, con la idea de conocer diferentes tipos de uniones y ver cómo se habían preparado los archivos para el mecanizado.

Entre los trabajos que encontré, me llamó la atención uno realizado por Nazarena Sosa, por lo que decidí utilizar su diseño como referencia para mi prueba. Descargué el archivo desde su GitBook y lo abrí en Rhinoceros para revisar que estuviera todo correcto, comprobar las medidas y verificar que las líneas estuvieran bien definidas.

{% embed url="https://naza-sosa.gitbook.io/portfolio-personal/fresadora-cnc/fresadora-cnc/diseno-de-prueba-de-encastre-con-la-router-cnc-prsalpha" %}
Referencia de pasantía anterior utilizada en este trabajo&#x20;
{% endembed %}

<div data-with-frame="true"><figure><img src="../.gitbook/assets/images.jpg" alt=""><figcaption></figcaption></figure></div>

{% file src="../.gitbook/assets/test_encastre_dovetail.dxf" %}

El tipo de unión que elegí fue el **Asymmetrical Dovetail Keys**, un encastre de cola de milano asimétrica. Este tipo de unión se caracteriza por sus lados inclinados, que permiten que las piezas queden trabadas entre sí y formen una conexión firme.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Preparación del archivo en Rhinoceros**</mark>

Una vez abierto el archivo, revisé las dimensiones y la disposición de las piezas para asegurarme de que estuvieran correctamente preparadas para el mecanizado.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption><p>Medidas totales del encastre para la placa de madera a utilizar</p></figcaption></figure></div>

También verifiqué que los vectores estuvieran bien unidos y que no hubiera líneas sueltas que pudieran generar problemas al momento de calcular los recorridos en VCarve.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Preparación del material**</mark>

Para realizar esta prueba utilicé MDF de **10 mm de espesor**. Primero corté la placa con una caladora, dejando el espacio necesario para trabajar con todas las piezas del diseño.

<figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.37.39 PM (1).jpeg" alt=""><figcaption></figcaption></figure>

Luego preparé el material para colocarlo sobre la cama de sacrificio de la router CNC.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Preparación de la máquina**</mark>

Con el material cortado, lo coloqué sobre la cama de sacrificio y lo fijé utilizando tornillos y un taladro.

Después encendimos la máquina y realizamos nuevamente el proceso de calibración, estableciendo los puntos de origen de los ejes X, Y y Z. De esta manera, dejamos definida la posición desde donde comenzaría a trabajar la fresadora.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Configuración en VCarve**</mark>

Una vez preparada la máquina, abrí el archivo en VCarve y configuré las dimensiones del material y la posición de trabajo. Luego seleccioné los vectores según las operaciones que necesitaba realizar.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.38.44 PM.jpeg" alt=""><figcaption><p>Selección de vectores para asignarle cada proceso</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.38.46 PM.jpeg" alt=""><figcaption><p>Selección del proceso a realizar </p></figcaption></figure></div>

En esta prueba utilicé una fresa **End Mill de 6,35 mm (1/4 de pulgada)**.

Una de las modificaciones que realicé fue un rebaje de 5 mm en las piezas que iban a encastrarse y también en las placas rectangulares donde se introducirían. Esto lo hice para conseguir que las piezas pudieran unirse correctamente y quedaran al mismo nivel.

Para realizar este rebaje utilicé una operación de vaciado o _Pocket_, mientras que para separar las piezas del material utilicé el perfilado de contorno.

**Parámetros utilizados:**

| Parámetro              | Valor                |
| ---------------------- | -------------------- |
| Material               | MDF                  |
| Espesor                | 10 mm                |
| Fresa                  | End Mill de 6,35 mm  |
| Cutting Parameters     | 40 %                 |
| Cutting Depth          | 10,2 mm              |
| Profundidad del rebaje | 5 mm                 |
| Posición del perfilado | Exterior de la línea |
| Feed Units             | mm/min               |
| Feed Rate              | 13.200               |

También agregué algunos _Tabs_ (puentes de sujeción) en diferentes partes del recorrido. Estos pequeños puentes permiten que las piezas permanezcan sujetas al material mientras se realiza el corte, evitando que se desprendan o se muevan antes de que termine el mecanizado.

Por último, calculé los recorridos y revisé el _Preview_ para comprobar que las operaciones estuvieran correctamente configuradas.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Ejecución del mecanizado**</mark>

Con todas las configuraciones listas, iniciamos el proceso de mecanizado. Al igual que en la prueba anterior, fuimos realizando las operaciones según los vectores seleccionados y los archivos correspondientes.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmmZfqI6qWYrsfAE2fZxj%2Fuploads%2FpVxb2m2xfOETIEC9nzjQ%2FWhatsApp%20Video%202026-11-30%20at%209.39.10%20PM.mp4?alt=media&token=7723adb4-d36e-4bb6-9fac-27a9774a8d9e" %}

La máquina realizó los rebajes y luego los cortes de las piezas, siguiendo los recorridos establecidos en VCarve.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Retiro de las piezas y acabado**</mark>

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.39.55 PM.jpeg" alt=""><figcaption><p>Retiramos la pieza</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.39.55 PM (2).jpeg" alt=""><figcaption><p>Golpeamos la placa para quitar los cortes</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.39.57 PM.jpeg" alt=""><figcaption><p>Nos ayudamos de una sierra para retirar los que quedaron</p></figcaption></figure></div>

Una vez terminado el mecanizado, retiré la placa de la cama de sacrificio. Para separar las piezas, fui dando pequeños golpes sobre la madera hasta conseguir desprenderlas. Algunas partes que todavía permanecían sujetas las retiré con ayuda de una sierra.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.39.56 PM.jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.22 PM.jpeg" alt=""><figcaption><p>Herramientas utilizadas para el acabado </p></figcaption></figure></div>

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.22 PM (2).jpeg" alt=""><figcaption><p>Antes</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.23 PM (1).jpeg" alt=""><figcaption><p>Después</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.43 PM (2).jpeg" alt=""><figcaption><p>Antes</p></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.43 PM (1) (1).jpeg" alt=""><figcaption><p>Después</p></figcaption></figure></div>

Después, lijé las piezas para eliminar los restos de material, retirar las marcas de los Tabs y corregir algunas pequeñas imperfecciones que quedaron del corte.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Resultado final**</mark>

Finalmente, realicé el armado de las piezas para comprobar cómo encajaban entre sí, al principio las piezas no encajaban del todo por lo que tuve que utilizar la fuerza con un martillo para poder encastrar lo más que se pueda.&#x20;

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.44 PM (1) (1).jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.44 PM (2) (1).jpeg" alt=""><figcaption></figcaption></figure></div>

El resultado fue bastante bueno, ya que las uniones quedaron firmes y las piezas se ajustaron correctamente, logrando una estructura bien unificada.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.45 PM (1).jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.40.45 PM (2) (1).jpeg" alt=""><figcaption></figcaption></figure></div>
{% endstep %}
{% endstepper %}

