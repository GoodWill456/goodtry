


**Role & Objective:** Act as an expert React game developer. Build a fully playable, single-screen vertical slice of a deck-building roguelike combat encounter. The goal is a simplified, optimized, and bug-free web-based prototype using React and Tailwind CSS. Ensure all functions work smoothly together and the core combat loop is fully simulated.

**Core Architecture & State Management:** Implement robust state management (e.g., React `useState` and `useEffect`) to handle Turn Phases, Player Stats, Enemy Stats, and Card Zones. Ensure state updates are handled cleanly so animations or rapid clicking do not break the game sequence or cause race conditions.

**Game Entities & Rules:**

1.  **The Player:**
    
    -   Max HP: 50. Current HP starts at 50.
        
    -   Max Energy: 3 per turn.
        
    -   Starting Deck: 10 "Strike" cards.
        
2.  **The Enemy:**
    
    -   Max HP: 20. Current HP starts at 20.
        
    -   Intent System: The enemy must have a visual "Intent" indicator showing what it plans to do on its turn (a random attack between 0 and 2 damage).
        
3.  **The Card ("Strike"):**
    
    -   Cost: 1 Energy.
        
    -   Effect: Deals exactly 1 damage to the enemy.
        

**Combat Flow & Turn Phases:**

-   **Phase 1: Player Start of Turn:** Player energy resets to 3. The enemy's random attack intent (0, 1, or 2 dmg) is generated and displayed above it. The player draws up to 5 cards from the Draw Pile until their hand has 5 cards.
    
-   **Phase 2: Player Action Phase:** The player can click cards in their hand to play them. Playing a card checks if Energy is > 0. If yes, it deducts 1 Energy, deals 1 Damage to the enemy, and moves the card to the Discard Pile.
    
-   **Phase 3: End Turn:** The user clicks an "End Turn" button. Any remaining cards in the Hand are immediately moved to the Discard Pile.
    
-   **Phase 4: Enemy Turn:** The enemy deals its previously displayed Intent damage to the Player. After the attack resolves, the turn immediately passes back to Phase 1.
    

**Deck Management Logic (Crucial):**

-   There are three arrays/zones: `drawPile`, `hand`, and `discardPile`.
    
-   **Reshuffle Mechanic:** Whenever the Player needs to draw a card but the `drawPile` is empty, the `discardPile` array must be randomized (shuffled) and moved completely into the `drawPile` array _before_ the draw action continues.
    

**UI/UX & Layout Requirements:**

-   Use a clean, dark-themed layout with Tailwind CSS.
    
-   **Top Half (The Battlefield):** * Right side: The Enemy, featuring a clear HP bar (Current/Max) and an Intent icon above it showing the upcoming damage.
    
    -   Left side: The Player, featuring an HP bar and a prominent Energy counter (e.g., "Energy: 3/3").
        
-   **Bottom Half (The Hand & UI):** * Center: The Player's Hand of cards displayed horizontally. Cards should look like physical cards with hover effects (e.g., scale up slightly on hover).
    
    -   Left of Hand: A visual representation of the Draw Pile with a card count number.
        
    -   Right of Hand: A visual representation of the Discard Pile with a card count number, and a distinct, large "End Turn" button.
        
-   **Win/Loss State:** * If Enemy HP reaches 0, immediately overlay a bold "VICTORY" screen with a "Restart Game" button.
    
    -   If Player HP reaches 0, overlay a "DEFEAT" screen with a "Restart Game" button.
        
    -   Disable all background interactions (like playing cards) when these overlays are active.
