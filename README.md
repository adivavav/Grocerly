![Grocerly conceptual project illustration](portfolio-art.png)

# Grocerly

Grocerly is an Android app for shopping lists and spending. Each list has a budget, and the Insights screen summarizes recorded purchases.

## Key Features

- Shopping List Management
- Budget Tracking
- Spending Insights
- Local Data Storage

## Technology Stack

Kotlin · Room · SQLite · XML

## Screens and navigation

The app separates Home, Insights, and Profile into Android fragments. `AreaChartView` draws the spending chart on an Android Canvas.

## Data storage

Room provides the persistence layer over SQLite. The source tree separates entities and DAOs for goods, lists, list items and purchases. See `app/src/main/java/com/example/grocerly/data/`.

## Run locally

Open the repository in Android Studio, install Android SDK 34 and sync Gradle. Run the app configuration on an API 30 or newer emulator.

## User Flow

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart TD
    A["Open Grocerly"] --> B["Open or create a shopping list"]
    B --> C["Add goods, quantity and price"]
    C --> D["Check off purchases"]
    D --> E["Review spending insights"]
```

## Room Data Model

These logical associations use `listId`. The Room entity declarations do not enforce them as foreign keys. The goods catalog supplies item names.

```mermaid
%%{init: {"theme": "neutral"}}%%
erDiagram
    LIST_BELANJA ||--o{ ITEM_BELANJA : "groups by listId"
    LIST_BELANJA ||--o{ PURCHASE : "groups by listId"
    LIST_BELANJA {
        int id PK
        long budgetLimit
    }
    ITEM_BELANJA {
        int id PK
        int listId
        string namaBarang
    }
    PURCHASE {
        int id PK
        int listId
        string itemName
    }
    BARANG {
        int id PK
        string nama
    }
```
