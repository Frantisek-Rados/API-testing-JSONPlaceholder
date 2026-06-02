# POST Request Testing – JSONPlaceholder

## Test Case: POST /posts (vytvorenie nového článku)

**Dátum:** 2026-06-02

### Request
- Metóda: POST
- URL: https://jsonplaceholder.typicode.com/posts
- Body (JSON):
{
    "title": "môj prvý POST request",
    "body": "Toto je testovací článok, ktorý som poslal ja, František",
    "userId": 101
}

### Response
- Status: 201 Created
- Body (JSON):
{
    "title": "môj prvý POST request",
    "body": "Toto je testovací článok, ktorý som poslal ja, František",
    "userId": 101,
    "id": 101
}

### Verdikt
**PASS** – Server vrátil status 201 Created a pridelil nové ID = 101.
