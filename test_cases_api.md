# API Test Cases – JSONPlaceholder

## Základné informácie
- **API:** https://jsonplaceholder.typicode.com
- **Nástroj:** Postman
- **Typ testov:** Funkčné, negatívne

## Testovacie prípady

| TC ID | Metóda | Endpoint | Očakávaný status | Očakávaný výsledok | Skutočný výsledok | Status |
|-------|--------|----------|------------------|--------------------|------------------|--------|
| API_01 | GET | /posts | 200 OK | Zoznam 100 príspevkov | | |
| API_02 | GET | /posts/1 | 200 OK | Príspevok s ID = 1 | | |
| API_03 | GET | /posts/999 | 404 Not Found | Prázdna odpoveď / "Not found" | | |
