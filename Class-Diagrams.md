```mermaid

classDiagram
    class User {
        +int ID
        +string name
        +string username
        +string email
        +string password
    }
    class UserProfile {
        +string preferences
        +list favoriteGenres
        +list favoriteAuthors
        +list bookLists
    }
    class Post {
        +int ID
        +string content
        +string imageURL
        +datetime timestamp
    }
    class Book {
        +string title
        +string coverURL
        +int numberOfPages
        +string author
        +string description
        +int publicationYear
        +string mainSubject
        +string ISBN
        +string genre
    }
    class Bookmark {
        +int ID
        +int userID
        +int postID
    }
    class Reaction {
        +int ID
        +int postID
        +int userID
        +bool type
    }
    class Rating {
        +int ID
        +int userID
        +int bookID
        +int score
    }
    class Discussion {
        +int ID
        +string topic
        +datetime timestamp
    }
    class ReadingList {
        +int ID
        +string name
        +list books
    }
    class Search {
        +string query
        +list results
    }

    User "1" --> "1" UserProfile : has
    User "1" --> "*" Post : creates
    User "1" --> "*" Bookmark : owns
    User "1" --> "*" Reaction : has
    User "1" --> "*" Rating : gives
    User "1" --> "*" Discussion : participates
    User "*" --> "*" User : follows
    Post "1" --> "*" Reaction : receives
    Book "1" --> "*" Rating : receives
    Discussion "1" --> "*" Post : includes
    User "1" --> "*" ReadingList : maintains
    ReadingList "*" --> "*" Book : includes
    Search "1" --> "*" Book : finds
```