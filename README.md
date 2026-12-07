# Film database API: Node.js and MySQL lab

A small Express API over a MySQL film database, built as a lab in a back-end programming course at IT-Högskolan (ITHS, 2020). The database has three tables (`Movies`, `Actors` and the join table `Actors_Movies`), and the API joins them to return each movie's title, director, actors and awards.

## Endpoints (`main.js`)

- `GET /movies`: all movies with title, director, actor name and awards
- `GET /movies?awards=<award>`: only movies with the given award, for example `?awards=Oscar`

## Tech stack

Node.js, Express, mysql (connection pool), Bootstrap and jQuery for the static page.

## Running

1. Create a MySQL database named `Films` with the three tables above.
2. Create `pw.js` in the project root that exports `user` and `password` for the database.
3. Install and start:

```bash
npm install
node main.js   # API on http://localhost:3000
```

`npm start` runs `app.js` instead, which serves the static page in `views/` on port 3000.
