Aquesta plantilla per a la nostra interfície web consta de dos fitxers:

+ [test.html](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/plantilla/data/test.html)
+ [sidebar.html](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/plantilla/data/sidebar.html)


El fitxer [test.html](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/plantilla/data/test.html) és un model de pàgina. Més endevant farem d'ell tantes còpies com a pàgines volem fer

![menu lateral](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/images/Screenshot_20200313-100252_Samsung%20Internet.jpg)
+ A la línia 23 podem canviar el títol de la pàgina:
~~~
  <span class="w3-center w3-padding-16">My Page</span>
~~~
+ A les línies 26-36 tenim el contingut propi de la pàgina: 
~~~
<!--  ************* INICI CONTINGUT PROPI DE LA PÀGINA ****************   -->

<img src="img_car.jpg" alt="Car" style="width:100%">

<div class="w3-container">
<p>This sidebar is hidden by default, (style="display:none")</p>
<p>You must click on the "hamburger" icon (top left) to open it.</p>
<p>The sidebar will hide a part of the page content.</p>
</div>

<!--  *************** FI CONTINGUT PROPI DE LA PÀGINA *****************   -->
~~~

+ A les línies 14-16 configurarem la barra inferior de navegació
    + A la línia 14 el primer enllaç, icona &#9664;
    + A la línia 15 el segon enllaç, icona &#128316;
    + A la línia 14 el darrer enllaç, icona &#9654;

~~~
    <a href="#" class="w3-bar-item w3-button">&#9664; Link 1</a>
    <a href="#" class="w3-bar-item w3-button w3-middle"> &#128316; Link 2</a>
    <a href="#" class="w3-bar-item w3-button w3-right">Link 3 &#9654; </a>
~~~
Podeu utilitzar altres símbols per les icones, com ara &#9198; &#9197; &#9995; &#127777;. Les codificacions HTML les trobareu a [w3schools Emoji Unicode Reference](https://www.w3schools.com/charsets/ref_emoji.asp)


Amb el fitxer [sidebar.html](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/plantilla/data/sidebar.html) configurarem la barra de menú lateral, que s'activa en clicar a la icona &#9776;

![pàgina model](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/images/Screenshot_20200313-100303_Samsung%20Internet.jpg)

Només hem de modificar, afegir o eliminar del fitxer [sidebar.html](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/plantilla/data/sidebar.html) les línies del tipus
~~~
 <a href="#" class="w3-bar-item w3-button">Link 1</a>
~~~


