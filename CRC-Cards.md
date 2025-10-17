# CRC Cards (Object-Oriented Analysis)

### Class: Admin

| **Responsibilities** | **Collaborators** |
|----------------------|--------------------|
| Acts as a moderator for the app | Entrant |
| Removes any inappropriate content (events, profiles, images, etc.) | Organizer |
| Log in and log out | Event |
| View notification log | Profile/User |
|  | Notification |

---

### Class: Entrant

| **Responsibilities** | **Collaborators** |
|----------------------|--------------------|
| Represents the main users of the app | Organizer |
| Join events | Event |
| Receive notifications from organizers | Profile/User |
| Log in and log out | Notifications |

---

### Class: Organizer

| **Responsibilities** | **Collaborators** |
|----------------------|--------------------|
| Creates events for entrants | Entrant |
| Sends notifications to entrants (usually about events) | Event |
| Log in and log out | Profile/User |
|  | Notifications |

---

### Class: Event

| **Responsibilities** | **Collaborators** |
|----------------------|--------------------|
| Represents an event created by an organizer | Entrant |
| Allows entrants to join | Organizer |
| Sends notifications to entrants | Notification |

---

### Class: Notification

| **Responsibilities** | **Collaborators** |
|----------------------|--------------------|
| Provides information about an event from organizer to entrant | Entrant |
| Can be ignored or viewed by entrants | Organizer |
| Can be viewed by admins | Admin |
| Associated with a specific event | Event |

---

### Class: Image/Poster

| **Responsibilities** | **Collaborators** |
|----------------------|--------------------|
| Created and uploaded by organizers | Entrant |
| Viewed by entrants | Organizer |
| Can be removed or viewed by admins and organizers | Admin |
| Usually associated with events | Event |

---

### Class: Profile/User

| **Responsibilities** | **Collaborators** |
|----------------------|--------------------|
| Common parent category for Entrant, Organizer, and Admin | Entrant |
| Provides shared name and password fields | Organizer |
| Supports login for all roles | Admin |

*Note: Depending on implementation, this class may not be strictly required.*
