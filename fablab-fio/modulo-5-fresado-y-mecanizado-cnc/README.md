---
icon: star
cover: ../.gitbook/assets/descarga (4).gif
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

# Módulo 5 • Fresado y mecanizado CNC

El fresado CNC es un proceso de fabricación digital que permite transformar un diseño realizado en computadora en una pieza física mediante la eliminación de material. Para realizar este proceso se utiliza una herramienta de corte giratoria, llamada fresa, que va retirando material de una pieza hasta conseguir la forma deseada.

CNC significa _**Computer Numerical Control**_**, o Control Numérico por Computadora.** Esto quiere decir que los movimientos de la máquina son controlados mediante instrucciones digitales previamente configuradas en un programa.

A diferencia de otros métodos de fabricación, como la impresión 3D, que construye objetos agregando material capa por capa, el fresado CNC trabaja de manera sustractiva: parte de un bloque, placa o pieza de material y elimina las partes que no forman parte del diseño final.

Este proceso permite fabricar piezas planas, cortes, ranuras, grabados, relieves y geometrías tridimensionales. Se utiliza en diferentes áreas, como el diseño industrial, la fabricación de mobiliario, la producción de prototipos, la elaboración de moldes y la creación de componentes mecánicos.

Una de sus principales ventajas es la precisión y la posibilidad de repetir un mismo diseño varias veces, manteniendo dimensiones y características similares.

### <mark style="color:$info;">**¿Cómo funciona el fresado CNC?**</mark>

El funcionamiento de una máquina CNC se basa en la combinación de movimientos controlados que permiten desplazar la herramienta de corte sobre el material.

<figure><img src="../.gitbook/assets/3-axis-cnc-machine.webp" alt=""><figcaption></figcaption></figure>

Generalmente, estos movimientos se realizan mediante tres ejes principales:

* **Eje X:** controla el movimiento horizontal de la herramienta o de la mesa de trabajo.
* **Eje Y:** controla el movimiento horizontal en la dirección perpendicular al eje X.
* **Eje Z:** controla el movimiento vertical, permitiendo regular la altura y la profundidad del corte.

Mediante la combinación de estos tres ejes, la máquina puede realizar diferentes operaciones de mecanizado, desde cortes sencillos hasta superficies y formas más complejas.

#### <mark style="color:$primary;">**Del diseño digital a la fabricación**</mark>

Para realizar un trabajo CNC se necesita pasar por varias etapas. No es suficiente con diseñar una pieza y enviarla directamente a la máquina, ya que primero se deben preparar las instrucciones que indican cómo se realizará el corte.

El proceso generalmente se desarrolla de la siguiente manera:

1. **Diseño CAD:** se crea el modelo digital de la pieza utilizando programas como AutoCAD o Rhino. En esta etapa se definen las dimensiones, formas y geometrías.
2. **Preparación CAM:** el diseño se importa a un programa CAM, donde se definen las operaciones de mecanizado y las trayectorias que seguirá la herramienta.
3. **Configuración:** se selecciona la fresa y se establecen los parámetros de trabajo, como la velocidad, el avance y la profundidad de corte.
4. **Simulación:** se revisa el recorrido de la herramienta para detectar posibles errores o colisiones antes de iniciar el mecanizado.
5. **Preparación de la máquina:** se coloca y fija el material, se instala la herramienta y se establecen los puntos de referencia.
6. **Mecanizado:** la máquina ejecuta las instrucciones y realiza el corte de manera automatizada.
7. **Revisión:** se retira la pieza y se comprueba que las dimensiones, los cortes y el acabado sean los esperados.

### <mark style="color:$info;">**Materiales utilizados en el fresado CNC**</mark>

Una de las características del mecanizado CNC es que permite trabajar con diferentes tipos de materiales. Sin embargo, no todos pueden utilizarse en cualquier máquina, ya que cada equipo tiene determinadas capacidades y limitaciones.

Entre los materiales más comunes se encuentran:

| **Madera**                                                                                                                                                                                                                                                                                                                                                                            | **Plásticos**                                                                                                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Se utilizan diferentes tipos de madera, como MDF, contrachapado y madera maciza. Es uno de los materiales más frecuentes en el trabajo con ruteadoras CNC. Sus principales aplicaciones son la fabricación de muebles, estructuras, objetos decorativos, paneles y piezas de ensamblaje.                                                                                              | <p>Se pueden mecanizar materiales como acrílico, PVC y polietileno, siempre que sean compatibles con el equipo y las herramientas utilizadas.<br>Se emplean para fabricar placas, piezas funcionales, señalética, prototipos y elementos decorativos.</p> |
| **Resinas y ceras de modelado**                                                                                                                                                                                                                                                                                                                                                       | **Espumas de alta densidad**                                                                                                                                                                                                                              |
| Son materiales utilizados principalmente para la fabricación de prototipos, modelos y moldes. Permiten obtener piezas con detalles y superficies precisas. Son especialmente útiles en procesos de diseño y desarrollo de productos.                                                                                                                                                  | Se utilizan para fabricar modelos volumétricos, maquetas, moldes y prototipos. Su facilidad de mecanizado permite obtener diferentes formas y superficies.                                                                                                |
| **Metales ligeros**                                                                                                                                                                                                                                                                                                                                                                   | **Materiales compuestos**                                                                                                                                                                                                                                 |
| Algunas máquinas CNC permiten trabajar con materiales como el aluminio y otros metales no ferrosos. Sin embargo, este tipo de mecanizado requiere herramientas, velocidades y condiciones específicas. No todas las máquinas tienen la rigidez o potencia necesaria para trabajar con metales, por lo que es importante verificar la compatibilidad del material antes de utilizarlo. | Son materiales formados por la combinación de dos o más componentes, como fibras y resinas. Su mecanizado depende de su composición y puede generar partículas que requieren sistemas adecuados de extracción y protección.                               |

{% hint style="danger" %}
**Importante:** antes de seleccionar un material, se debe verificar que sea compatible con la máquina, la herramienta y las condiciones de seguridad del laboratorio. Que un material pueda cortarse con una CNC no significa que sea seguro utilizarlo sin las medidas correspondientes.
{% endhint %}

### Aspectos técnicos que se deben considerar antes de mecanizar

Para conseguir un resultado adecuado es necesario configurar correctamente diferentes parámetros. Estos determinan cómo se comportará la herramienta durante el contacto con el material.

<table data-card-size="large" data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><p><strong>1. Velocidad de avance (Feed Rate)</strong></p><p>Es la velocidad con la que la herramienta se desplaza sobre el material mientras realiza el corte.</p><p>Si la velocidad de avance es demasiado alta, la fresa puede recibir un esfuerzo excesivo, generar vibraciones, romperse o producir un acabado irregular.</p><p>Por otro lado, si es demasiado baja, la herramienta puede permanecer mucho tiempo en contacto con el mismo sector, generando calor y afectando tanto al material como a la propia fresa.</p></td></tr><tr><td><p><strong>2. Velocidad del husillo (Spindle Speed)</strong></p><p>Es la cantidad de revoluciones que realiza la herramienta por minuto. Se expresa en RPM.</p><p>Este valor debe ajustarse según el material, el diámetro de la fresa y el tipo de operación que se va a realizar.</p><p>Una velocidad inadecuada puede generar exceso de calor, desgaste de la herramienta o defectos en el acabado.</p></td></tr><tr><td><p><strong>3. Profundidad de corte</strong></p><p>Indica cuánto material se retira en cada pasada.</p><p>En algunos trabajos se puede realizar un corte en una sola pasada, pero cuando el material es más grueso o requiere mayor esfuerzo, es conveniente dividir el mecanizado en varias pasadas.</p><p>Esto permite reducir la carga sobre la herramienta y evitar que la máquina trabaje por encima de sus capacidades.</p></td></tr><tr><td><p><strong>4. Tasa de eliminación de material (MRR)</strong></p><p>La tasa de eliminación de material indica la cantidad de material que se retira durante un determinado tiempo.</p><p>Este parámetro permite comprender la eficiencia del proceso y cómo influyen la velocidad de avance, la profundidad y el ancho del corte en el rendimiento del mecanizado.</p></td></tr><tr><td><p><strong>5. Calculadora de velocidad y avance (Speed and Feed)</strong></p><p>Existen calculadoras digitales que permiten estimar los valores adecuados de velocidad de avance y revoluciones por minuto según el material y la herramienta seleccionada.</p><p>Estas herramientas sirven como referencia para configurar el trabajo, pero los valores siempre deben comprobarse con las recomendaciones del fabricante y las características de la máquina.</p><p>Una de las herramientas disponibles para realizar estos cálculos es la <strong>calculadora de MIT:</strong> <a href="https://pub.pages.cba.mit.edu/feed_speeds/">https://pub.pages.cba.mit.edu/feed_speeds/</a></p></td></tr></tbody></table>

### <mark style="color:$info;">**Tipos de fresas y sus aplicaciones**</mark>

Las fresas son las herramientas que realizan el mecanizado y permiten retirar el material. Existen diferentes tipos, y cada una está diseñada para determinadas operaciones.

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th data-hidden data-card-cover data-type="image">Cover image</th></tr></thead><tbody><tr><td><strong>Fresa de punta plana (End Mill):</strong> tiene una terminación plana y se utiliza para realizar cortes rectos, perfiles, ranuras y trabajos en 2D.</td><td data-object-fit="contain"><a href="../.gitbook/assets/平头.jpg">平头.jpg</a></td></tr><tr><td><strong>Fresa de punta redonda (Ball Nose):</strong> tiene una terminación curva y se utiliza principalmente para mecanizados 3D, superficies orgánicas y relieves.</td><td data-object-fit="contain"><a href="../.gitbook/assets/D_NQ_NP_905920-MCO79946814269_102024-O.webp">D_NQ_NP_905920-MCO79946814269_102024-O.webp</a></td></tr><tr><td><strong>Fresa de desbaste (Roughing End Mill):</strong> permite retirar grandes cantidades de material de manera rápida. Se utiliza principalmente en las primeras etapas del mecanizado.</td><td data-object-fit="contain"><a href="../.gitbook/assets/66666666.jpg">66666666.jpg</a></td></tr><tr><td><strong>Fresa de ranurado en V (V-Groove):</strong> tiene una punta en forma de V y se utiliza para realizar grabados, letras, líneas y detalles decorativos.</td><td data-object-fit="contain"><a href="../.gitbook/assets/Hbe96972c27f045ae8301b1865f1364f0O.avif">Hbe96972c27f045ae8301b1865f1364f0O.avif</a></td></tr></tbody></table>

La selección de la herramienta depende del tipo de material, la geometría del diseño, la profundidad del corte y el acabado que se desea conseguir. También es importante verificar que la fresa esté en buen estado, que sea compatible con el equipo y que esté correctamente ajustada antes de comenzar el trabajo.

### <mark style="color:$primary;">**Fijación del material**</mark>

Antes de iniciar cualquier mecanizado es necesario asegurar correctamente el material sobre la mesa de trabajo. La pieza que se va a mecanizar también se conoce como _stock_.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/hero-v2.webp" alt=""><figcaption><p>Sujeción con abrazaderas.</p></figcaption></figure></div>

Una fijación incorrecta puede provocar que el material se desplace durante el corte, generando errores dimensionales, daños en la pieza, rotura de la herramienta o accidentes.

Existen diferentes métodos de fijación:

* **Mordazas:** sujetan el material mediante presión y se utilizan principalmente para piezas pequeñas o materiales que necesitan una sujeción firme.
* **Tornillos y pernos:** permiten fijar directamente el material a la mesa o a una base de sacrificio.
* **Mesa de vacío:** utiliza succión de aire para mantener la pieza en su lugar. Es útil para materiales delgados o delicados.
* **Cinta de doble cara:** permite sujetar piezas pequeñas y livianas sin necesidad de perforarlas.
* **Abrazaderas:** presionan el material contra la superficie de trabajo y permiten sujetar piezas de diferentes tamaños.
* **Cuñas:** se utilizan para ajustar piezas irregulares mediante presión.
* **Pasadores (Dowel Pins):** permiten posicionar y mantener una pieza alineada, especialmente en trabajos repetitivos.
* **Base de sacrificio:** es una superficie adicional que protege la mesa de la máquina cuando se realizan cortes que atraviesan completamente el material.

#### **¿Qué debemos tener en cuenta?**

El método de fijación debe elegirse según el material, el tamaño y la forma de la pieza. También es necesario verificar que ningún elemento de sujeción interfiera con el recorrido de la herramienta. La pieza debe permanecer completamente inmóvil durante todo el proceso.

### <mark style="color:$primary;">**Criterios de diseño para mecanizado CNC**</mark>

Diseñar para CNC implica considerar las posibilidades y limitaciones de la máquina desde el inicio del proyecto. Un diseño puede verse correctamente en pantalla, pero no necesariamente ser viable para fabricar.

Algunos de los aspectos más importantes son:

* **Material y espesor:** se debe conocer el material que se utilizará y su grosor, ya que estos datos determinan la profundidad de corte, el tipo de herramienta y los parámetros de trabajo.
* **Diámetro de la fresa:** el tamaño de la herramienta determina el nivel de detalle que se puede conseguir. Una fresa de mayor diámetro no puede realizar esquinas internas muy pequeñas.
* **Tolerancias:** son los márgenes de variación que se permiten en las dimensiones de una pieza. Son especialmente importantes cuando se diseñan objetos que deben ensamblarse mediante encastres.
* **Profundidad de corte:** se debe determinar cuánta cantidad de material se retirará en cada pasada para evitar sobrecargar la herramienta.
* **Trayectorias de corte:** es necesario organizar los recorridos de la herramienta para evitar movimientos innecesarios y reducir el tiempo de mecanizado.
* **Acabado superficial:** dependiendo del resultado esperado, puede ser necesario realizar pasadas adicionales para mejorar la superficie de la pieza.
* **Encastres:** cuando se diseñan piezas que deben unirse, es necesario considerar el espesor real del material, el diámetro de la herramienta y el margen necesario para que las piezas puedan encajar correctamente.

### <i class="fa-brake-warning" style="color:$danger;">:brake-warning:</i> <mark style="color:$danger;">**Advertencias y recomendaciones de seguridad**</mark>

El mecanizado CNC requiere atención y conocimientos básicos sobre el funcionamiento de la máquina. Durante el proceso se utilizan herramientas giratorias que pueden alcanzar altas velocidades y generar partículas, polvo, ruido y calor.

Por eso, es importante respetar las normas de seguridad del laboratorio y trabajar siempre bajo las indicaciones del responsable.

<table data-card-size="large" data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><h5>Antes de comenzar</h5><ul><li>Verificar que la máquina se encuentre en buenas condiciones.</li><li>Comprobar que la herramienta esté correctamente colocada y ajustada.</li><li>Asegurarse de que el material sea compatible con la máquina.</li><li>Fijar correctamente la pieza sobre la mesa de trabajo.</li><li>Verificar que los tornillos y abrazaderas no interfieran con el recorrido de la herramienta.</li><li>Revisar las dimensiones del diseño y confirmar que se encuentren dentro del área de trabajo.</li><li>Comprobar los puntos de origen de los ejes X, Y y Z.</li><li>Revisar los parámetros de velocidad, avance y profundidad.</li><li>Realizar una simulación antes de ejecutar el mecanizado.</li><li>Comprobar que el sistema de extracción de polvo esté funcionando cuando corresponda.</li></ul></td></tr><tr><td><h5>Elementos de protección personal</h5><p>Según el material y el tipo de trabajo, pueden ser necesarios:</p><ul><li>Protección ocular para evitar que las partículas lleguen a los ojos.</li><li>Protección auditiva cuando el nivel de ruido lo requiera.</li><li>Protección respiratoria cuando exista exposición a polvo o partículas.</li><li>Ropa de trabajo adecuada, evitando prendas sueltas y accesorios que puedan engancharse.</li></ul><p>El cabello largo debe mantenerse recogido. No se deben utilizar guantes cerca de herramientas giratorias expuestas, ya que pueden engancharse y provocar lesiones.</p></td></tr><tr><td><h5><strong>Durante el mecanizado</strong></h5><ul><li>No introducir las manos en el área de trabajo mientras la máquina esté funcionando.</li><li>No intentar retirar virutas o restos de material con la herramienta en movimiento.</li><li>No tocar la fresa inmediatamente después del trabajo, ya que puede estar caliente.</li><li>No dejar la máquina funcionando sin supervisión.</li><li>Mantener una distancia segura durante el mecanizado.</li><li>Prestar atención a ruidos, vibraciones o movimientos inusuales.</li><li>Conocer la ubicación del botón de parada de emergencia.</li><li>Si se presenta algún inconveniente, detener el proceso siguiendo las indicaciones del responsable.</li></ul></td></tr><tr><td><h5>Después del mecanizado</h5><ul><li>Esperar a que la herramienta se detenga completamente antes de retirar la pieza.</li><li>Retirar el material siguiendo el procedimiento indicado.</li><li>Limpiar la mesa de trabajo con los elementos adecuados.</li><li>No retirar los residuos directamente con las manos.</li><li>Verificar el estado de la herramienta y del equipo.</li><li>Apagar la máquina según el procedimiento establecido.</li></ul><p>También es importante considerar que algunos materiales pueden generar polvo o vapores perjudiciales. Por eso, antes de utilizar un material nuevo, se debe consultar su compatibilidad y verificar que existan las condiciones adecuadas de ventilación y extracción.</p></td></tr></tbody></table>

## <mark style="color:$primary;">**ShopBot Alpha CNC**</mark>

La ShopBot Alpha CNC es una ruteadora controlada por computadora que permite realizar cortes, grabados, perforaciones y mecanizados en diferentes materiales.

Su funcionamiento se basa en el desplazamiento de una herramienta giratoria sobre una superficie de trabajo. La máquina interpreta las instrucciones de un archivo digital y ejecuta los movimientos necesarios para obtener la forma diseñada.

<figure><img src="../.gitbook/assets/images (1).jpg" alt=""><figcaption></figcaption></figure>

Este equipo está orientado principalmente a trabajos de mayor tamaño y a la fabricación de piezas planas, estructuras, mobiliario, paneles y objetos que requieren cortes y ensamblajes.

#### <mark style="color:$primary;">**¿Para qué se utiliza?**</mark>

La ShopBot permite realizar diferentes tipos de trabajos, entre ellos:

* Corte de piezas y perfiles.
* Grabado de textos, formas y diseños.
* Fabricación de muebles y estructuras.
* Elaboración de piezas mediante encastres.
* Producción de paneles decorativos.
* Desarrollo de prototipos.
* Mecanizado de relieves y superficies tridimensionales.

Es una herramienta especialmente útil en proyectos de diseño industrial, carpintería, diseño de interiores y fabricación de productos personalizados.

#### <mark style="color:$primary;">**Materiales que puede trabajar**</mark>

Según las características de la máquina y las herramientas utilizadas, la ShopBot puede trabajar con:

* MDF.
* Madera contrachapada.
* Maderas duras.
* Acrílico.
* PVC.
* Polietileno.
* Espumas de alta densidad.
* Aluminio y otros metales ligeros.
* Algunos materiales compuestos compatibles.

La elección del material influye directamente en los parámetros de mecanizado. Por ejemplo, no se utiliza la misma configuración para cortar MDF que para mecanizar acrílico o aluminio.

#### <mark style="color:$primary;">**¿Cómo se utiliza la ShopBot Alpha?**</mark>

El proceso de trabajo comienza con la preparación del diseño digital.

**1. Diseño de la pieza**

Primero se realiza el diseño en un programa CAD, como AutoCAD o Rhino. En esta etapa se definen las dimensiones, las formas y los detalles que tendrá la pieza.

**2. Preparación del archivo en VCarve**

Una vez terminado el diseño, se importa el archivo a VCarve, un programa CAM que permite preparar las operaciones de corte.

En este programa se selecciona el tipo de herramienta, se definen las trayectorias de mecanizado y se configuran parámetros como la profundidad de corte y la velocidad de avance.

**3. Simulación**

Antes de enviar el archivo a la máquina, se puede visualizar el recorrido que realizará la herramienta. Esto permite comprobar que las trayectorias sean correctas y detectar posibles errores.

**4. Preparación del material**

Se coloca el material sobre la mesa de trabajo y se asegura mediante el método de fijación correspondiente. Es importante comprobar que no pueda desplazarse durante el corte.

**5. Configuración de los puntos de origen**

Se establecen los puntos cero de los ejes X, Y y Z. Estos sirven como referencia para que la máquina sepa desde dónde debe comenzar a trabajar y a qué profundidad debe realizar el corte.

**6. Ejecución del mecanizado**

Finalmente, se carga el archivo preparado y se inicia el proceso. La máquina sigue las trayectorias configuradas y realiza el mecanizado de manera automatizada.

#### <mark style="color:$primary;">**Software utilizado: VCarve**</mark>

VCarve es un programa CAM utilizado para preparar diseños destinados a la fabricación mediante ruteadoras CNC.

Permite importar diseños, configurar las herramientas, generar trayectorias de corte y simular el mecanizado antes de llevarlo a la máquina.

Entre sus principales funciones se encuentran:

* Preparar cortes de perfiles y contornos.
* Generar grabados y ranuras.
* Configurar profundidades de corte.
* Seleccionar herramientas.
* Organizar diferentes operaciones de mecanizado.
* Simular las trayectorias.
* Generar archivos compatibles con la máquina.

Una de sus ventajas es que permite visualizar cómo se realizará el trabajo antes de comenzar, reduciendo la posibilidad de cometer errores durante la fabricación.

#### <mark style="color:$primary;">**Aspectos importantes al trabajar con la ShopBot**</mark>

Antes de iniciar un trabajo es necesario comprobar que el material esté correctamente fijado, que la fresa sea adecuada y que los parámetros estén configurados según el material.

También se debe revisar que las dimensiones del diseño se encuentren dentro del área de trabajo y que ningún elemento de sujeción interfiera con el recorrido de la herramienta.

En trabajos que requieren cortar todo el espesor del material, se debe considerar la utilización de una base de sacrificio para proteger la mesa de la máquina.

Por último, es importante realizar pruebas de corte cuando se trabaja con un material o una configuración nueva.
