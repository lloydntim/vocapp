# ADR 0001: Use a Next.js Backend for Frontend

## Status

Accepted

## Context

The browser needs authenticated access to a separately deployed Express API. Giving client-side JavaScript direct responsibility for access and refresh tokens would increase the token-exposure surface and duplicate refresh/error behaviour across features. Server-rendered routes also need the same authenticated data.

## Decision

Use Next.js route handlers as a Backend for Frontend (BFF). The BFF:

- receives login, verification, refresh, and logout requests;
- stores access and refresh tokens in HTTP-only, same-origin cookies;
- reads the access token on the server and forwards it to Express as a bearer token;
- normalises upstream responses for browser consumers; and
- refreshes short-lived access tokens without exposing them to client-side JavaScript.

The Express API remains independently callable for development and future service clients, but the BFF is the supported browser path.

## Consequences

- Browser token handling is centralised and the client-side token surface is smaller.
- Server-rendered and client-triggered requests share an authentication model.
- The web application owns proxy code and must keep route coverage aligned with the API.
- Two request hops add a small latency and observability cost.
- Cookie attributes and refresh behaviour must be tested at both the BFF and API boundaries.
