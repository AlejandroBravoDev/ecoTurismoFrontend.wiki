## Testing

### Types of Tests Performed

#### Functional Tests

Each screen and frontend workflow was verified against the defined acceptance criteria:

- User registration and login.
- Navigation between sections (locations, accommodations, detail).
- Filtering by municipality.
- Publishing and displaying reviews.
- Adding and removing favorites.
- Interactive map rendering.
- Administration panel (CRUD).

#### Manual Tests

Tests were executed manually from the browser, simulating the real usage flow for each type of user.

### Test Cases

| ID | Feature | Expected Result | Outcome |
|----|---------|-----------------|---------|
| CP-01 | User registration | Account created, redirected to home | Pass |
| CP-02 | Login | System access granted | Pass |
| CP-03 | Login with incorrect credentials | Error message displayed | Pass |
| CP-04 | Locations listing | Location cards visible | Pass |
| CP-05 | Filter by municipality | Only results from the selected municipality | Pass |
| CP-06 | View location detail | Complete information visible | Pass |
| CP-07 | Post a review | Comment visible on the location page | Pass |
| CP-08 | Add to favorites | Location appears in favorites section | Pass |
| CP-09 | Interactive map | Markers visible on the Risaralda map | Pass |
| CP-10 | Logout | Session terminated, redirected to home | Pass |
| CP-11 | Protected route without session | Redirected to login | Pass |

### General Results

- All main workflows functioned correctly in the browser.
- Errors identified during development were resolved before the final release.
- The interface meets the acceptance criteria defined in the user stories.

---
