# HTTP status kódy – čo som sa naučil

| Kód | Význam | Môj príklad |
|-----|--------|-------------|
| 200 OK | Všetko v poriadku | Po PUT som dostal 200 OK |
| 201 Created | Niečo sa vytvorilo | Po POST mi server dal 201 a nové ID |
| 404 Not Found | Stránka/zdroj neexistuje | Keď som skúsil GET /posts/999999 |
| 500 Internal Server Error | Chyba na strane servera | Keď som mal zlý JSON, server spadol |

## Čo som sa naučil
- 200 nie je jediný dobrý status
- 201 znamená "vytvorené"
- 404 nie je vždy chyba testera – niekedy len zdroj neexistuje
- 500 je chyba servera, nie moja
