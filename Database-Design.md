# ERD

```mermaid
erDiagram
    USERS ||--o{ DECKS : owns
    USERS ||--o{ SCAN_HISTORY : generates
    DECKS ||--o{ FLASHCARDS : contains

    USERS {
        UUID id PK
        VARCHAR email
        VARCHAR displayName
        TIMESTAMP createdAt
    }

    DECKS {
        UUID id PK
        UUID userId FK
        VARCHAR name
        TEXT description
        TIMESTAMP createdAt
        TIMESTAMP lastUpdate
    }

    FLASHCARDS {
        UUID id PK
        UUID deckId FK
        VARCHAR word
        TEXT translation
        TEXT definition
        TIMESTAMP createdAt
        TIMESTAMP lastUpdate
    }

    SCAN_HISTORY {
        UUID id PK
        UUID userId FK
        TEXT imageUrl
        TEXT extractedText
        TIMESTAMP createdAt
    }

@startuml

entity Users {
  * userId : UUID
  --
  email : text
  userName : text
  passWord_hash : text
  createdAt : timestamp
}

entity Decks {
  * deckId : UUID
  --
  userId : UUID
  deckName : text
  description : text
  createdAt : timestamp
  lastUpdate : timestamp
}

entity FlashCards {
  * flashcardId : UUID
  --
  deckId : UUID
  word : text
  translation : text
  definition : text
  createdAt : timestamp
  lastUpdate : timestamp
}

entity ScanHistory {
  * historyId : UUID
  --
  userId : UUID
  imageURL : text
  extractedText : text
  createdAt : timestamp
}

Users ||--o{ Decks
Users ||--o{ ScanHistory
Decks ||--o{ FlashCards

@enduml