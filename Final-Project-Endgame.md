## Agreement Minutes with the GTA (November 20)

**Outcome:** The GTA approved our current MVP and agreed on the scope of the final sprint.

**Agreed final feature:** Add one new feature from the three remaining features on our Wiki:
1. Compare Prices
2. Learn User Preferences
3. Recommend Artists

Or add an AI chatbot to our website.

**What we chose:**
- **Recommend Artists** (issue [#5 Artist Recommendations & Preferences](https://github.com/Terinaishaqzai/Concert-Tracker/issues/5)): when a user opens a concert, the site suggests up to 3 upcoming concerts in the same genre.
- **Ask AI (Patriot AI):** instead of a full chatbot, an Ask AI pop-up on the concert details with three example questions, which sends the opened concert and its recommended concerts as context.

**Changes needed to meet the sprint instructions:**
- Every team member writes code for the final sprint, with 4 design diagrams and a teammate's approval on their pull request.
- All feature data is stored in the SQLite database (no hard-coded data).
- Search, ZIP filtering, and sorting work together without losing filters.


# Technology Used

Development: Java 17, JDK HttpServer, SQLite, and JDBC.

Testing and Build Tools: JUnit 5 and Maven.

Design and Documentation: PlantUML.

Team Collaboration: GitHub issues, pull requests, code reviews, and wiki pages.

The implementation followed the project’s layered architecture, using the repository pattern and dependency inversion to keep the components organized, reusable, and easier to maintain.


# Individual Contributions

## Eilaf Anwar – Contributions (Deliverables 1–5)
Deliverables 1–3: Requirements, Design, and MVP
Wrote issue #4, Follow Artists and Get Concert Alerts, including the user story, target user, value, priority, and time estimate.
Completed User Story #3.3.
Created the Use Case Diagram and completed all subsequent updates, including changing “Save Favorite Concert” to “Manage Favorites” and adding “Get Price Alerts.”
Completed the MVP Project Management section.

Deliverable 4: Concert Search (Issue #2)
Developed ConcertSearchService and ConcertSearchController with the endpoint GET /api/concerts/search?q= to allow users to search for concerts by artist, genre, venue, or city. The search is case-insensitive, displays only upcoming concerts, and sorts results by the closest date. Concerts without pricing information display “Price unavailable.”

Implemented the initial Java backend structure, including the Concert model, ConcertRepository interface, SqliteConcertRepository, App.java, schema.sql, and pom.xml. These components were later reused by other team members for their features.

(Eliaf)Wrote JUnit tests to verify the search functionality.
Created four UML diagrams, available in docs/diagrams/eilaf/.
Submitted PR #16, which was reviewed and approved by Shuai.
Reviewed and merged PRs #15, #17, and #20, and resolved a merge conflict in App.java.

(Eliaf) Deliverable 5: Recommend Artists
Individual contribution: 100% of the assigned feature
Developed ConcertRecommendationService to recommend up to three upcoming concerts in the same genre, sorted by the closest date. The service excludes past concerts and the concert currently being viewed. Concerts without pricing information display “Price unavailable.”
Implemented ConcertRecommendationController with the endpoint GET /api/concerts/recommendations?id=N, returning a 400 error for invalid IDs and a 404 error when a concert is not found.
Added the “You might also like” section to the existing concert details panel.

(Eliaf) Integrated the recommendation service with the Ask AI feature so that both features use the same recommendation logic.
Added four sample concerts to schema.sql to support recommendations across genres.
Wrote seven JUnit tests and created four UML diagrams, available in docs/diagrams/eilaf/recommend/.
Submitted PR #25, which was reviewed and approved by Terina.
Reviewed PRs #22 and #26, including approving PR #26.
Documented the feature on the wiki page

Deliverable 05 – Recommend Artists (Eilaf).
## Terina 
Ask AI ("Patriot AI") lets a user open a concert, pick one of three questions (why like, best value, plan ahead), and read an answer from Patriot AI in a pop up.
- Backend: ConcertAiService, ConcertAiController (POST /api/concerts/ai), and an AiClient interface with PatriotAiClient (real) and StubAiClient (demo).
• Front end: the Ask AI pop up and right panel question buttons in index.html, the details panel that opens under the clicked concert, and the page scrolling fix.
• Diagrams: docs/diagrams/terina/


## Shuai

I added price sorting from low to high and high to low. For a price range like $80–500, the code uses the lowest price, which is $80. Missing or invalid prices stay at the end in both directions.
For the final sprint, I fixed how search, ZIP filtering, and sorting work together. Changing the sort order now keeps the search text and ZIP. Clearing the ZIP keeps the search text and sort order.
The concert cards and Quick View table show the same results. Invalid ZIP codes show an error message. Older requests cannot replace newer results.

## Nathan
For Deliverable 5, I implemented the concert history feature, which allows users to automatically save a concert anytime they view it (open its details), making it easier to quickly return to concerts that once piqued their interest. This history is persistent between reloads, and is ordered top-to-bottom by the date the concert was viewed.

# Change Log
## Eilaf Anwar
Use Case Diagram: During Sprint 1, while revising the diagram, I changed “Save Favorite Concert” to “Manage Favorites” and added “Get Price Alerts” to better reflect the system’s functionality.

Sample Data: During the implementation of Deliverable 5, I noticed that no upcoming concerts shared the same genre, which caused the recommendations section to return empty results. To address this, I added four sample concerts to schema.sql.

Ask AI Integration: Replaced the related-concerts placeholder with the recommendation service to provide consistent recommendations and exclude past concerts.
## Shuai 
Links
Original price sorting: https://github.com/Terinaishaqzai/Concert-Tracker/pull/15
Final filter integration: https://github.com/Terinaishaqzai/Concert-Tracker/pull/24
Final diagrams: docs/diagrams/shuai/integration/

## Greyson Buchanan
Storyboards: Storyboards were updated after Sprint completion to match delivered product. 
Debugging & Initialization help during final pair programming meeting.
Reviewed and approved PR.

# Code Reuse

## Eilaf 
For Deliverable 5, I reused several components from the existing project:

The shared Concert model, ConcertRepository, and SqliteConcertRepository from Deliverable 4.
The findById() method and ConcertNotFoundException implemented by Terina.
The “Price unavailable” label from my concert search feature in Deliverable 4.
The concert details panel and onCardClick() function implemented by Terina.

Reusing these components helped avoid unnecessary code duplication, maintain consistency between features, and integrate the recommendation feature into the existing system without major changes to the project structure.

## Shuai 
Design and reuse
I reused the existing search, ZIP, and price sorting services. The code searches first, filters by ZIP, and then sorts the results. This keeps the code simple and avoids reading the database again.
I kept the existing ZIP rule, which matches the first three digits. I also kept the existing rules for upcoming concerts and missing prices.

## Nathan
Concert history reused certain components from the existing project. It used the `Concert`, `ConcertRepository`, and `SqliteConcertRepository` to get Concert information by its ID, and the `onCardClick()` from concert details was modified to also call the history `addEntry()` function.

# Takeaways

Version Control had a learning curve, but became extremely useful as the project became more complex and more branches were made. Written and digital communication could not substitute verbal and live communication.

Pair Programming provided high value help, especially with debugging.

Terina Design Decisions:
1. AI behind an interface. The service depends on AiClient, so tests and demos run with the stub and need no key or network.
2. Fixed question ids. The browser sends why-like, best-value or plan-ahead, and the server builds the prompt (today's date, the opened concert, up to 3 related concerts, the question).
3. Reuses Eilaf's recommendations. The related concerts in the prompt come from ConcertRecommendationService.
4. Settings in environment variables (URL, header name, key, model), so the key is never in the repository.

Problems found at design time
1. Calling Patriot AI directly would make every test need a key and a network, so we added the interface and stub.
2. Ask AI and Recommendations both needed related concerts, so Ask AI calls the recommendation service instead of duplicating the lookup.


## UX Refinements
•   Details open under the clicked concert and close on a second click.
•   The right panel questions now open the Ask AI pop up.
•   The page scrolls again, so lower concerts and the details panel can be reached.

