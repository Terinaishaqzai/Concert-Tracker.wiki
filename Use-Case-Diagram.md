![User_diagram__3_](uploads/efbbde7c41ca69f99988213f9e350f51/User_diagram__3_.png)
> **At a glance:** 3 actors · 5 use cases · 1 include · 1 extend · 1 generalization


This diagram shows who interacts with our app and the goals they can accomplish. It centers on our highest-priority feature,
**Quick View of Concert Tickets**: a busy user sees many concert tickets in one easy-to-read view, with minimal scrolling, few buttons, and no setup required.


## How to Read the Diagram

- **Teal ovals:** goals available to all users
- **Pink ovals:** goals that require an account
- **Solid line:** an actor takes part in that use case
- **Dashed arrow:** «include» (always happens) or «extend» (optional add-on)
- **Hollow triangle:** generalization (Registered User inherits everything a Guest User can do)


## Actors

| Actor | Type | Description |
|---|---|---|
| **Guest User** | Primary (human) | Anyone who opens the app without an account. They want to see upcoming concerts and ticket prices right away, with no sign-up. |
| **Registered User** | Primary (human) | A user with an account. They can do everything a Guest User can, plus save concerts and continue to purchase. |
| **Ticket Provider** | Secondary (external system) | The outside ticketing service/API that supplies concert and ticket data (event name, date, venue, price, availability) and handles the actual purchase. |

## Use Cases

### UC1: View Tickets at a Glance
- **Actor:** Guest User (and Registered User through generalization)
- **Description:** The user opens the app and immediately sees a compact grid of upcoming concerts. Each card shows the artist, date, venue, and lowest price, so many options fit on one screen with minimal scrolling and no customization needed.
- **Relationship:** *Includes* UC3 (Fetch Ticket Listings), because the view always needs fresh data to display.

### UC2: Filter by Date or City
- **Actor:** Guest User (and Registered User through generalization)
- **Description:** The user optionally narrows the quick view to a specific date range or city with a single tap, without leaving the main screen.
- **Relationship:** *Extends* UC1. Filtering is an optional add-on to viewing tickets, and the main view works fully without it.

### UC3: Fetch Ticket Listings
- **Actor:** Ticket Provider
- **Description:** The system requests current concert and ticket data from the Ticket Provider and formats it for the quick view. This runs automatically whenever the quick view loads or a filter is applied.
- **Relationship:** *Included by* UC1.

### UC4: Save Favorite Concert
- **Actor:** Registered User
- **Description:** The user taps a heart icon on a concert card to save it to a favorites list, so they can come back to it later without searching again.

### UC5: Go to Vendor to Buy
- **Actor:** Registered User, Ticket Provider
- **Description:** The user selects a concert and is sent to the Ticket Provider's checkout page to complete the purchase. Our app does not process payments itself.

## Relationships Summary

| Relationship | Between | Meaning |
|---|---|---|
| **Include** | UC1 → UC3 | Viewing tickets always requires fetching listings. |
| **Extend** | UC2 → UC1 | Filtering optionally adds to the basic view. |
| **Generalization** | Registered User → Guest User | A Registered User inherits every use case available to a Guest User, plus their own (UC4, UC5). |



## Revised Use Case Diagram Sprint 1

<img width="1640" height="2310" alt="use_case_sprint1" src="https://github.com/user-attachments/assets/fe0ccd14-b21d-482f-bb05-2176ce8b9804" />


> **At a glance:** 4 actors · 12 use cases · 3 include · 2 extend · 1 generalization

After refining our storyboard and starting the MVP, we updated the use case diagram to match the features we are actually building. Dashed ovals mark new or changed use cases; solid ovals are unchanged from the original diagram.

### Changes

- **System renamed to "Concert Tracker"** to match the name used in our storyboard and app.
- **Search and Filter Concerts (new)** – Guests and registered users search for concerts by artist, date, or location from the main search bar. It «includes» Fetch Ticket Listings because every search pulls results from the ticket API. Related issue: [#2](https://github.com/Terinaishaqzai/Concert-Tracker/issues/2)
- **View Tickets at a Glance (unchanged)** – Shows each listing's name, location/distance, price, date, and seat/row. It still «includes» Fetch Ticket Listings. Related issue: [#3](https://github.com/Terinaishaqzai/Concert-Tracker/issues/3)
- **Sort Results (new)** – Optionally «extends» View Tickets at a Glance so users can reorder results (e.g., by price or date). Related issue: [#3](https://github.com/Terinaishaqzai/Concert-Tracker/issues/3)
- **Compare Vendor Prices (new)** – Lets users compare the same ticket across vendors. It «includes» Fetch Ticket Listings. Related issue: [#1](https://github.com/Terinaishaqzai/Concert-Tracker/issues/1)
- **Go to Vendor to Buy (changed)** – Now available to guest users too, since the Buy button simply redirects to the vendor's site and doesn't require an account. Related issue: [#3](https://github.com/Terinaishaqzai/Concert-Tracker/issues/3)
- **Ask Concert Assistant (new)** – Added the chatbot panel from our storyboard, where users ask questions using example prompts. We added an **AI Assistant (External API)** actor because the chatbot relies on an outside AI service. Related issue: planned for Sprint 2 (issue to be created)
- **Log In (changed)** – Moved to the Guest User actor, because a guest is the one who logs in to become a registered user. Viewing the profile was split into its own use case. Related issue: planned for Sprint 2 (issue to be created)
- **View Profile (new)** – Registered users can view their account info. Related issue: planned for Sprint 2 (issue to be created)
- **Manage Favorites (changed)** – Replaces "Save Favorite Concert" and now covers adding and removing favorites. Related issue: [#4](https://github.com/Terinaishaqzai/Concert-Tracker/issues/4)
- **Get Price Alerts (new)** – Optionally «extends» Manage Favorites so registered users are notified of price changes on saved concerts. Related issue: [#4](https://github.com/Terinaishaqzai/Concert-Tracker/issues/4)
- **View Past Chats/Events (new)** – Matches the storyboard sidebar (e.g., Drake tickets, Harry Styles, Jazz concerts), letting registered users revisit previous chats and events. Related issue: planned for Sprint 2 (issue to be created)

### Sprint Scope Note

Use cases that need saved user data or outside services (Log In, View Profile, Manage Favorites, Get Price Alerts, View Past Chats/Events, Ask Concert Assistant) are planned for Sprint 2, when we add business logic and database persistence. For Sprint 1, the chatbot panel appears in the GUI to match our storyboard, but it is not yet connected to the AI Assistant API. Sprint 1 focuses on the GUI and its interactions.