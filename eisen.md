## FUNCTIE EISEN

### draadloos

Op P1 en watermeter aansluiting na, eventueel voeding. De voeding komt via een 6 aderig kabeltje rechstreeks uit de P1 meter, deze kan 500 mA leveren dus dat gaat meestal goed. Omdat de ESP nogal wat stroom trekt bij het maken van de initieeele WIFI verbinding is er plaats voor condensatoren in de behuizing. Deze geven een klein zetje mocht de stroom niet toereikend zijn.

### Integratie Home Assistant
Leek me logisch, dit is een veelgebruikt platform dat erg goed onderhouden wordt en erg veel mogelijkheden biedt. Plus je draait het thuis op je eigen hardware, geen cloud shit nodig.

### Gas meter uitlezen integratie
Meeste gasmeters zijn al gecombineerd in de P1 data.

### Combineren met uitlezen watermeter
De watermeter zit meestal vlakbij de elektrameter, de kabel voor de inductieve opnemer is lang genoeg om bijna alle meters aan te kunnen sluiten.

### ESPHome gebaseerd
Op deze manier is de Home Assistant koppeling erg makkelijk te maken. Om de uitlezing met andere platforms mogelijk te maken wordt de informatie ook over MQTT aangeboden.