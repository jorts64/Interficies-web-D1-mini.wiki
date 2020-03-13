# Control WiFi d'un relé

Anem a controlar un relé remotament amb una interfície web de 4 pàgines:
+ *index.htm* amb la interfície de control
+ *maquinari.html* amb la descripció del maquinari
+ *connexio.html* amb instruccions de com connectar l'aparell al relé
+ *credits.html* amb informació de l'autor

## Utilitzant la plantilla

Copiem la carpeta *plantilla* amb el nom *exemple1*, i canviem el nom del fitxer *plantilla.ino* per *exemple1.ino*. Recordeu que a l'entorn arduino la carpeta i el programa principal han de tenir el mateix nom, o tindrem problemes en carregar el fitxer *.ino*

## Canvis al codi arduino

Carreguem el fitxer *exemple1.ino* a l'entorn arduino i fem les modificacions necessàries al programa:

Entre les línies 10-12 hem d'afegir les definicions de les pàgines pròpies de la nostra interfície:
~~~
  initHelper(); //inclou connexió Wifi i server
                // Aquí podem afegir altres funcions server.on()
  server.begin();
~~~

Nosaltres definirem dues URL, per engegar i apagar el relé, i aquest bloc quedarà així:
~~~
  initHelper(); //inclou connexió Wifi i server
                // Aquí podem afegir altres funcions server.on()
  server.on("/on", engegar);
  server.on("/off", apagar);
  server.begin();
~~~

Caldrà definir les dues funcions abans del *setup()*:
~~~
void engegar() {
  digitalWrite(D1, true);
}

void apagar() {
  digitalWrite(D1, false);
}
~~~

I al principi del *setup()* configurar aquest pin com a sortida:
~~~
  pinMode(D1, OUTPUT);..
~~~

Si feu servir el meu [kit D1 mini](https://github.com/jorts64/kit-D1-mini) haureu de canviar *D1* per *D7*, ja que vam modificar la connexió per no inutilitzar el bus I2C en altres projectes.

Finalment a les línies 23-27 del fitxer *FSManager.cpp* caldrà modificar la configuració de la xarxa al vostre gust:

~~~
const char* ssid = "TAULA0";
const char* password = "robotica";
const char* host = "esp8266fs";
// tria el tipus de connexió. Client WIFI_STA, Access Point WIFI_AP
#define MODE_WIFI WIFI_AP
~~~

## Interfície web

A la carpeta *data* ens quedem amb els fitxers:
+ *favicon.ico*
+ *sidebar.html*
+ *test.html*
+ *w3.css*
+ *w3.js*

i esborrem la resta de fitxers.

Fem 4 còpies de test.html amb els noms
+ *index.htm*
+ *maquinari.html*
+ *connexio.html*
+ *credits.html* 

i esborrem el fitxer original *test.html*

Fixeu-vos que el fitxer no es diu *index.html*, sino *index.htm*, ja que és el nom pde l'arxiu per defecte a la carpeta per *FSManager.cpp*.

Afegim a aquesta carpeta data els fitxers:
+ [maqbloc.jpg](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/exemple1/data/maqbloc.jpg)
+ [maqsep.jpg](https://github.com/jorts64/Interficies-web-D1-mini/blob/master/exemple1/data/maqsep.jpg)

### sidebar.html

Canviem les línies 

~~~
    <a href="#" class="w3-bar-item w3-button">Link 1</a>
    <a href="#" class="w3-bar-item w3-button">Link 2</a>
    <a href="#" class="w3-bar-item w3-button">Link 3</a>
~~~

per
~~~
    <a href="index.htm" class="w3-bar-item w3-button">Control</a>
    <a href="maquinari.html" class="w3-bar-item w3-button">Maquinari</a>
    <a href="connexio.html" class="w3-bar-item w3-button">Connexió</a>
    <a href="credits.html" class="w3-bar-item w3-button">Crèdits</a>
~~~

### index.htm





 

