---
icon: loveseat
cover: ../.gitbook/assets/2e7a7c34b0fe8b574f6cd3af5332f469.gif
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

# Banco paramétrico con Grasshopper

Para realizar este ejercicio, el objetivo fue diseñar y fabricar un banco utilizando Grasshopper. Como punto de partida, busqué un tutorial en YouTube que me sirviera de guía para desarrollar el modelo. En este caso, encontré un video en el que se utiliza una esfera como base para generar la forma de un banco, por lo que decidí seguir ese procedimiento y adaptarlo para realizar mi propio diseño.

{% stepper %}
{% step %}
### <mark style="color:$info;">**Modelado en Grasshopper**</mark>

{% embed url="https://youtu.be/gJ3KB0IY9pk?si=3jUV9mcty-_alDdX" %}
Video de referencia
{% endembed %}

Primero, busqué un video en YouTube que explicara cómo realizar el diseño del banco a partir de una esfera. A partir de este tutorial, fui siguiendo los pasos para preparar el archivo y construir el modelo utilizando Grasshopper.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmmZfqI6qWYrsfAE2fZxj%2Fuploads%2Fd2vC3RODVOeoXk2E9Cms%2FVideo%20Project%2043.mp4?alt=media&token=f3c6ada2-65e5-4c73-9f30-b30d46d91837" %}
Parte 1 del proceso de modelado
{% endembed %}

Una vez terminado el modelado, pasé el diseño a un dibujo 2D para prepararlo para el corte CNC.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Preparación del archivo 2D**</mark>

Con el dibujo 2D ya generado, revisé las líneas para eliminar aquellas que se encontraban superpuestas y corregí algunos detalles. También verifiqué que los vectores estuvieran correctamente unidos, de manera que el archivo quedara listo para generar las trayectorias de corte.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmmZfqI6qWYrsfAE2fZxj%2Fuploads%2FntPBOTygqjwmJEdYMSpn%2FVideo%20Project%2043%20(1).mp4?alt=media&token=c3485a81-e22d-4896-9dda-24bc9e8f7537" %}
Parte 2 del proceso de modelado
{% endembed %}

Después, organicé todas las piezas dentro de una hoja A3. Para este trabajo, utilicé un área total de madera de **36 × 42 cm**, agregando aproximadamente 6 cm al espacio de la hoja para contar con un margen adicional y evitar posibles problemas durante el corte.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Preparación del material**</mark>

Para realizar el corte, utilizamos una placa de MDF de 6 mm de espesor. Como la plancha que teníamos era demasiado grande para trabajar directamente con ella, fue necesario cortarla previamente para obtener el área que necesitábamos.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.41.06 PM.jpeg" alt=""><figcaption></figcaption></figure></div>

Esta parte la realizamos entre dos personas, con ayuda de Vero, utilizando una caladora para dimensionar la placa y dejarla lista para colocarla en la máquina.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Preparación de la máquina y cambio de fresa**</mark>

Para este trabajo, fue necesario cambiar la fresa que veníamos utilizando en los ejercicios anteriores. En lugar de la fresa de 1/4 de pulgada, utilizamos una de 1/8 de pulgada, que tiene un diámetro de **3,175 mm**.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.45.24 PM.jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.45.28 PM.jpeg" alt=""><figcaption></figcaption></figure></div>

Una vez realizado el cambio, fijamos la placa de MDF a la cama de sacrificio utilizando tornillos y preparamos la máquina para comenzar el mecanizado.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Configuración en VCarve y calibración**</mark>

Al igual que en los ejercicios anteriores, utilizamos VCarve para configurar las trayectorias de mecanizado. Seleccionamos la fresa que habíamos colocado en la máquina y ajustamos las operaciones necesarias para realizar el corte de las piezas.

Al principio, cuando intentamos iniciar el perfilado, notamos que la máquina se desplazaba fuera de su área de trabajo. Volvimos a realizar el seteo de los ejes X, Y y Z para comprobar si el problema estaba relacionado con el origen, pero, incluso después de repetir el procedimiento, la máquina seguía presentando el mismo inconveniente.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.43.38 PM.jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.43.37 PM (1).jpeg" alt=""><figcaption></figcaption></figure></div>

Finalmente, nos dimos cuenta de que, después de cambiar la fresa, también era necesario realizar un reseteo de la máquina. Una vez que hicimos esto, volvió a trabajar con normalidad y se mantuvo dentro del área de trabajo.

Este fue un detalle importante que aprendí durante el proceso, ya que es necesario tener en cuenta el reseteo de la máquina cuando se realiza un cambio de fresa.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Ejecución del fresado CNC**</mark>

Una vez solucionado el inconveniente, volvimos a revisar las configuraciones de las trayectorias, tanto para las perforaciones como para el perfilado de las piezas. También agregamos los _tabs_ o pestañas de sujeción, que en el taller llamamos «huesitos», para evitar que las piezas se desprendieran o se movieran durante el mecanizado.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmmZfqI6qWYrsfAE2fZxj%2Fuploads%2FhAgBzIFyTDM7zMSQqHXw%2FWhatsApp%20Video%202026-11-30%20at%209.47.18%20PM.mp4?alt=media&token=52816425-64ef-435d-8c04-f905969c458b" %}

Con todas las configuraciones listas, iniciamos el fresado CNC. Durante este proceso, nos dimos cuenta de que la nivelación de la placa no era completamente uniforme, por lo que algunas partes no llegaron a cortarse correctamente en la primera pasada.

Para solucionar esto, realizamos una segunda pasada, aumentando la profundidad de fresado para que la herramienta pudiera terminar de cortar las zonas que habían quedado sin desprenderse.
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Retiro de las piezas y acabado**</mark>

Una vez terminado el mecanizado, retiramos los tornillos que sujetaban la placa a la cama de sacrificio, utilizando nuevamente el taladro. Sin embargo, algunas piezas no se desprendieron con facilidad, por lo que utilicé una sierrita para terminar de separarlas.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.47.23 PM.jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.47.23 PM (1).jpeg" alt=""><figcaption></figcaption></figure></div>

Después, lijé los bordes y las zonas que presentaban imperfecciones, eliminando también los restos de material de las pestañas de sujeción. Finalmente, fui encastrando las piezas para armar el banco.

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmmZfqI6qWYrsfAE2fZxj%2Fuploads%2FVfE3tJ7LFtoqIxJQMDhE%2FWhatsApp%20Video%202026-11-30%20at%209.47.26%20PM.mp4?alt=media&token=49ae654a-23ff-44a8-98db-d95828d6e7ce" %}

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.47.23 PM (2).jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.47.26 PM.jpeg" alt=""><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### <mark style="color:$primary;">**Resultado final**</mark>

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmmZfqI6qWYrsfAE2fZxj%2Fuploads%2FxtUjc0AQdhUItK51b6GA%2FVideo%20Project%2043%20(2).mp4?alt=media&token=be976292-b9f4-4168-ad59-e4396b609f7e" %}

Una vez terminado el lijado y el encastre de todas las piezas, obtuve el banco diseñado inicialmente en Grasshopper. Este ejercicio me permitió trabajar con el diseño paramétrico y llevar un modelo digital a una pieza física mediante el fresado CNC, además de aprender a solucionar algunos inconvenientes que surgieron durante la preparación y el mecanizado.

<div><figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.52.40 PM.jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.52.41 PM (1).jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/WhatsApp Image 2026-11-30 at 9.52.41 PM.jpeg" alt=""><figcaption></figcaption></figure></div>
{% endstep %}
{% endstepper %}
