Ons plan was eerst om de informatie van onze items in een array met objecten te zetten in een JSON bestand. Om te proberen om informatie uit JSON op te halen hebben wij het het volgende bestand gemaakt:

`[
    {
        "name":"Karel de Grote",
        "source":"../assets/img/items/karel_de_grote.png",
        "era":3,
        "hint1":"Was eerst Koning der Franken, werd vervolgens keizer van het West-Romeinse Rijk",
        "hint2":"Zorgde voor de Karolingische renaissance"
    },
    {
        "name":"VOC munt",
        "source":"../assets/img/items/voc_munt.png",
        "era":6,
        "hint1":"De VOC = Verenigde Oost-Indische Compagnie",
        "hint2":"Zorgde voor een financiële opbloei"
    },
    {
        "name":"Weverij",
        "source":"../assets/img/items/weverij.png",
        "era":8,
        "hint1":"Het stoken van kolen zorgt voor de aandrijving",
        "hint2":"Soms werkten ook kinderen in de weverij"
    }
]`

Het probleem waar wij tegen aanliepen was dat we zochten naar manieren om dat in JavaScript te doen, maar geen onderscheid maakten in het draaien van JavaScript in een browser en server (zoals Node.js). Zo werkt de 'require' functie alleen in Node, maar niet in de browser. 