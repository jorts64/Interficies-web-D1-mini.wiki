# Monitoritzant dades de temperatura i humitat relativa amb el DHT shield

Anem a visualitzar dades de temperatura i humitat relativa remotament amb una interfície web de 4 pàgines:
+ *index.htm* per visualitzar la temperatura
+ *hr.html* per visualitzar la humitat relativa
+ *maquinari.html* amb la descripció del maquinari
+ *sensor.html* amb informació del sensor DHT
+ *credits.html* amb informació de l'autor

Com veieu l'estructura és molt semblant a la de l'[exemple1](https://github.com/jorts64/Interficies-web-D1-mini/wiki/Exemple-1:-Adaptem-la-plantilla-al-nostre-projecte). Per tant farem una còpia de la carpeta *exemple1* amb el nom *exemple2* i canviarem el nom del fitxer *exemple1.ino* per *exemple2.ino*.

La barra lateral de menú i els darrers tres fitxers són lleugeres modificacions dels utilitzats a l'*exemple1*. Ens centrarem en els canvis al codi arduino i les dos primeres pàgines HTML

## Canvis al codi arduino
Ara tindrem dues URL per llegir les dades, que utilitzarem per recollir les dades amb [AJAX](https://www.w3schools.com/js/js_ajax_intro.asp). D'aquesta manera actualitzarem les dades a les pàgines web sense recarregar tota la pàgina:
~~~
#include "FSManager.h"
extern ESP8266WebServer server;

#include <WEMOS_DHT12.h>
DHT12 dht12;

void setup() {
  pinMode(LED_BUILTIN, OUTPUT);  
  pinMode(D1, OUTPUT);  
  SPIFFS.begin();
  initHelper(); //inclou connexió Wifi i server
                // Aquí podem afegir altres funcions server.on()
  server.on("/ajax_t.txt", HTTP_GET, []() {
     dht12.get();
     String txt = String(dht12.cTemp);
     server.send(200, "text/plain", txt);
     txt = String();
     });
  server.on("/ajax_hr.txt", HTTP_GET, []() {
     dht12.get();
     String txt = String(dht12.humidity);
     server.send(200, "text/plain", txt);
     txt = String();
     });
  server.begin();  
}

void loop() {
   digitalWrite(LED_BUILTIN,LOW);  
   espera(1000);      
   digitalWrite(LED_BUILTIN,HIGH);  
   espera(1000);      
  
}
~~~
## rh.html

~~~


