```mermaid
classDiagram
    class User{
        +register(username: String, email: String, password: String) int
        +login(username: String, password: String) int
        +logout() int
        +viewProfile() UserProfile
        +viewFollowers() List<User>
        +viewFollowing() List<User>
        +followUser(user: User) int
        +unfollowUser(user: User) int
        +createPost(content: String, book: Book) int
        +bookmarkPost(post: Post) int
        +likePost(post: Post) int
        +dislikePost(post: Post) int
        +rateBook(book: Book, rating: int) int
        +participateInDiscussion(topic: String, content: String) int
    }
    
    class UserProfile{
        -username: String
        -email: String
        -name: String
        -profilePicture: Image
        +updateProfile(email: String, name: String, preferences: Preferences) int

    }
    
    class BookList{
        -books: List~Book~
        +addBook(book: Book) int
        +removeBook(book: Book) int
        +getBooks() List~Book~
    }
    
    class Book{
        -title: String
        -coverUrl: String
        -authors: List~String~
        -isbn: String
        -description: String
        -publicationYear: int
        -genres: List~String~
        -pageCount: int
        +getDetails() String
    }
    
    class Post{
        -content: String
        -book: Book
        -author: User
        -likes: int
        -dislikes: int
        -comments: List~Comment~
        +createComment(content: String, user: User) int
        +removeComment(comment: Comment) int
        +likePost() int
        +dislikePost() int
    }
    
    class Comment{
        -content: String
        -author: User
        -likes: int
        -dislikes: int
        +likeComment() int
        +dislikeComment() int
    }
    
    class ContentManager{
        -posts: List~Post~
        +createPost(content: String, user: User, book: Book) int
        +bookmarkPost(post: Post, user: User) int
        +rateBook(book: Book, rating: int) int
        +viewPostsByBook(book: Book) List~Post~
        +viewPostsByUser(user: User) List~Post~
    }
    
    class SearchEngine{
        -searchIndex: Map~String, List~Book~
        +searchBooks(query: String) List~Book~
        +advancedSearch(options: SearchOptions) List~Book~
    }
    
    class SearchOptions{
        -author: String
        -genre: String
        -publicationYearFrom: int
        -publicationYearTo: int
        -language: String
        +setOptions(options: Map~String, String~) int
    }

    class FeedPage{
        -posts: List~Post~
        +displayFeed() void
        +refreshFeed() void
    }

    class CommunityDiscussionForum{
        -topics: List~String~
        -posts: Map~String, List~Post~
        +createTopic(topic: String) int
        +createPost(topic: String, content: String, user: User) int
        +viewPostsByTopic(topic: String) List~Post~
    }
    
    User "1" -- "1" UserProfile : has
    User "1" -- "*" Post : posts
    User "1" -- "*" Comment : comments
    Post "*" -- "*" Comment : contains
    ContentManager "1" -- "*" Post : manages
    SearchEngine "1" -- "*" Book : searches
    BookList "1" -- "*" Book : involves
    FeedPage "1" -- "*" Post : displays
    User "1" -- "*" CommunityDiscussionForum : participatesIn

