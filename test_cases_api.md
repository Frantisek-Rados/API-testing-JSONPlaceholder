# API Test Cases – JSONPlaceholder

## Základné informácie
- **API:** https://jsonplaceholder.typicode.com
- **Nástroj:** Postman
- **Typ testov:** Funkčné, negatívne
- **Dátum:** 2026-06-01

## Testovacie prípady

| TC ID | Metóda | Endpoint | Očakávaný status | Očakávaný výsledok | Skutočný výsledok | Status |
|-------|--------|----------|------------------|--------------------|------------------|--------|
| API_01 | GET | /posts | 200 OK | Zoznam 100 príspevkov | 200 OK, zoznam 100 príspevkov | PASS |
| API_02 | GET | /posts/1 | 200 OK | Príspevok s ID = 1 | 200 OK, JSON s ID = 1, title = "sunt aut facere..." | PASS |
| API_03 | GET | /posts/999 | 404 Not Found | Chybová správa / prázdna odpoveď | 404 Not Found | PASS |

## Zhrnutie
- **PASS:** 3
- **FAIL:** 0
- **Poznámka:** API funguje podľa špecifikácie.
