# PUT Request Testing – JSONPlaceholder

## Test Case: PUT /posts/1

**Dátum:** 2026-06-03

### Request
- Metóda: PUT
- URL: https://jsonplaceholder.typicode.com/posts/1
- Body (JSON):
{"id": 1,"title": "UPRAVENÝ NÁZOV","body": "Toto je nový obsah.","userId": 1}

### Response (prvýkrát)
- Status: 200 OK

### Response (druhýkrát)
- Status: 200 OK

### Záver
PUT je idempotentný.
