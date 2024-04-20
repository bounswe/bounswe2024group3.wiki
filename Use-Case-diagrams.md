# Use Case Diagrams

## 1.1 Registration and Authentication Diagram

Below is the use case diagram for the Registration and Authentication process:

```mermaid
flowchart TB
    SignUp[Sign Up - Users provide name, username, email, and password to create an account.]
    SignUpValidations[Validate Sign Up - System validates input data for correctness and uniqueness.]
    Login[Login - Users log in using their username/email and password.]
    LoginValidations[Validate Login - System checks credentials against stored data.]
    AccessFeed[Access Feed - User accesses their content feed after successful login.]
    
    SignUp --> SignUpValidations --> Login
    Login --> LoginValidations --> AccessFeed

    User --> SignUp
    User --> Login

    style User fill:#666,stroke:#fff,stroke-width:2px,color:#fff
    style SignUp fill:#333,stroke:#fff,stroke-width:1px,color:#fff
    style SignUpValidations fill:#444,stroke:#fff,stroke-width:1px,color:#fff
    style Login fill:#333,stroke:#fff,stroke-width:1px,color:#fff
    style LoginValidations fill:#444,stroke:#fff,stroke-width:1px,color:#fff
    style AccessFeed fill:#555,stroke:#fff,stroke-width:1px,color:#fff
```

## Diagram 1.2.1: Home User Profile Management
```mermaid
flowchart TB
    UserProfile["User Profile"]
    ViewProfileInfo["View Profile Information - name, username, email"]
    CustomizeProfile["Customize Profile - (genres, authors) that is liked, book lists"]
    ViewFollowers["View Followers"]
    ViewFollowing["View Following"]
    DeleteAccount["Delete Account"]

    User --> UserProfile
    UserProfile --> ViewProfileInfo
    UserProfile --> CustomizeProfile
    UserProfile --> ViewFollowers
    UserProfile --> ViewFollowing
    UserProfile --> DeleteAccount

    style User fill:#666,stroke:#fff,stroke-width:2px,color:#fff
    style UserProfile fill:#333,stroke:#fff,stroke-width:1px,color:#fff
```
## 1.2.2: Interacting with Other Users' Profiles
```mermaid

flowchart TB
    OtherUserProfile["Other User's Profile"]
    Follow["Follow User"]
    Unfollow["Unfollow User"]
    DisplayProfilePic["Display Profile Picture"]

    User --> OtherUserProfile
    OtherUserProfile --> Follow
    OtherUserProfile --> Unfollow
    OtherUserProfile --> DisplayProfilePic
    OtherUserProfile --> SeeFollowers
    OtherUserProfile --> SeeFollowing

    style User fill:#666,stroke:#fff,stroke-width:2px,color:#fff
    style OtherUserProfile fill:#333,stroke:#fff,stroke-width:1px,color:#fff
```
## 1.2.3: Content Interaction
```mermaid
flowchart TB
    ContentInteraction["Content Interaction"]
    CreatePosts["Create and Publish Posts"]
    BookmarkContent["Bookmark Content"]
    LikeDislike["Like/Dislike Posts"]
    ViewOwnContent["View Own Posts, Bookmarks, Likes"]
    RateBooks["Rate Books"]
    ParticipateDiscussions["Participate in Discussions"]

    User --> ContentInteraction
    ContentInteraction --> CreatePosts
    ContentInteraction --> BookmarkContent
    ContentInteraction --> LikeDislike
    ContentInteraction --> ViewOwnContent
    ContentInteraction --> RateBooks
    ContentInteraction --> ParticipateDiscussions

    style User fill:#666,stroke:#fff,stroke-width:2px,color:#fff
    style ContentInteraction fill:#333,stroke:#fff,stroke-width:1px,color:#fff
```




## 1.3: Semantic Browsing with Enhanced Book Details Interaction
```mermaid

flowchart TB
    SemanticBrowsing["Semantic Browsing"]
    SearchBooks["Search Books - Users initiate a search"]
    ViewSearchResults["View Search Results - Display semantically similar books"]
    ViewBookDetails["View Book Details - Display detailed info"]
    AdvancedFiltering["Advanced Filtering - Filter by genre, author, etc."]
    PerformAdvancedSearch["Perform Advanced Search - Use detailed filters"]
    
    BookmarkBook["Bookmark Book"]
    LikeBook["Like Book"]
    CommentOnBook["Comment on Book"]
    ShareBook["Share Book"]
    ViewRelatedBooks["View Related Books"]
    
    User --> SemanticBrowsing
    SemanticBrowsing --> SearchBooks
    SearchBooks --> ViewSearchResults
    ViewSearchResults --> ViewBookDetails
    ViewBookDetails --> BookmarkBook
    ViewBookDetails --> LikeBook
    ViewBookDetails --> CommentOnBook
    ViewBookDetails --> ShareBook
    ViewBookDetails -. "extend" .-> ViewRelatedBooks
    
    ViewRelatedBooks --> ViewSearchResults
    ViewSearchResults --> AdvancedFiltering
    AdvancedFiltering -.-> PerformAdvancedSearch
    PerformAdvancedSearch --> ViewSearchResults

    style User fill:#000,stroke:#fff,stroke-width:2px,color:#fff,opacity:0.8
    style SemanticBrowsing fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style SearchBooks fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style ViewSearchResults fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style ViewBookDetails fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style AdvancedFiltering fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style PerformAdvancedSearch fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style BookmarkBook fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style LikeBook fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style CommentOnBook fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style ShareBook fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
    style ViewRelatedBooks fill:#000,stroke:#fff,stroke-width:1px,color:#fff,opacity:0.7
```
