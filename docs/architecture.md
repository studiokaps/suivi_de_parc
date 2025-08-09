# Architecture

This project is split into two main parts.

## Backend

A FastAPI application exposing a `/health` endpoint for status checks.

## Frontend

A React (Vite + TypeScript) interface that calls the API to display the health status.

## Tests

- Backend tests use `pytest`.
- Frontend tests use `vitest` with Testing Library.
