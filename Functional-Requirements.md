Status on 08.12.2026, version 0.9. The full SRS with user stories is on the [Requirements (SRS)](Requirements-SRS) page.

| ID | Requirement | Priority | Status |
|---|---|---|---|
| FR-01 | The system shall let a visitor register with a unique username, an email address and a password. | Must | Done |
| FR-02 | The system shall let a registered user log in and log out. | Must | Done |
| FR-03 | The system shall let a logged-in user change their password. | Should | Not done (#24) |
| FR-04 | The system shall issue an API token to a registered user who sends valid credentials. | Must | Done |
| FR-05 | The system shall show a public profile for each user: username, bio, crafts added, stories written, follower and following counts. | Must | Done |
| FR-06 | The system shall let a user edit their own bio and region. | Should | Not done (#22) |
| FR-07 | The system shall let a logged-in user add a craft with title, description, craft type, region and one photo. | Must | Done |
| FR-08 | The system shall list crafts newest first, paginated. | Must | Done |
| FR-09 | The system shall show a craft detail page with all its fields, its contributor and its making stories. | Must | Done |
| FR-10 | The system shall let only the contributor edit or delete their own craft. | Should | Done |
| FR-11 | The system shall restrict craft type to a predefined list. | Must | Done |
| FR-12 | The system shall accept only image files up to 5 MB as craft photos. | Should | Done |
| FR-13 | The system shall let a logged-in user add a making story to a craft. | Must | Done |
| FR-14 | The system shall allow at most one making story per user per craft, and only the author may edit or delete it. | Should | Not done (#20) |
| FR-15 | The system shall list a craft's making stories oldest first, each with author and date. | Must | Done |
| FR-16 | The system shall let a logged-in user follow and unfollow another user. A user cannot follow themselves or follow the same user twice. | Must | Done |
| FR-17 | The system shall show the followers and the followed users of a user. | Should | Not done (#23) |
| FR-18 | The system shall show a logged-in user a feed of crafts added by the users they follow, newest first, paginated. | Must | Done |
| FR-19 | The system shall show guidance when the feed is empty. | Should | Done |
| FR-20 | The system shall filter crafts by craft type. | Must | Done |
| FR-21 | The system shall filter crafts by region (case-insensitive, partial match). | Must | Done |
| FR-22 | The system shall search crafts by keyword in title and description. | Should | Done |
| FR-23 | The system shall allow combining the type filter, the region filter and the keyword search. | Should | Done |
| FR-24 | The system shall let a moderator edit or delete any craft or story and deactivate users through the Django admin. | Must | Done |
| FR-25 | The system shall let a logged-in user report a craft or story as inappropriate. | Could | Dropped (#26) |
| FR-26 | The system shall expose the functionality above through a REST API documented with OpenAPI and Swagger UI. | Must | Done |
| FR-27 | The system shall not contain any price, payment, auction or sale feature. | Must | Done |
| FR-28 | The system shall let a contributor mark where a craft comes from by clicking on a map, and shall show all crafts with a location as pins on a map page. Latitude must be between -90 and 90 and longitude between -180 and 180. Added after the MVP feedback. | Should | Done |
| FR-29 | The system shall let a contributor add the materials and the technique of a craft and show them on the craft page and in the API. Added after the MVP feedback. | Should | Done |
| FR-30 | The system shall let the contributor of a craft add parts to it, each with a name and a description, for crafts made of several pieces. Parts shall be shown on the craft page and in the API. | Could | Done |

25 of 30 done. Non-functional requirements are in section 6 of the [SRS](Requirements-SRS).
