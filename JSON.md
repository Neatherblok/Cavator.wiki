Ons plan was eerst om de informatie van onze items in een array met objecten te zetten in een JSON bestand. Om te proberen om informatie uit JSON op te halen hebben wij het het volgende bestand gemaakt:

[[/images/itemsJSON.png|JSON bestand met onze items]]

Het probleem waar wij tegen aanliepen was dat we zochten naar manieren om dat in JavaScript te doen, maar geen onderscheid maakten in het draaien van JavaScript in een browser en server (zoals Node.js). Zo werkt de 'require' functie alleen in Node, maar niet in de browser. Wat wel werkte in de browser was een XML HTTP request, maar dat was voor ons te omslachtig om te gebruiken. Bovendien kan het je applicatie vertragen, dus hebben we besloten om de informatie van de items in een aparte class te gaan doen.

[[/images/importJSON.png|JavaScript om JSON in te laden]]