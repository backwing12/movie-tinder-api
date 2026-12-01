# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The project has no versioned releases yet, so entries are grouped by date.

## [Unreleased]

## 2026-12-01
### Added
- README describing the API: endpoints, filters, error handling, tech stack and how to run it locally. Replaces the Ktor template.
- Azure Key Vault (`kv-movietinder-vosgraff`, Sweden Central) with the RBAC permission model, holding the secrets `DB-PASSWORD` and `TMDB-API-KEY`.
- User-assigned managed identity `id-movietinder` with read-only access to the secrets (Key Vault Secrets User), ready to be attached to the Container App so no passwords need to be stored in the app.
- Azure Container Registry (`crmovietindervosgraff`) holding the Docker image. Built locally and pushed with a short-lived token, since ACR Tasks are not available on free credit subscriptions.
- The API runs in Azure Container Apps (`ca-movietinder`, Sweden Central) over HTTPS. Secrets come from Key Vault through the managed identity, the cache uses Azure SQL, and it scales between 0 and 1 replica.
- Logging of errors when reading from or writing to the cache, and when TMDB fails. These errors used to be swallowed without a trace, which hid a wrong database password in Azure.

## 2026-11-30
### Added
- Azure SQL database (serverless, free offer, Sweden Central) with the `movie_cache` table. Tested end to end: the API running locally cached a movie in Azure SQL.

### Changed
- Database username is configurable through `DB_USERNAME` (defaults to `sa`, which the local Docker setup uses), so the same build can connect to Azure SQL.
- The date range for `decade` is now calculated after all filters are validated.

## 2026-11-26
### Added
- `minRating` filter in `/movies/search`, passed on to TMDB as `vote_average.gte`. Accepts decimals; values that are not a number or outside 0–10 return 400.
- `minVotes` filter, passed on to TMDB as `vote_count.gte`, to leave out films with only a handful of votes. Must be a whole number, 0 or higher, otherwise 400.
- Tests for both filters, checking what is sent to TMDB and that invalid values return 400.

## 2026-11-25
### Added
- Filters in `/movies/search`, passed on to TMDB: `genre` (as `with_genres`), `decade` (as a release date range, e.g. 1980 gives 1980-01-01 to 1989-12-31) and `language` (as `with_original_language`). Filters can be combined.
- Validation of `decade`: it must be a year ending in 0, from 1900 up to the next decade, otherwise 400. The upper limit follows the current year.
- Tests that check what is sent to TMDB, using a mocked client that records the request.

## 2026-11-24
### Added
- `GET /movies/search` endpoint that proxies TMDB's `discover/movie`, with an optional `page` query parameter (defaults to 1).
- Validation of `page`: values that are not a number, or outside 1–500 (TMDB's limit), return 400.
- Tests for valid and invalid pages, using a mocked TMDB client.

## 2026-11-20
### Added
- `docker-compose.yml` that starts the API and SQL Server together, with a named volume so cached data survives restarts.
- `.env.example` documenting the required environment variables.
- Test that `/movies/{id}` still returns the movie from TMDB when the cache database is down.

### Changed
- Database URL is configurable through `DB_URL`, so the same image runs locally and in Docker Compose.

### Fixed
- `/movies/{id}` no longer fails when the cache database is unavailable. Read and write errors fall back to fetching directly from TMDB.

## 2026-11-19
### Added
- SQL Server schema and `MovieCache` class for storing TMDB responses.
- Caching in `/movies/{id}`: responses are reused for 24 hours and refreshed when stale.
- Cache TTL configurable in `application.yaml`.

## 2026-11-18
### Added
- `/movies/{id}` endpoint that proxies TMDB, with the API key read from an environment variable.
- Error handling with proper status codes: 400 for an invalid id, 404 when the movie does not exist, 502 when TMDB fails.
- Tests for these cases using a mocked TMDB client.

## 2026-11-17
### Added
- Dockerfile and `.dockerignore` for running the API in a container.

## 2026-11-16
### Added
- Ktor project skeleton with a `/health` endpoint and test.
- GitHub Actions workflow that builds and runs the tests on every push.
- Project plan.
