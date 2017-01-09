Die Software-Architektur des Oh, Balcony! Systems besteht derzeit aus mehreren Teilen: Der Controller-Software (**oh-raspi**) und einem Server (**oh-balcony-server**), sowie dem dazugehörigen Web User Interface (**oh-balcony-web**).

## Controller-Software

[oh-raspi](https://github.com/oh-balcony/oh-raspi) läuft direkt auf dem Raspberry Pi und steuert die [[Komponenten]]. Die Sensordaten werden regelmäßig ausgelesen und an das Web-Service gesendet (z.B. 1 mal pro Minute). Zugleich schickt das Web-Service Instruktionen zurück ob bewässert werden soll, nämlich ob die Pumpe ein- bzw. ausgeschaltet werden soll und ob Ventile geöffnet bzw. geschlossen werden sollen.

## Server

[oh-balcony-server](https://github.com/oh-balcony/oh-balcony-server) verwaltet die aufgezeichneten Sensordaten und beinhaltet die eigentliche Entscheidungslogik, ob zu einem bestimmten Zeitpunkt bewässert werden soll.
Es kann entweder direkt auf dem gleichen Raspberry Pi, der als Controller fungiert, installiert werden, oder auf einem anderen Rechner im lokalen Netzwerk, oder auch in der Cloud.

## Web User Interface

[oh-balcony-web](https://github.com/oh-balcony/oh-balcony-web) ist eine grafische Benutzeroberfläche um das gesamte System zu verwalten und zu konfigurieren. Es sollte gemeinsam mit dem Web-Service installiert werden.
