## User Stories

### General Index

| ID | User Story | Assignee |
|----|------------|----------|
| [HU-01](#hu-01---user-registration) | As a tourist, I want to register on the platform to access the system's features. | Valentina Hernández Restrepo |
| [HU-02](#hu-02---login) | As a tourist, I want to log in to access my account securely. | Valentina Hernández Restrepo |
| [HU-03](#hu-03---browse-ecotourism-locations) | As a tourist, I want to browse available ecotourism locations to discover sustainable tourism options in Risaralda. | Camilo Marín Zapata |
| [HU-04](#hu-04---browse-ecotourism-accommodations) | As a tourist, I want to browse ecotourism accommodations to plan my stay responsibly. | Camilo Marín Zapata |
| [HU-05](#hu-05---filter-by-municipality) | As a tourist, I want to filter locations and activities by municipality to find specific options within Risaralda. | Camilo Marín Zapata |
| [HU-06](#hu-06---view-location-or-accommodation-detail) | As a tourist, I want to view detailed information about each location or accommodation to make better decisions. | Camilo Marín Zapata |
| [HU-07](#hu-07---view-and-edit-profile) | As a tourist, I want to view and edit my profile to keep my personal information up to date. | Camilo Marín Zapata |
| [HU-08](#hu-08---comments-and-reviews) | As a tourist, I want to leave comments and reviews on locations and accommodations I visited to share my experience. | Valentina Hernández Restrepo |
| [HU-09](#hu-09---favorites) | As a tourist, I want to save locations to my favorites to easily access them later. | Valentina Hernández Restrepo |
| [HU-10](#hu-10---interactive-map) | As a tourist, I want to see locations and accommodations on an interactive map to easily find them within Risaralda. | Valentina Hernández Restrepo |
| [HU-11](#hu-11---logout) | As a tourist, I want to log out to protect my personal information. | Valentina Hernández Restrepo |
| [HU-12](#hu-12---administrator-login) | As an administrator, I want to log in to manage the platform securely. | Alejandro Bravo |
| [HU-13](#hu-13---user-management) | As an administrator, I want to manage system users to control platform access. | Alejandro Bravo |
| [HU-14](#hu-14---register-ecotourism-locations) | As an administrator, I want to register new ecotourism locations to expand the platform's tourism catalog. | Alejandro Bravo |
| [HU-15](#hu-15---editdelete-ecotourism-locations) | As an administrator, I want to edit or delete ecotourism locations to keep information up to date. | Alejandro Bravo |
| [HU-16](#hu-16---accommodation-management) | As an administrator, I want to register, edit, and delete ecotourism accommodations to provide reliable information to users. | Alejandro Bravo |
| [HU-17](#hu-17---general-content-administration) | As an administrator, I want to manage all system content to keep the platform organized and current. | Alejandro Bravo |

---

## Valentina Hernández Restrepo

> Responsible for user authentication and interaction features: registration, login, comments, favorites, interactive map, and logout.

---

### HU-01 - User Registration

| Field | Detail |
|-------|--------|
| **ID** | HU-01 |
| **Role** | User |
| **Assignee** | Valentina Hernández Restrepo |
| **Priority** | High |

**Story:**
> As a tourist, I want to register on the platform to access the system's features.

**Acceptance Criteria:**

- **Given** that the user is not registered in the system,
- **When** they correctly enter their personal data (name, email, password),
- **Then** the system creates their account and allows them to access the platform.

**Additional Criteria:**
- The system validates that the email is not already registered.
- The password must meet minimum security requirements.
- After successful registration, the user is redirected to the platform's home page.

**Mockup:**

<img width="730" height="557" alt="registration" src="https://github.com/user-attachments/assets/302e5055-be57-4a1c-937a-4b8c6afd3b73" />

---

### HU-02 - Login

| Field | Detail |
|-------|--------|
| **ID** | HU-02 |
| **Role** | User |
| **Assignee** | Valentina Hernández Restrepo |
| **Priority** | High |

**Story:**
> As a tourist, I want to log in to access my account securely.

**Acceptance Criteria:**

- **Given** that the user is registered in the system,
- **When** they enter valid credentials (email and password),
- **Then** they gain access to the system with their account.

**Additional Criteria:**
- If the credentials are incorrect, the system displays an error message.
- The system keeps the session active until the user decides to log out.

**Mockup:**

<img width="730" height="557" alt="login" src="https://github.com/user-attachments/assets/44591228-dcad-4535-95f0-2410fd55b98b" />

---

### HU-08 - Comments and Reviews

| Field | Detail |
|-------|--------|
| **ID** | HU-08 |
| **Role** | User |
| **Assignee** | Valentina Hernández Restrepo |
| **Priority** | Medium |

**Story:**
> As a tourist, I want to leave comments and reviews on locations and accommodations I visited to share my experience with other users.

**Acceptance Criteria:**

- **Given** that the user is authenticated in the system,
- **When** they navigate to a location or accommodation page and submit their comment,
- **Then** the system saves and publicly displays the review.

**Additional Criteria:**
- Only authenticated users can post comments.
- The user can view their own reviews on their profile.
- Comments are displayed sorted by publication date.

**Mockup:**

<img width="557" height="730" alt="comments" src="https://github.com/user-attachments/assets/280279d7-2f48-41c2-9d51-07146223087a" />

---

### HU-09 - Favorites

| Field | Detail |
|-------|--------|
| **ID** | HU-09 |
| **Role** | User |
| **Assignee** | Valentina Hernández Restrepo |
| **Priority** | Medium |

**Story:**
> As a tourist, I want to save locations to my favorites to easily access them later.

**Acceptance Criteria:**

- **Given** that the user is authenticated,
- **When** they mark a location or accommodation as a favorite,
- **Then** the system adds it to their personal favorites list.

**Additional Criteria:**
- The user can view all their favorites in a dedicated section.
- The user can remove a location from their favorites at any time.
- The favorites indicator (icon) reflects the current state in real time.

**Mockup:**

<img width="730" height="563" alt="favorites" src="https://github.com/user-attachments/assets/d09987b3-82cf-45d0-ae7f-b2787811a25c" />

---

### HU-10 - Interactive Map

| Field | Detail |
|-------|--------|
| **ID** | HU-10 |
| **Role** | User |
| **Assignee** | Valentina Hernández Restrepo |
| **Priority** | Medium |

**Story:**
> As a tourist, I want to see locations and accommodations on an interactive map to easily find them within Risaralda.

**Acceptance Criteria:**

- **Given** that the user is on the platform,
- **When** they navigate to the map section,
- **Then** they see ecotourism locations and accommodations geographically marked on the Risaralda map.

**Additional Criteria:**
- Clicking a map marker displays basic information about the location or accommodation.
- The map supports zoom and free panning.
- Map information is accessible without logging in.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---

### HU-11 - Logout

| Field | Detail |
|-------|--------|
| **ID** | HU-11 |
| **Role** | User |
| **Assignee** | Valentina Hernández Restrepo |
| **Priority** | High |

**Story:**
> As a tourist, I want to log out to protect my personal information.

**Acceptance Criteria:**

- **Given** that the user is logged in,
- **When** they select the logout option,
- **Then** the system terminates the session and redirects the user to the home page.

**Additional Criteria:**
- Upon logout, the authentication token is invalidated on the backend.
- The user cannot access protected routes after logging out.

**Mockup:**

<img width="775" height="120" alt="logout" src="https://github.com/user-attachments/assets/1ce4dfe7-6cd0-4fd1-870f-f7f5b6393143" />

---

## Camilo Marín Zapata

> Responsible for all content exploration and visualization: locations, accommodations, filters, detail views, and user profile.

---

### HU-03 - Browse Ecotourism Locations

| Field | Detail |
|-------|--------|
| **ID** | HU-03 |
| **Role** | User |
| **Assignee** | Camilo Marín Zapata |
| **Priority** | High |

**Story:**
> As a tourist, I want to browse available ecotourism locations to discover sustainable tourism options in Risaralda.

**Acceptance Criteria:**

- **Given** that the user is on the platform,
- **When** they navigate to the locations section,
- **Then** they see the full listing of available ecotourism locations.

**Additional Criteria:**
- Locations are displayed with their name, main image, and municipality.
- The information is accessible without logging in.

**Mockup:**

<img width="720" height="704" alt="locations list" src="https://github.com/user-attachments/assets/059e0963-1c12-4d1b-a057-626530e408b1" />

---

### HU-04 - Browse Ecotourism Accommodations

| Field | Detail |
|-------|--------|
| **ID** | HU-04 |
| **Role** | User |
| **Assignee** | Camilo Marín Zapata |
| **Priority** | High |

**Story:**
> As a tourist, I want to browse ecotourism accommodations to plan my stay responsibly.

**Acceptance Criteria:**

- **Given** that the user is browsing the platform,
- **When** they navigate to the accommodations section,
- **Then** they see the available ecotourism accommodation options.

**Additional Criteria:**
- Each accommodation displays its name, location, and a representative image.
- The information is accessible without logging in.

**Mockup:**

<img width="720" height="704" alt="accommodations list" src="https://github.com/user-attachments/assets/059e0963-1c12-4d1b-a057-626530e408b1" />

---

### HU-05 - Filter by Municipality

| Field | Detail |
|-------|--------|
| **ID** | HU-05 |
| **Role** | User |
| **Assignee** | Camilo Marín Zapata |
| **Priority** | Medium |

**Story:**
> As a tourist, I want to filter locations and activities by municipality to find specific options within Risaralda.

**Acceptance Criteria:**

- **Given** that the user is in the search or browsing section,
- **When** they select a municipality from the available list,
- **Then** the system displays only results corresponding to that municipality.

**Additional Criteria:**
- The filter applies to locations, accommodations, and activities.
- The user can clear the filter to return to the full listing.
- All 14 municipalities of Risaralda are available as filter options.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---

### HU-06 - View Location or Accommodation Detail

| Field | Detail |
|-------|--------|
| **ID** | HU-06 |
| **Role** | User |
| **Assignee** | Camilo Marín Zapata |
| **Priority** | High |

**Story:**
> As a tourist, I want to view detailed information about each location or accommodation to make better decisions.

**Acceptance Criteria:**

- **Given** that the user selects a location or accommodation from the listing,
- **When** they navigate to its detail page,
- **Then** they see complete information: name, description, municipality, images, and reviews.

**Additional Criteria:**
- The detail page includes reviews from other users.
- Authenticated users can add the location to their favorites from this view.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---

### HU-07 - View and Edit Profile

| Field | Detail |
|-------|--------|
| **ID** | HU-07 |
| **Role** | User |
| **Assignee** | Camilo Marín Zapata |
| **Priority** | Medium |

**Story:**
> As a tourist, I want to view and edit my profile to keep my personal information up to date.

**Acceptance Criteria:**

- **Given** that the user is authenticated in the system,
- **When** they navigate to their profile section,
- **Then** they can view and edit their personal information.

**Additional Criteria:**
- The user can update their name and profile picture.
- Changes are immediately reflected on the platform.
- Only the user themselves can edit their own profile.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---

## Alejandro Bravo

> Responsible for the full administrative panel: authentication, user management, locations, accommodations, and general content.

---

### HU-12 - Administrator Login

| Field | Detail |
|-------|--------|
| **ID** | HU-12 |
| **Role** | Administrator |
| **Assignee** | Alejandro Bravo |
| **Priority** | High |

**Story:**
> As an administrator, I want to log in to manage the platform securely.

**Acceptance Criteria:**

- **Given** that the administrator has registered credentials,
- **When** they correctly enter their email and password,
- **Then** they gain access to the system's administration panel.

**Additional Criteria:**
- If the credentials are incorrect, the system displays an error message.
- Access to the administration panel is restricted exclusively to the administrator role.

**Mockup:**

> 📌 _Attach the corresponding mockup image for this story._

---

### HU-13 - User Management

| Field | Detail |
|-------|--------|
| **ID** | HU-13 |
| **Role** | Administrator |
| **Assignee** | Alejandro Bravo |
| **Priority** | High |

**Story:**
> As an administrator, I want to manage system users to control access to the platform.

**Acceptance Criteria:**

- **Given** that the administrator accesses the users module,
- **When** they manage records,
- **Then** they can create, edit, or delete users in the system.

**Additional Criteria:**
- The administrator can view the full list of registered users.
- They can change a user's role if necessary.
- Deleting a user requires prior confirmation.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---

### HU-14 - Register Ecotourism Locations

| Field | Detail |
|-------|--------|
| **ID** | HU-14 |
| **Role** | Administrator |
| **Assignee** | Alejandro Bravo |
| **Priority** | High |

**Story:**
> As an administrator, I want to register new ecotourism locations to expand the platform's tourism catalog.

**Acceptance Criteria:**

- **Given** that the administrator is in the management panel,
- **When** they complete the registration form for a new location,
- **Then** the system saves the information and the location becomes available on the platform.

**Additional Criteria:**
- The form includes: name, description, municipality, and images.
- Required fields are validated before saving.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---

### HU-15 - Edit/Delete Ecotourism Locations

| Field | Detail |
|-------|--------|
| **ID** | HU-15 |
| **Role** | Administrator |
| **Assignee** | Alejandro Bravo |
| **Priority** | High |

**Story:**
> As an administrator, I want to edit or delete ecotourism locations to keep information up to date.

**Acceptance Criteria:**

- **Given** that locations are registered in the system,
- **When** the administrator edits or deletes one,
- **Then** the system updates or removes the information correctly.

**Additional Criteria:**
- Deleting a location requires prior confirmation.
- Edited changes are immediately reflected on the platform.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---

### HU-16 - Accommodation Management

| Field | Detail |
|-------|--------|
| **ID** | HU-16 |
| **Role** | Administrator |
| **Assignee** | Alejandro Bravo |
| **Priority** | High |

**Story:**
> As an administrator, I want to register, edit, and delete ecotourism accommodations to provide reliable information to users.

**Acceptance Criteria:**

- **Given** that the administrator accesses the accommodations section,
- **When** they manage records (create, edit, or delete),
- **Then** the system correctly updates the data and reflects the changes on the platform.

**Additional Criteria:**
- The administrator can upload representative images for each accommodation.
- Required fields are validated before saving any changes.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---

### HU-17 - General Content Administration

| Field | Detail |
|-------|--------|
| **ID** | HU-17 |
| **Role** | Administrator |
| **Assignee** | Alejandro Bravo |
| **Priority** | High |

**Story:**
> As an administrator, I want to manage all system content to keep the platform organized and current.

**Acceptance Criteria:**

- **Given** that the administrator accesses the system panel,
- **When** they manage general content (locations, accommodations, users),
- **Then** the information remains up to date and correctly organized on the platform.

**Additional Criteria:**
- The administrator has access to all system modules from the main panel.
- Any changes made are immediately reflected for platform users.

**Mockup:**

> _Attach the corresponding mockup image for this story._

---