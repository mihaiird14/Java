# Java Strategy Card Game

A complex, desktop-based card game built in Java that challenges players against AI bots. The project emphasizes clean Object-Oriented Programming (OOP) and persistent data management through a SQL database.

## Key Features
- **User Authentication:** Simple login/register system where new users are automatically registered upon their first login attempt.
- **AI Opponents:** Every game features 3 automated bots with built-in logic to simulate a real match.
- **Dynamic Rounds:** Multiple game modes (Whist, Totale, Dame, etc.) implemented through inheritance, each with unique rules and scoring.
- **Rule Validation:** The system highlights only playable cards for the user to prevent illegal moves.
- **Persistence:** All player data, match history, and global rankings are stored and updated in real-time.

## Tech Stack
- **Language:** Java
- **Architecture:** Object-Oriented Programming (Inheritance, Polymorphism, Encapsulation)
- **Database:** SQL (via JDBC) for CRUD operations.

## Database Management (CRUD)
The system performs the following operations during gameplay:
- **Players:** Create accounts, retrieve profiles, update global scores, and delete user data.
- **Scoreboard:** Resets and populates rankings at the end of each match.
- **Rounds:** Tracks the current round state, updates round types dynamically, and clears temporary session data.
- **Options:** Manages user-specific settings linked to their account.

## Class Hierarchy
- **Core Logic:** `Joc`, `Tabla`, `Meniu`
- **Entity Management:** `Player` (Base), `PlayerHuman`, `Card`
- **Inheritance Example:** - `Runda` (Abstract/Base)
    - ↳ `RundaWhist`, `RundaTotale`, `RundaDame`, etc.
- **Data Handling:** `ScoreBoard`, `ClasamentJoc`
