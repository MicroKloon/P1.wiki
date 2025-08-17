### [Waarom deze module](waarom)
Al een tijd ergerde ik me eraan dat om de gegevens van de P1 'smart meter' uit te lezen ik een pc in de buurt van de meter moest hebben staan. Ik wilde de pc graag op een andere, beter toegangkelijke, plek zodat ik beter gebruik kon maken van deze machine.
Het uitlezen van de meter ging via een P1 USB seriële koppeling. Deze USB kabel was ook de reden dat de pc fysiek in de buurt van de meter moest staan.
Pasgeleden werd de meter door de leverancier vervangen en dat was een mooi moment om eens opnieuw te bekijken of ik niet iets anders kon verzinnen.

[Functionele eisen](eisen) waren als volgt:
* [draadloos](eisen#draadloos)
* [geintegreerd in Home Assistant](eisen#integratie-home-assistant)
* [gas meter uitlezen integratie](eisen#gas-meter-uitlezen-integratie)
* [combineren met uitlezen watermeter](eisen#combineren-met-uitlezen-watermeter)
* [ESPHome gebaseerd](eisen#esphome-gebaseerd)

Gaandeweg kreeg ik last van function creep en nu kan de module ook nog het volgende:
* simpel display met overzichten op knopdruk
* meerkleuren led die flitst bij elke verbruikspuls 
* deze github
* updateable via GitHub

### [Wat kan de module](wat)
De module is dus een combinatie van zowel de P1 functionaliteit als de watermeter. Ze zijn beide puls gebaseerd en worden door https://www.home-assistant.io/docs/energy/electricity-grid/ geacepteerd en weergegeven. Door deze basis intergratie kunnen de gegevens door willekeurig elke energy card worden getoond.
### [Hoe kan je er een kopen](hoe)
### [Waar is de module op gebaseerd](gebaseerdx)
