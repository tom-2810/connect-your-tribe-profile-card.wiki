# 1.

Voor de bouwfase heb ik mijn visitekaartje van sprint 1 geimplementeerd in dit project. Hiervoor heb ik in de `index.ejs` mijn bestaande code geplaatst, exclusief het body element. Deze opent namelijk in het `head.ejs` en sluit in het `foot.ejs` bestand.
Daarnaast heb ik binnen de public map een images map aangemaakt, waarin in de afbeeldingen plaats van mijn visitekaartje.
Deze kan ik nu aanroepen via de path `/images/afbeelding.jpg`, omdat de `index.ejs` naast het public mapje zit.

# 2.

Om gegevens op te halen uit de database met mijn gegevens, heb ik de WHOIS API gebruikt. Eerst heb ik deze API gefetcht, via de URL. Vervolgens geef ik de verkregen data door aan m'n index ejs bestand, zodat ik de gegevens direct kan tonen tussen de html structuur. 