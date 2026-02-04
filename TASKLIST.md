# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Environment & Drizzle Setup**
  Create an `env.ts` file to validate environment variables (DATABASE_URL). Configure Drizzle ORM with the chosen database driver (e.g., LibSQL/SQLite or Postgres) and set up the `drizzle.config.ts`. Ensure the database connection works within a basic server function.

- [ ] ⏳ **Database Schema Design**
  Define the Drizzle schema. We need tables for `bookmarks` (id, videoUrl, videoId, title, timestampSeconds, notes, createdAt) and `tags` (id, name). Create a junction table `bookmark_tags` for the many-to-many relationship. Run the initial migration.

## Phase 2

- [ ] ⏳ **Core Server Functions**
  Implement TanStack Start server functions for basic CRUD operations: `createBookmark`, `getBookmarks`, `deleteBookmark`. Ensure input validation (Zod) is used for the API boundary.

- [ ] ⏳ **YouTube Player Component**
  Create a client-side React component that wraps the YouTube IFrame API (or uses `react-youtube`). It must accept a `videoId` and an optional `start` time. It needs to expose a method to `getCurrentTime()` to the parent component for capturing timestamps.

- [ ] ⏳ **Add Bookmark Form UI**
  Build a form to add a new bookmark. It should allow pasting a YouTube URL. When the URL is valid, show the Player Component to allow the user to find the timestamp. Include fields for Title, Notes, and a 'Capture Timestamp' button that reads from the player.

- [ ] ⏳ **Dashboard Grid View**
  Create the main dashboard route. Fetch bookmarks using the server function and display them in a responsive grid using shadcn/ui Cards. Display the video thumbnail (from YouTube URL), title, and notes preview.

- [ ] ⏳ **Playback Integration**
  Connect the Dashboard cards to the Player. When a user clicks a bookmark, it should open a modal or navigate to a details view where the video plays automatically starting from the saved `timestampSeconds`.

## Phase 3

- [ ] ⏳ **Tagging System Logic**
  Update the `createBookmark` server function to handle tag creation/association. Update the Add Bookmark Form to allow users to input comma-separated tags. Ensure tags are deduped in the database.

- [ ] ⏳ **Search and Filter UI**
  Add a search bar and a list of available tags to the Dashboard. Implement client-side or server-side filtering to show only bookmarks matching the search text or selected tags.

- [ ] ⏳ **Edit and Delete Actions**
  Add a dropdown menu to bookmark cards with 'Edit' and 'Delete' options. Implement the delete logic (optimistic update). Implement an Edit modal that pre-fills existing data.

## Phase 4

- [ ] ⏳ **UI Polish & Responsive Design**
  Refine the styling. Ensure the grid breaks down correctly on mobile. Add loading skeletons while fetching bookmarks. Improve the empty state when no bookmarks exist.

- [ ] ⏳ **YouTube URL Validation & Error Handling**
  Add robust regex validation for YouTube URLs (supports youtu.be, youtube.com/watch, etc.) in the Add Form. Handle cases where the video ID cannot be extracted.

---

_Last updated by dev0 automation_
