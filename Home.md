# Requirements
Requirements written in **bold** are on the primary todo list.

## Functional requirements
- [ ] live updates
- [ ] two modules: client and server;
  - client provides UI and query server for the data;
  - server works as API provider only (but may contain view rendering for prototyping);
  - server provides data access as a REST endpoints (data init, ? fallback) and by websockets for synchronization purposes;
  - ? we actually may want to go websockets-only, providing REST-like interface over websockets instead. Be sure access checks works automagically this way, or implement manual checks if this is not the case;
- [ ] ? Auth0 for auth

### Retrospective
- [ ] **can be created, deleted**
- [ ] Users can be invited to retro by link
- [ ] can be configured: steps, card categories, amount of votes per user and per card
- [ ] can be exported to GoogleDocs, xslx etc?
- [ ] can be imported as well to provide smooth start with the previous retro items;
- [ ] auto import or one-click import for teams

### Cards
- [ ] **can be created, edited, deleted, merged**
- [ ] **belong in the category**
- [ ] **can be voted on**
- [ ] **have limit on votes per card from one user**
- [ ] can be sorted by votes and/or category

### Users
- [ ] ? can login with Google
- [ ] **have partial view of cards (only mine)**
- [ ] have roles: facilitator, participant
- [ ] **have vote limit per user**
- [ ] role can be changed within retrospective by facilitator
- [ ] can choose their name and avatar

### Steps(Phases)
- [ ] may be predefined at first (creating cards, voting, review, action items), configurable in the future
- [ ] **should be synchronized across users**
- [ ] **should define user permissions**
- [ ] have countdown

### Action Items
- [ ] **have description, target date**
- [ ] can be assigned to the user
- [ ] are associated with a card

### Teams
stable user groups
- [ ] have users (many-to-many)
- [ ] may be edited (by whom?)
- ? do Retros belongs to teams, or would it be only a fast way to grant provide access to multiple users?
