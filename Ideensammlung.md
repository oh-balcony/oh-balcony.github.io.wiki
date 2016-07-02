## Funktionen

* Messung der Feuchtigkeit der Erde über Sensoren
  - mögliche Sensoren:
    * http://www.dfrobot.com/index.php?route=product/product&product_id=1385
    * http://www.dfrobot.com/index.php?route=product/product&product_id=599
    * http://www.vegetronix.com/Products/VH400/
    * http://www.ebay.at/itm/380862391374
    * http://www.amazon.de/dp/B00K67Z76O
* Behälter der Wasser enthält
  * Idee: Hochgelagert, damit keine Pumpe nötig ist.
* Bewässern der Pflanzen
  * Optionen:
    - mit Pumpe(n), z.B.:
      * https://www.conrad.at/de/niedervolt-tauchpumpe-barwig-0444-600-lh-6-m-539090.html
    - mit Auslassventilen, z.B.:
      * https://www.adafruit.com/product/996
      * [Motor-Kugelhahn](http://www.amazon.de/s/?field-keywords=motor+kugelhahn) (motorized ball valve)
  * Idee: Wasser fliest durch Schlauch der kleinere Löcher hat ("Tröpfchenschlauch") in mehrere Töpfe
  * Relay zum Ansteuern von Pumpen/Ventilen: z.B. [Amazon](http://www.amazon.de/dp/B00AEIDWXK)
  * Schläuche:
    - [regulierbarer Schlauchverteiler](http://www.amazon.de/dp/B00839IKPC)
    - [Gardena Micro-Drip Verteilerrohr](http://www.amazon.de/dp/B0001E3S5Y)
    - [Gardena Micro-Drip Reihentropfer](http://www.amazon.de/dp/B0001E41GY), bzw. [bei Hornbach](http://www.hornbach.at/shop/GARDENA-Micro-Drip-System-Reihentropfer-2-l-h/5067862/artikel.html)
    - [Gardena Micro-Drip T-Stück](http://www.amazon.de/dp/B0001E41F0)
    - [Gardena Micro-Drip Verschlussstopfen](http://www.amazon.de/dp/B0001E3S40)
* Microcontroller
  * liest Sensoren aus und leitet sie an Web-Service
  * fragt Web-Service nach Instruktionen
* Messung des Füllstands des Wasserbehälters
  * Sensoren:
    - https://www.adafruit.com/products/464
  * Schwimmschalter:
    - http://www.amazon.de/dp/B00AKW29U2
    - https://www.conrad.at/de/schwimmerschalter-130-vac-180-vdc-1-a-1-oeffner-pic-pls-020b3-pp-ip67-1-st-506971.html
* Web-Service das Sensordaten verspeichert und Instruktionen liefert
  - einfaches RESTful Webservice in einem Framework unserer Wahl, z.B.
    * Java/Scala/Groovy: [Spring Boot](http://start.spring.io/), [Play](https://playframework.com/), [Spark](http://sparkjava.com/), [Ninja](http://www.ninjaframework.org/)
    * Python: [Django](http://www.django-rest-framework.org/), [Flask](http://flask.pocoo.org/)/[Flask-RESTful](http://flask-restful-cn.readthedocs.io/en/latest/), [Falcon](http://falconframework.org/), [Bottle](http://bottlepy.org/docs/dev/index.html)
    * Ruby: [Sinatra](http://www.sinatrarb.com/)
    * Javascript: [Overview](http://nodeframework.com)
* Speichern der Sensordaten
  - in spezialisierter Time-Series Datenbank, siehe [Ranking](http://db-engines.com/en/ranking/time+series+dbms)
  - in [Elasticsearch](https://www.elastic.co/de/products/elasticsearch)
  - in normaler SQL-Datenbank (z.B. MySQL, Postgres)
* Visualisierung der Sensordaten
  - [Grafana](http://grafana.org/) (Datenquellen: Graphite, Elasticsearch, Prometheus, InfluxDB, OpenTSDB, KairosDB)
  - [Kibana](https://www.elastic.co/de/products/kibana) mit [Timelion](https://www.elastic.co/blog/timelion-timeline) (Datenquelle: Elasticsearch)

## Links

* [Gardena Vollautomatische Blumenkastenbewässerung](http://www.gardena.com/de/bewasserung/urlaubsbewasserung/vollautomatische-blumenkastenbewasserung/) ([Anleitung](http://www.gardena.com/ddoc/GARO/GARO2012_EUde/GARO2012_EUde__01407-05.pdf))
* [Johnny-Five (Javascript-Framework zum Ansprechen von Sensoren)](http://johnny-five.io/)
* [Github onnlucky/balcony](https://github.com/onnlucky/balcony)
* [NRF24L01 (MySensors) Arduino balcony garden irrigation controller](http://iot-playground.com/blog/2-uncategorised/61-nrf24l01-arduino-balcony-irrigation-controller)
  - [Github repo](https://github.com/iot-playground/Arduino/tree/master/sensors/NRF24L01/balcony_irrigator)
* [How To - Cheap, DIY Arduino Irrigation Controller with MySensors (Video)](https://www.youtube.com/watch?v=l4GPRTsuHkI)
* [Raspberry pi and Arduino powered balcony garden watering system](https://www.reddit.com/r/RASPBERRY_PI_PROJECTS/duplicates/33y69w/raspberry_pi_and_arduino_powered_balcony_garden/)
* [Gardena water timer controller using Arduino Uno](https://microcontroller-projects.com/gardena-water-timer-controller-arduino-uno/)
* Autarker Blumenkasten
  - [Plan](https://hagen.cocoate.com/2016/01/02/arduino-basteleien-mein-plan/)
  - [Feuchtigkeit messen](https://hagen.cocoate.com/2016/01/04/arduino-basteleien/)
* [EasyIoT Server/Cloud](http://iot-playground.com/)
* [Raspberry Pi Irrigation Controller](http://www.instructables.com/id/Raspberry-Pi-Irrigation-Controller/)
* [Smart Sprinkler](https://github.com/d8adrvn/smart_sprinkler/)
* Shops für Elektronikkomponenten:
  - [RS Components](http://at.rs-online.com/)
  - [Neuhold Elektronik](https://www.neuhold-elektronik.at/)
  - [Conrad](https://www.conrad.at/)
  - [Amazon](https://www.amazon.at/)
  - [AliExpress](http://aliexpress.com/)
