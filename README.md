# ChronoTube

> Curate, annotate, and replay your favorite YouTube moments.

ChronoTube is a full-stack bookmark manager built with TanStack Start. It allows you to save specific segments of YouTube videos with custom timestamps, notes, and tags, creating a personal knowledge base for video content.

## Tech Stack

- **Framework**: TanStack Start (React + SSR)
- **Database**: Drizzle ORM
- **Styling**: Tailwind CSS + shadcn/ui
- **Video**: YouTube IFrame API

## Features

- 🎥 **Smart Bookmarking**: Save videos via URL and automatically extract metadata.
- ⏱️ **Timestamp Capture**: One-click capture of the current playback time to create a deep link.
- 📝 **Annotations**: Add rich notes to specific video segments.
- 🏷️ **Tagging System**: Organize content with a flexible tagging system.
- 🔍 **Search & Filter**: Quickly find saved moments by tag or keyword.
- ⏯️ **Instant Replay**: Play bookmarks directly from the saved timestamp.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd chronotube
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup Environment**
   Copy `.env.example` to `.env` and configure your database URL.

4. **Run Database Migrations**
   ```bash
   npx drizzle-kit push
   ```

5. **Start the Development Server**
   ```bash
   npm run dev
   ```

## Documentation

- See [TASKLIST.md](TASKLIST.md) for the project roadmap.
- See [LEARNINGS.md](LEARNINGS.md) for development notes.