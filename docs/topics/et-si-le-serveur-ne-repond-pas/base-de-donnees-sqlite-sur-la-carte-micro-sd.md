---
title: "Base de données SQLite sur la carte micro SD"
---

# Base de données SQLite sur la carte micro SD

Lorsque vous désirez stocker des données directement sur votre Arduino, par exemple avec [un module lecteur de carte micro SD](arduino-et-module-lecteur-de-carte-micro-sd.md), vous avez la possibilité de travailler avec une base de données SQLite.

La bibliothèque Sqlite µLogger (projet [sqlite_micro_logger_arduino)](https://github.com/siara-cc/sqlite_micro_logger_arduino) permet de travailler avec une base de données SQLite à partir du code Arduino. Il faut que le Arduino soit doté d'au moins 2 Ko de SRAM. Heureusement, le Arduino Nano 33 IoT en possède 32 Ko.

Pour installer la bibliothèque :

- Dans Arduino IDE, rendez-vous dans Tools / Manage Libraries .
- Dans la zone de recherche, tapez `sqlite` .
- Vis-à-vis `Sqlite Micro Logger by Arundale Ramanathan` , cliquez sur Install .

La bibliothèque ne permet qu'une seule table par base de données. Elle permet cependant de travailler avec plusieurs bases de données.

Cette bibliothèque n'effectue pas de requêtes SELECT ou INSERT. Elle offre plutôt un API qui se charge d'effectuer des opérations équivalentes [à partir d'une instance d'une structure en langage C](https://github.com/siara-cc/sqlite_micro_logger_c).

À vous d'explorer ses possibilités!

## Pour plus d'information

« Sqlite µLogger ». Arduino Project Hub. [https://projecthub.arduino.cc/arun/fcec613c-0ae9-470d-83d2-5feea4b437e6](https://projecthub.arduino.cc/arun/fcec613c-0ae9-470d-83d2-5feea4b437e6)

« siara-cc/sqlite_micro_logger_arduino ». GitHub. [https://github.com/siara-cc/sqlite_micro_logger_arduino](https://github.com/siara-cc/sqlite_micro_logger_arduino)

« Arduino - write highscores to SQLite database on SD card ». StackOverflow. [https://stackoverflow.com/questions/70033215/arduino-write-highscores-to-sqlite-database-on-sd-card](https://stackoverflow.com/questions/70033215/arduino-write-highscores-to-sqlite-database-on-sd-card)
