# movie-tinder-api

A Kotlin backend for Movie Tinder, the film tracker on [backwing.dev](https://backwing.dev). It sits between the app and [TMDB](https://www.themoviedb.org/) (The Movie Database): it validates requests, forwards them to TMDB and caches movie details in SQL Server.

The API runs locally in Docker today and is being moved to Azure (Azure SQL, Key Vault and Container Apps). See [CHANGELOG.md](CHANGELOG.md) for what has been done so far.

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/movies/{id}` | Details for one movie, cached for 24 hours |
| GET | `/movies/search` | Search for movies with optional filters |

### Filters for `/movies/search`

All filters are optional and can be combined. Invalid values return `400 Bad Request` with an error message, instead of being silently ignored.

| Parameter | Example | Rules |
|---|---|---|
| `page` | `2` | Whole number from 1 to 500 (default 1) |
| `genre` | `28` | TMDB genre id |
| `decade` | `1990` | Year ending in 0, from 1900 up to the next decade |
| `language` | `ko` | Original language (ISO 639-1 code) |
| `minRating` | `7.5` | Lowest average rating, 0–10 |
| `minVotes` | `200` | Lowest number of votes, 0 or higher |

Example: `/movies/search?decade=1990&minRating=7.5&minVotes=200`

### Error handling

- `400` for invalid input, such as a non-numeric id or a filter outside its range
- `404` when the movie does not exist on TMDB
- `502` when TMDB fails or does not answer

If the cache database is down, `/movies/{id}` falls back to fetching directly from TMDB, so the API keeps working.

## Tech stack

- Kotlin and Ktor
- SQL Server (Azure SQL in the cloud) for caching TMDB responses
- Docker and Docker Compose
- Tests with Ktor's test host and a mocked TMDB client that records what is sent to TMDB
- GitHub Actions: builds and runs all tests on every push

## Running locally

Requires Docker and a free API key from TMDB.

1. Copy `.env.example` to `.env` and fill in the values.
2. Start the API and SQL Server:
   ```
   docker compose up -d --build
   ```
3. Create the table in the database using `db/schema.sql`.
4. Test it: <http://localhost:8080/health>

Run the tests with `./gradlew test`.

## Configuration

| Variable | Description |
|---|---|
| `TMDB_API_KEY` | API key from TMDB |
| `DB_URL` | JDBC URL to SQL Server (defaults to localhost) |
| `DB_USERNAME` | Database user (defaults to `sa`) |
| `DB_PASSWORD` | Database password |
| `CACHE_TTL_HOURS` | How long cached movies are kept (default 24) |

## License

[MIT](LICENSE)
