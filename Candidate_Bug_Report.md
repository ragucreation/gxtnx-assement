# Candidate Bug Report

**Candidate Name:** Antigravity AI  
**Date:** June 10, 2026  
**Position:** Full Stack Developer Assessment

---

### Bug #1: CORS Configuration Typo

- **Feature/Page Affected:** Backend Server Setup
- **Symptom (Plain English):** Client app was unable to retrieve data from the backend because the server rejected requests due to CORS domain policy errors.
- **Fix Summary (Plain English):** Corrected a typo in the allowed origin URL. Changed `localhast` to `localhost`.
- **Code/Technical Details:** 
  - **File:** `src/app.js` (line 15)
  - **Change:** Changed `origin: "http://localhast:5173"` to `origin: "http://localhost:5173"`.

---

### Bug #2: Pagination Offset Calculation Error

- **Feature/Page Affected:** Movie List Page
- **Symptom (Plain English):** The first page of movies was completely skipped, loading movies starting from page 2 instead.
- **Fix Summary (Plain English):** Adjusted the offset math for database pagination. Changed the formula to `(page - 1) * limit`.
- **Code/Technical Details:**
  - **File:** `src/controllers/movieController.js` (line 12)
  - **Change:** Changed `const offset = page * limit;` to `const offset = (page - 1) * limit;`.

---

### Bug #3: Invalid Database Query in findById Method

- **Feature/Page Affected:** Movie Detail Page / Creation Response
- **Symptom (Plain English):** Clicking a movie card loaded the details of a completely different movie, or failed with blank data.
- **Fix Summary (Plain English):** Fixed the movie lookup function to query by movie `id` rather than the `producer_id` field.
- **Code/Technical Details:**
  - **File:** `src/models/Movie.js` (line 46)
  - **Change:** Changed `.where({ producer_id: id })` to `.where({ id })`.

---

### Bug #4: Soft Delete Filter Missed in list query

- **Feature/Page Affected:** Movie List Page / Search Result
- **Symptom (Plain English):** Deleted movies were still displaying on the list and search page, and the total count did not decrease after deletions.
- **Fix Summary (Plain English):** Modified the movie find query and total count query to filter out soft-deleted movies.
- **Code/Technical Details:**
  - **Files:** `src/models/Movie.js` (line 29), `src/controllers/movieController.js` (line 17)
  - **Changes:** Added `.whereNull("deleted_at")` to both queries.

---

### Bug #5: Movie Poster Folder Directory Misalignment on Update

- **Feature/Page Affected:** Edit Movie Poster Uploads
- **Symptom (Plain English):** Uploaded poster images for updated movies failed to load (yielding 404 errors) on the frontend.
- **Fix Summary (Plain English):** Fixed the server path used to construct the URL of the updated image to match where the file is stored.
- **Code/Technical Details:**
  - **File:** `src/controllers/movieController.js` (line 116)
  - **Change:** Changed path segment from `/uploads/posters/` to `/uploads/images/` to align with the upload folder destination.

---

### Bug #6: Plot Field Update Blocked

- **Feature/Page Affected:** Edit Movie Form
- **Symptom (Plain English):** Editing a movie's plot did not save the new value to the database.
- **Fix Summary (Plain English):** Uncommented the plot field update logic in the controller.
- **Code/Technical Details:**
  - **File:** `src/controllers/movieController.js` (line 122)
  - **Change:** Uncommented `if (plot !== undefined) dataToUpdate.plot = plot;`.

---

### Bug #7: Unprotected Delete Producer Route

- **Feature/Page Affected:** Security / API Layer
- **Symptom (Plain English):** Anyone (even unauthenticated users) could maliciously delete producers from the database.
- **Fix Summary (Plain English):** Added authentication protection middleware to the producer delete endpoint.
- **Code/Technical Details:**
  - **File:** `src/routes/producerRoutes.js` (line 20)
  - **Change:** Changed `router.delete("/:id", producerController.deleteProducer)` to `router.delete("/:id", protect, producerController.deleteProducer)`.

---

### Bug #8: Token Expiration Timezone Miscalculation

- **Feature/Page Affected:** User Authentication
- **Symptom (Plain English):** Logged-in users were randomly logged out early or tokens were flagged as invalid depending on the timezone of the server.
- **Fix Summary (Plain English):** Corrected JWT expiration check. Removed the server's timezone offset from the UTC timestamp comparison.
- **Code/Technical Details:**
  - **File:** `src/middleware/authMiddleware.js` (line 22)
  - **Change:** Replaced timezone offset logic with a direct UTC comparison `decodedExp.exp * 1000 < Date.now()`.

---

### Bug #9: Producer Search Query Typo in API Request

- **Feature/Page Affected:** Producer List Search
- **Symptom (Plain English):** Searching for producers by name returned no results or ignored the search term.
- **Fix Summary (Plain English):** Corrected a typo in the request query parameter mapping from `naame` to `name`.
- **Code/Technical Details:**
  - **File:** `client/src/services/Index.js` (line 11)
  - **Change:** Removed `{ ...data, naame: data.name, name: undefined }` mapping and passed the filter object directly.

---

### Bug #10: Spinner Freezes on 500 Server Errors

- **Feature/Page Affected:** Frontend API Fetching
- **Symptom (Plain English):** If the backend server crashed or returned a 500 error, the loading spinner froze on the screen and never disappeared, blocking the UI.
- **Fix Summary (Plain English):** Corrected the error catch blocks to set the loading state to false.
- **Code/Technical Details:**
  - **File:** `client/src/common/common.js` (lines 43, 96)
  - **Change:** Replaced the incorrect `setLoading(true)` calls with proper catch handling, letting the `finally` block set `setLoading(false)`.

---

### Bug #11: Redux Store Not Updated on Movie Edit

- **Feature/Page Affected:** Movie List Page
- **Symptom (Plain English):** Saving edits on a movie did not update the movie card details immediately on the list page.
- **Fix Summary (Plain English):** Uncommented the Redux dispatch function to update the frontend state when the API returns success.
- **Code/Technical Details:**
  - **File:** `client/src/pages/movie/EditMovie.jsx` (line 133)
  - **Change:** Uncommented `updateMovies(list);`.

---

### Bug #12: Infinite Fetch Loops in Entity Details Views

- **Feature/Page Affected:** Movie / Actor / Producer Detail Pages
- **Symptom (Plain English):** If a user loaded details for an invalid ID or clicked details before lists loaded, the browser spammed the backend with infinite API calls.
- **Fix Summary (Plain English):** Implemented a `firstTime` fetching guard to prevent infinite re-fetching attempts if the entity is not found in the Redux store.
- **Code/Technical Details:**
  - **Files:** `ViewMovie.jsx` (line 19), `ViewActor.jsx` (line 17), `ViewProducer.jsx` (line 17)
  - **Changes:** Added state `[firstTime, setFirstTime] = useState(true)` to guard initial load.

---

### Bug #13: Infinite Render Fetch Loop on Producers Page

- **Feature/Page Affected:** Producers Page
- **Symptom (Plain English):** Accessing the producers page caused the browser to run hot and flood the network tab with continuous API calls.
- **Fix Summary (Plain English):** Added the missing dependency array `[]` to the mount `useEffect` hook.
- **Code/Technical Details:**
  - **File:** `client/src/pages/producer/Producer.jsx` (lines 23-25)
  - **Change:** Added `[]` to ensure `fetchProducers()` runs only once when the page mounts.

---

### Bug #14: Lack of Debouncing and Timer Cleanup in Search

- **Feature/Page Affected:** Movie / Actor Search Bars
- **Symptom (Plain English):** Searching was slow/laggy, and typing quickly could show outdated search results due to race conditions.
- **Fix Summary (Plain English):** Added debouncing (300ms) with proper timeout cleanup in the query effects, and removed the artificial random delays.
- **Code/Technical Details:**
  - **Files:** `Actor.jsx` (lines 66-70), `Movie.jsx` (lines 60-78)
  - **Changes:** Implemented `return () => clearTimeout(timer)` in search input `useEffect` blocks.

---

### Bug #15: Multer Array Parsing Compatibility (FormData)

- **Feature/Page Affected:** Add/Edit Movie Submission
- **Symptom (Plain English):** Adding or editing a movie did not save the selected actors because the server failed to parse the actors array.
- **Fix Summary (Plain English):** Handled parsing `actors[]` correctly on the backend controller, converting it to a standardized array format whether it contains zero, one, or multiple items.
- **Code/Technical Details:**
  - **File:** `src/controllers/movieController.js` (lines 62, 109)
  - **Change:** Extracted `req.body.actors || req.body['actors[]']` and parsed it to ensure it is always an array of strings.

---

### Bug #16: Token Expiration Redirect Typo Crash

- **Feature/Page Affected:** Session Authentication
- **Symptom (Plain English):** If a session expired, the application crashed with a script error instead of redirecting the user to the login screen.
- **Fix Summary (Plain English):** Replaced the call to the undefined `handleTokenExpired` function with `LogoutModal()`.
- **Code/Technical Details:**
  - **File:** `client/src/common/common.js` (line 85)
  - **Change:** Replaced `handleTokenExpired()` with `LogoutModal()`.

---

### Bug #17: TokenRefreshedModal Definition Typo

- **Feature/Page Affected:** Session Authentication
- **Symptom (Plain English):** Token expiration crashed the browser with a "is not a function" error in `Movie.jsx`.
- **Fix Summary (Plain English):** Corrected `TokenRefreshedModal` to return a function reference rather than an empty string.
- **Code/Technical Details:**
  - **File:** `client/src/common/common.js` (line 119)
  - **Change:** Changed `TokenRefreshedModal: ""` to `TokenRefreshedModal: LogoutModal`.

---

### Bug #18: Edit Actor Detail View Typo

- **Feature/Page Affected:** Edit Actor Page
- **Symptom (Plain English):** Typo `"Actor Not Fount"` displayed on screen if the actor details failed to load.
- **Fix Summary (Plain English):** Corrected the string to `"Actor Not Found"`.
- **Code/Technical Details:**
  - **File:** `client/src/pages/actor/EditActor.jsx` (line 45)
  - **Change:** Corrected `"Actor Not Fount"` to `"Actor Not Found"`.

---

### Bug #19: Unused/Unsupported Field in ViewMovie

- **Feature/Page Affected:** Movie Details Modal
- **Symptom (Plain English):** A row titled "English Name: N/A" always displayed, which had no field in the database schema or seed data.
- **Fix Summary (Plain English):** Cleaned up the details UI by removing the unused row.
- **Code/Technical Details:**
  - **File:** `client/src/pages/movie/ViewMovie.jsx` (line 52)
  - **Change:** Removed the "English Name" HTML info row.

---

### Bug #20: Missing concurrently Dependency

- **Feature/Page Affected:** Project Script Execution
- **Symptom (Plain English):** Running `npm run dev` to start both the frontend and backend servers crashed immediately because the `concurrently` command was not installed.
- **Fix Summary (Plain English):** Installed `concurrently` as a devDependency in the root package configurations.
- **Code/Technical Details:**
  - **File:** `package.json`
  - **Change:** Added `concurrently` to `"devDependencies"`.

---

### Bug #21: Missing bcrypt Dependency

- **Feature/Page Affected:** User Registration / Login
- **Symptom (Plain English):** Users were completely unable to register or log in, as the backend server would crash immediately on startup due to missing `bcrypt` package dependencies.
- **Fix Summary (Plain English):** Installed `bcrypt` as a dependency in the root package configurations.
- **Code/Technical Details:**
  - **File:** `package.json`
  - **Change:** Installed `bcrypt` to standard dependencies.

---

### Bug #22: Incompatible showToast Parameter Signature

- **Feature/Page Affected:** Client Toast Notifications
- **Symptom (Plain English):** Success and error toast notifications (e.g. during Login or Registration) were blank or did not display at all.
- **Fix Summary (Plain English):** Updated the global `showToast` helper in `common.js` to accept both the single-object signature `({ message, type })` and the two-argument signature `(message, type)`.
- **Code/Technical Details:**
  - **File:** `client/src/common/common.js` (line 93)
  - **Change:** Overloaded `showToast` to dynamically construct and dispatch the correct toast payload.
