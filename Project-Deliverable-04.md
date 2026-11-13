# Project Deliverable 04 – Business Logic Mini-Sprint

## Overview

Concert Tracker helps users find concerts and view ticket information. Our previous MVP used HTML, CSS, JavaScript, and sample concert data.

For this deliverable, we added Java business logic and SQLite database access. Our five tasks are Search Bar, Price Sorting, Quick View, ZIP Code Filter, and Concert Details.

This page is a draft based on the work available on November 13, 2026. We will update it as the remaining work is completed.

## 1. Change Log

### Previous MVP

During our November 4 meeting, we decided to start with sample data instead of a live ticket API.

The previous website showed concert cards and a Quick View table. Users could switch between the two views. However, the search bar and ZIP Code input did not filter the data.

### Changes for Deliverable 04

On November 12 and 13, we added business logic and database access.

| Area | Before | Change for this deliverable |
| --- | --- | --- |
| Search | The search bar was only a page element. | Java searches upcoming concerts by artist, genre, venue, or city. |
| Price Sorting | There was no working price sorting. | Users can sort by minimum ticket price in either direction. |
| Concert Details | Cards showed basic information. | Clicking a card opens a details panel with information from the database. |
| Data | The page used fixed examples. | The backend reads sample records from SQLite. |
| Architecture | Most behavior was in the webpage. | Controllers, services, and repositories now have separate jobs. |
| Quick View | JavaScript switched between cards and a table. | The current main page updates both views with server results. Nathan also uploaded a Java display service for further integration. |
| ZIP Code Filter | The input did not filter concerts. | Greyson is working on this feature and will add his final update. |

The MVP still uses sample concert records. We have not added a live ticket API.

### Changes Found During Review

Eilaf reviewed Shuai’s first price sorting version on November 12. The service worked, but it still needed a website connection.

Shuai added a sorting controller, registered the route in `App.java`, and added a sort menu to the webpage. He also added the controller to the sequence diagrams and removed old diagram notes.

The sorting code and tests were moved into `backend`. The old standalone folder and duplicate test-support classes were removed.

During integration, Eilaf found a conflict in `App.java` between the sorting and details routes. She kept both routes, checked the combined features, and merged the changes.

## 2. Technology Used

| Technology or Pattern | How we used it |
| --- | --- |
| HTML | Builds the search form, concert cards, table, and details panel. |
| CSS | Controls the website layout and appearance. |
| JavaScript | Sends requests to the server and displays the returned results. |
| Java 17 | Provides the backend language and target version. |
| Java HttpServer | Receives requests and connects them to controller methods. |
| HTTP and JSON | Let the webpage exchange concert data with the backend. |
| SQLite | Stores the sample concert records. |
| JDBC and Xerial sqlite-jdbc | Allow Java repositories to read SQLite data. |
| Maven | Manages dependencies, builds the backend, and runs tests. |
| JUnit 5 | Tests the search, sorting, and details logic. |
| GitHub | Stores code, diagrams, pull requests, reviews, and the Wiki. |
| Layered Architecture | Separates the UI, application logic, and persistence code. |
| Repository Pattern | Lets services use the ConcertRepository interface instead of depending directly on SQLite. |

Our main request flow is:

**Website → Controller → Service → Repository → SQLite**

The service contains the feature rules. The controller handles requests and responses. The repository handles database access.

## 3. Contributions and Design Decisions

### Eilaf Anwar – Search Bar

Eilaf implemented the search feature and the shared backend foundation.

Her work includes:

- `ConcertSearchService`
- `ConcertSearchController`
- `ConcertRepository`
- `SqliteConcertRepository`
- The `Concert` model
- Database setup and sample data
- The webpage search connection

Search ignores letter case and only returns upcoming concerts. A blank search returns all upcoming concerts. Results are ordered by date. Missing prices are shown as “Price unavailable.”

Eilaf provided four diagrams: a conceptual class diagram, a detailed class diagram, a normal search sequence, and an empty-query/no-results sequence.

Her diagrams are in `docs/diagrams/eilaf/`. Her search feature was submitted in [PR #16](https://github.com/Terinaishaqzai/Concert-Tracker/pull/16).

### Shuai Zheng – Price Sorting

Shuai implemented `ConcertPriceSortService` and `ConcertPriceSortController`.

Users can select low-to-high or high-to-low sorting. A range such as “$80-500” is compared using 80. Missing or invalid prices stay last in both directions. Equal prices keep their original order.

The service returns a new list without changing the original list. The controller uses the existing search service first, so sorting keeps the search query and upcoming-concert rules.

Shuai also added the webpage sort menu, tests, and four diagrams. The diagrams include a conceptual class diagram, a detailed class diagram, and ascending and descending sequence diagrams.

The diagram images are named `Shuai_Zheng_PriceSort_*.png` in the repository root. The editable PowerPoint is in `docs/diagrams/shuai/`.

His feature was submitted in [PR #15](https://github.com/Terinaishaqzai/Concert-Tracker/pull/15).

### Nathan Hines – Quick View

Nathan uploaded `ConcertDisplayService`, HTML templates, a sample test program, and four diagrams.

The service accepts a list of concerts and generates card or list HTML. It can change the view mode and generate updated HTML when the concert list changes. An invalid view mode returns to the default card mode.

His diagrams show the conceptual classes, detailed classes, default display flow, and button-press flow.

The files are in `NathanHinesCodeD4/` on the [NateH-QuickView-ConcertDisplay branch](https://github.com/Terinaishaqzai/Concert-Tracker/tree/NateH-QuickView-ConcertDisplay).

The sample program compiled and generated both card and list HTML. However, this Java display service is not included in the supplied main version. The controller connection shown in its diagrams still needs to be completed and checked.

### Greyson – ZIP Code Filter

Greyson is responsible for ZIP Code filtering.

Zip Code Filtering allows users to enter 5-digit ZIP to find matching & nearby concerts.
UI Layer: ZIP search & handler in index. Display results & zip data to quick view
App Layer: ConcertZipController &  ConcertZipService: Validate ZIP & find Nearby, search through ConcertSearchService
Persistence: Add zip_code fields for data & display in sql repository & JSON

Update constructors for new zip_code data field in Concert 

Passed ConcertZipServiceTest

Design diagrams: [docs/diagrams/greyson](https://github.com/Terinaishaqzai/Concert-Tracker/tree/main/docs/diagrams/greyson)


### Terina Ishaqzai – Concert Details

Terina implemented the Concert Details feature across the webpage, service, and persistence layers.

Her work includes:

- `ConcertDetailsController`
- `ConcertDetailsService`
- `ConcertDetails`
- `ConcertNotFoundException`
- A details panel in the webpage
- `findById()` support in the repository

The service decides whether an event is upcoming or ended, calculates the days until the event, and provides a missing-price label.

An unknown ID returns a not-found response. For an ended event, the details panel does not show the Buy Tickets link.

Terina added four diagrams covering conceptual classes, detailed classes, a normal details request, and edge cases.

Her diagrams are in `docs/diagrams/terina/`. Her feature was submitted in [PR #17](https://github.com/Terinaishaqzai/Concert-Tracker/pull/17).

### Reviews and Integration

- Eilaf reviewed Shuai’s code and diagrams. Shuai made the requested changes, and Eilaf approved the updated work.
- Shuai reviewed and approved Eilaf’s search feature.
- Shuai reviewed and approved Terina’s details feature.
- Eilaf handled the merges for search, price sorting, and concert details.
- Nathan’s final integration and peer review still need confirmation.
- Greyson’s final submission and peer review are pending.

The feature owners are listed above. For files edited by more than one person, the team still needs to confirm the contribution percentages before the final Wiki update.

### Testing and Current Status

The supplied main version builds successfully. Maven runs 18 test methods with no failures.

These include:

- 6 search tests
- 4 details tests
- 7 sorting tests using HTTP and a temporary SQLite database
- 1 test method that runs the original 22 sorting checks

The 22 checks are included inside the Maven run, so they should not be added to the total as 22 more JUnit test methods.

Eilaf also reported that search, sorting, and details worked together during her integration check.

Search, Price Sorting, and Concert Details are now in main. Nathan’s Java display service still needs integration. Greyson’s ZIP Code Filter is still in progress.

## 4. Software Reuse

### Shared Backend

Shuai and Terina reused Eilaf’s shared backend classes and database structure.

Shuai used the existing `Concert` model, repository interface, and search service. This avoided creating another database or repeating the search rules.

Terina reused the same model and repository structure. She added `findById()` for details requests. Its default implementation keeps the repository usable by existing lambda-based tests.

Nathan’s uploaded display code uses the same `Concert` model as the backend. His display templates also follow the existing card and table layout.

### Previous Website

The previous MVP provided the starting webpage.

Nathan created the original concert list. Greyson created the original Quick View switch. Terina combined the earlier website parts.

The current work builds on this page instead of starting a new website for every feature.

### Libraries and Resources

The project uses the Xerial SQLite JDBC driver and JUnit Jupiter through Maven. The webpage also uses placeholder concert images from placehold.co.

Any additional tutorial or copied-code sources should be added by the member who used them. No additional tutorial sources were provided for this draft.

### Benefits and Challenges

Reuse helped the team keep the same concert fields, database, and webpage structure. It reduced repeated work.

Shared files also required coordination. For example, search, sorting, and details all needed changes in `App.java` and `index.html`. We used pull requests and reviews to check these changes and keep the required routes.

We removed the old sorting test-support copies after using the shared backend, so the main project has one shared `Concert` class.