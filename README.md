# RickandMortyFinal-109
# Rick and Morty Browser

This app extends the Class-2 assignment to support browsing **Characters**, **Episodes**, and **Locations** from the [Rick and Morty API](https://rickandmortyapi.com/).

## Features
- Segmented control for switching between Characters, Episodes, and Locations.
- Search field filters the current resource by name.
- Pagination with **Next/Prev** buttons, driven by the API’s `info.next` and `info.prev`.
- Async/await networking with `URLSession` and safe URL building using `URLComponents`.
- JSON decoding with Codable models for all resources.
- State machine for UI (`idle`, `loading`, `loaded`, `failed`) with:
  - Loading spinner
  - Friendly error messages + Retry
  - Clear empty state

## Cancellation
- Switching resource or updating the search field **cancels any in-flight task**.
- A new task starts fresh, ensuring results always match the current resource and query.
- Search includes a ~300ms debounce to avoid unnecessary calls while typing.

## Known Limitations
- Page indicator only shows total page count (no current page label).
- No detail screens for individual items (list only).
- API errors display a simple message without localized recovery steps.
