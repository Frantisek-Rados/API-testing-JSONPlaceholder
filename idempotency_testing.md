# Testovanie idempotentnosti DELETE

## Testovaný endpoint
- Metóda: DELETE
- URL: https://jsonplaceholder.typicode.com/posts/101

## Výsledky
- Prvý DELETE: 200 OK, prázdne telo
- Druhý DELETE: 200 OK, prázdne telo

## Záver
DELETE je idempotentný – výsledok (článok neexistuje) je rovnaký po prvom aj druhom volaní.

## Čo som sa naučil
Idempotentnosť znamená, že operáciu môžem bezpečne zopakovať bez vedľajších účinkov.
