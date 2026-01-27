# 10x-cards

## Project Description

**10x-cards** is a web application designed to streamline the process of creating and managing educational flashcards. By leveraging Large Language Models (LLMs), the application solves the problem of time-consuming manual flashcard creation.

Users can simply paste text (e.g., from a textbook or article), and the AI automatically generates a set of relevant questions and answers. The platform supports spaced repetition learning to maximize retention.

### Key Features
*   **AI-Powered Generation**: Generate flashcards instantly from text input (1k-10k characters).
*   **Study Mode**: Integrated spaced repetition sessions.
*   **Flashcard Management**: Create manually, edit, or delete flashcards.
*   **User Accounts**: Secure registration, login, and data privacy.
*   **Performance Tracking**: Track accepted vs. rejected AI suggestions.

## Tech Stack

This project is built with a modern, performance-oriented stack:

*   **Frontend**: [Astro 5](https://astro.build/) (Static/SSR hybrid), [React 19](https://react.dev/) (Interactive components)
*   **Language**: [TypeScript 5](https://www.typescriptlang.org/)
*   **Styling**: [Tailwind CSS 4](https://tailwindcss.com/), [Shadcn/ui](https://ui.shadcn.com/)
*   **Backend & Auth**: [Supabase](https://supabase.com/) (PostgreSQL, Authentication)
*   **AI Integration**: OpenRouter.ai (Access to LLMs)
*   **Infrastructure**: Docker, DigitalOcean, GitHub Actions

## Getting Started Locally

Follow these steps to set up the project on your local machine.

### Prerequisites

*   **Node.js**: Version `22.21.1` (as specified in `.nvmrc`)
*   **npm**: Included with Node.js

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-org/10x-cards.git
    cd 10x-cards
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Environment Setup:**
    Create a `.env` file in the root directory and configure the necessary environment variables (Supabase URL, Anon Key, OpenRouter API Key).

4.  **Run the development server:**
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:4321`.

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the local development server with hot reloading. |
| `npm run build` | Builds the project for production. |
| `npm run preview` | Previews the production build locally. |
| `npm run lint` | Runs ESLint to check for code quality issues. |
| `npm run lint:fix`| Runs ESLint and automatically fixes fixable issues. |
| `npm run format` | Formats code using Prettier. |

## Project Scope

### In Scope (MVP)
*   Web-based interface.
*   Text-to-flashcard generation via API (1k-10k characters).
*   Manual CRUD operations for flashcards.
*   User Authentication (Sign up, Log in, Delete account).
*   Basic spaced repetition study session (using existing open-source algorithm).
*   Flashcard generation statistics.

### Out of Scope
*   Mobile applications (iOS/Android).
*   File imports (PDF, DOCX).
*   Social sharing features between users.
*   Gamification elements.
*   Public API.
*   Custom, advanced spaced repetition algorithm.
*   Advanced notification system.
*   Advanced keyword search.

## Project Status

**Status**: In Development (MVP)

The project is currently focused on delivering the core functionality described in the Product Requirements Document (PRD), specifically the AI generation flow and user management system.

## License

MIT
