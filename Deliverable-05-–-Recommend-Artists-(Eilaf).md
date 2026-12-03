## Overview

For Deliverable 05, I added the **Recommend Artists** feature from our GTA agreement.

When a user opens a concert's details, a **"You might also like"** list appears under the details. It shows up to 3 other upcoming concerts in the same genre, soonest first. Clicking a recommendation opens that concert's details.

The feature is also connected to Terina's **Ask AI** feature. When the user asks *"Why would I like these concerts?"*, the AI prompt uses my recommendations as the related concerts.

Code: [PR #25](https://github.com/Terinaishaqzai/Concert-Tracker/pull/25)

## Recommendation Rules

The rules are in Java in `ConcertRecommendationService`, not in JavaScript.

- Same genre as the opened concert (letter case is ignored)
- Never recommends the opened concert itself
- Only upcoming concerts (past concerts are hidden)
- Sorted soonest first, with at most 3 results
- A missing price is shown as "Price unavailable"
- If nothing matches, the page shows "No other upcoming concerts in this genre yet."

## Layers

**Website → Controller → Service → Repository → SQLite**

| Layer | Code | Job |
| --- | --- | --- |
| UI | `concerttracker.com/index.html` (`loadRecommendations`, `renderRecommendations`) | Asks the server for recommendations and shows the list in the details panel |
| Controller | `ConcertRecommendationController` | Handles `GET /api/concerts/recommendations?id=N` and returns JSON |
| Service | `ConcertRecommendationService` | Applies the recommendation rules |
| Persistence | `ConcertRepository`, `SqliteConcertRepository`, `concerts.db` | Reads the concerts from the database |

API responses:

| Request | Response |
| --- | --- |
| Valid id | `200` with a list of up to 3 concerts |
| Missing or non-number id | `400 {"error":"Invalid concert"}` |
| Id that does not exist | `404 {"error":"Concert not found"}` |

## Changes to Shared Files

- `App.java`: created the recommendation service and controller and added the `/api/concerts/recommendations` route.
- `schema.sql`: added 4 sample concerts (Pop Night Live, Summer Pop Fest, Hip-Hop All Stars, Symphony Under the Stars) so each genre has upcoming matches. Before this, no upcoming concert shared a genre with another one, so the list would always be empty.
- `index.html`: added the "You might also like" section to the concert details panel.
- `ConcertAiService.java`: Terina's `relatedTo()` method was a placeholder meant to be swapped for the recommendation service. It now calls `ConcertRecommendationService`, so Ask AI only receives upcoming related concerts.

## Software Reuse

- Reused the shared `Concert` model, `ConcertRepository` interface and `SqliteConcertRepository` from Deliverable 04.
- Reused `findById()` (added by Terina) and `ConcertNotFoundException` (Terina's details feature).
- Reused the "Price unavailable" label from `ConcertSearchService`.
- The UI reuses Terina's details panel and `onCardClick()`, so clicking a recommendation opens it the same way as clicking a card.

## Testing

`ConcertRecommendationServiceTest` has 7 JUnit tests using a fake repository:

1. Recommends concerts in the same genre, ignoring letter case
2. Never recommends the opened concert
3. Hides past concerts
4. Sorts soonest first and returns at most 3
5. Labels a missing price "Price unavailable"
6. Returns an empty list when nothing matches
7. Throws `ConcertNotFoundException` for an unknown id

All tests pass, and the GitHub build check passed on PR #25.

## Diagrams

Files are in `docs/diagrams/eilaf/recommend/` (PNG images and editable `.puml` files).

### 1. Conceptual Class Diagram
![Conceptual class diagram](https://github.com/Terinaishaqzai/Concert-Tracker/blob/EilafAnwar-Recommend/docs/diagrams/eilaf/recommend/1-recommend-conceptual-class.png?raw=true)

### 2. Detailed Class Diagram
![Detailed class diagram](https://github.com/Terinaishaqzai/Concert-Tracker/blob/EilafAnwar-Recommend/docs/diagrams/eilaf/recommend/2-recommend-detailed-class.png?raw=true)

### 3. Sequence Diagram – Normal Case
Opening a concert and loading its recommendations.

![Normal sequence diagram](https://github.com/Terinaishaqzai/Concert-Tracker/blob/EilafAnwar-Recommend/docs/diagrams/eilaf/recommend/3-recommend-sequence-normal.png?raw=true)

### 4. Sequence Diagram – Alternate Cases
Invalid id, concert not found, and no matching concerts.

![Alternate sequence diagram](https://github.com/Terinaishaqzai/Concert-Tracker/blob/EilafAnwar-Recommend/docs/diagrams/eilaf/recommend/4-recommend-sequence-alternate.png?raw=true)

## Review

Reviewer: Terina Ishaqzai (PR #25)