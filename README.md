# mockend-loadtest

API REST factice servie par [Mockend](https://mockend.com/) depuis [`mockend.yml`](mockend.yml),
utilisée comme cible de tests de charge ReadyAPI.

Base : `https://mockend.com/api/sombrebabtou/mockend-loadtest`

- `GET /posts`, `GET /posts/{id}`, `GET /comments`, `GET /comments/{id}`
- Pagination : `?limit=10&offset=0` (sans underscore)
- Tri : `?views_order=desc` — Filtres : `?views_gt=500`, `?title_contains=lorem`
- Écritures (POST / PUT / PATCH / DELETE) : répondent 201 / 200 / 200 / 204, sans persistance

L'API est publique et sans authentification : ne rien mettre de sensible dans `mockend.yml`.
