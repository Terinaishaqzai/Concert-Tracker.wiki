# Use Case Diagram: Concert Quick View

![User_Diagram__2_](uploads/3528c83ec359dff930d46ccbda53233c/User_Diagram__2_.png)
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