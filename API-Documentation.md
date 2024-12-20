## Login

Let's an existing user login by sending its username and password. Attaches auth cookies to the response.

### Request

```json
POST api/login

{
    "username": "",
    "password": ""
}
```

### Response

```json
{
    "message": "Login successful",
    "username": "",
    "user_id": "",
    "name": "",
    "surname": "",
    "email": "",
    "labels": ""
}
```

```json
{
    "error": "Invalid username or password",
}
```

## Register

Let's a user register to Spot On.

### Request

```json
POST api/register

{
    "name": "",
    "surname": "",
    "username": "",
    "email": "",
    "password": "",
    "labels": ""
}
```

### Response

```json
{
    "message": "Registration successful",
    "username": "",
    "user_id": "",
    "name": "",
    "surname": "",
    "email": "",
    "labels": ""
}
```

```json
{
    "error": "Username already exists"
}
```

```json
{
    "error": "Email already registered"
}
```

## Forget password

Initializes the "forgot password" workflow. When this endpoint is called, if the user with the email provided exists, the user gets an email that has a link to the password reset page.

### Request

```json
POST api/forget-password

{
    "email": ""
}
```

### Response

```json
{
    "success": "We have sent you a link to reset your password"
}
```

```json
{
    "error": "User with credentials not found"
}
```


## Reset password

The second part of the "forget password" workflow. The request must have a valid "reset token". The "reset token" is only given to the user via an email, that has the reset token embedded in the spotonapp.win url.

### Request

```json
POST api/reset-password

{
    "token": "",
    "new_password": "",
    "confirm_password": ""
}
```

### Response

```json
{
    "success": "Password updated"
}
```

```json
{
    "error": "Passwords do not match"
}
```

```json
{
    "error": "No user found"
}
```


## Get user

Gets the current authenticated user.

### Request

```json
GET api/get_user
```

### Response

```json
{
    "message": "User details retrieved",
    "username": "",
    "user_id": "",
    "name": "",
    "surname": "",
    "email": "",
    "labels": ""
}
```

```json
{
    "error": "User not authenticated"
}
```

## Logout

Current authenticated user is logged out.

### Request

```json
POST api/logout
```

### Response

```json
{
    "message": "Logout successful"
}
```

## Follow

Follows a user. Must be authenticated.

### Request

```json
POST api/follow/<int: user_id>
```

### Response

```json
{
    "message": "You are now following ..."
}
```

## Unfollow

Unfollows a user. Must be authenticated

### Request

```json
POST api/unfollow/<int: user_id>
```

### Response

```json
{
    "message": "You have unfollowed ..."
}
```

## Create post

Create a post. Must be authenticated.

### Request

```json
POST api/create-post

{
    "link": "",
    "image": "",
    "comment": "",
    "latitude": "",
    "longitude": "",
}
```

### Response

```json
{
    "message": "Post created successfully",
    "post_id": ""
}
```

```json
{
    "error": "Failed to fetch content description"
}
```

## Get user posts

Gets a user's posts. Must be authenticated.

### Request

```json
GET api/get-user-posts?user_id=&page_number=&page_size=
```

### Response

```json
{
    "posts": [
        {
            "id": "",
            "comment": "",
            "image": "",
            "link": "",
            "created_at": "",
            "total_likes": "",
            "total_dislikes": "",
            "tags": [""]
        }
    ],
    "current_page": "",
    "total_pages": "",
    "total_posts": ""
}
```

## Get posts

Get specific post(s) by providing either:

- post id: Get post with ID
- post link: Get all posts for spotify link
- start date & end date: Posts between date

The last option returns paginated data and requires fields page_number and page_size to be present.

### Request

```json
POST api/get-posts

{
    "post_id": "",
}
```

or

```json
POST api/get-posts

{
    "post_link": "",
}
```

or

```json
POST api/get-posts

{
    "start_date": "",
    "end_date": "",
    "page_number": "",
    "page_size": "",
}
```

### Response

```json
{
    "id": "",
    "comment": "",
    "image": "",
    "link": "",
    "created_at": "",
    "total_likes": "",
    "total_dislikes": "",
    "content": {
        "id": "",
        "link": "",
        "description": "",
        "content_type": ""
    }
    "tags": [""]
}
```

```json
    "posts": [
        {
            "id": "",
            "comment": "",
            "image": "",
            "link": "",
            "created_at": "",
            "total_likes": "",
            "total_dislikes": "",
            "content": {
                "id": "",
                "link": "",
                "description": "",
                "content_type": ""
            }
            "tags": [""]
        }
    ]
```

## Like post

Likes a post. Must be authenticated.

### Request

```json
POST api/posts/<int:post_id>/like
```

### Response

```json
{
    "status": "success",
    "message": "Post liked"
}
```

```json
{
    "status": "success",
    "message": "Post not found"
}
```

```json
{
    "status": "success",
    "message": "Post already liked"
}
```
## Dislike post

Dislike post. Must be authenticated.

### Request

```json
POST api/posts/<int:post_id>/dislike
```

### Response

```json
{
    "status": "success",
    "message": "Post disliked"
}
```

```json
{
    "status": "success",
    "message": "Post not found"
}
```

```json
{
    "status": "success",
    "message": "Post already disliked"
}
```

## Most shared nearby

Most shared posts nearby the user. Must be authenticated.

### Request

```json
GET api/most-shared-nearby-things?latitude=&longitude=&radius=&page=&size=
```

### Response

```json
{
    "songs": [
        {
            "id": "",
            "comment": "",
            "image": "",
            "link": "",
            "created_at": "",
            "total_likes": "",
            "total_dislikes": "",
            "content": {
                "id": "",
                "link": "",
                "description": "",
                "content_type": ""
            }
            "tags": [""]
        }
    ],
    "pagination": {
        "page": "",
        "size": "",
        "total_pages": "",
        "total_songs": ""
    }
}
```

```json
{
    "error": "Invalid input for latitude, longitude, radius, page, or size."    
}
```
## Save now playing

Saves what user plays. Must be authenticated.

### Request

```json
POST api/save-now-playing

{
    "link": "",
    "latitude": "",
    "longitude": ""
}
```

### Response

```json
{
    "message": "Now playing data saved successfully.",
    "id": ""
}
```

## Most listened nearby

Returns most listened songs nearby a user. Must be authenticated.

### Request

```json
GET api/most-listened-nearby?latitude=&longitude=&radius=
```

### Response

```json
{
    "tracks": [
        {
            "link": "",
            "description": "",
            "count": ""
        }
    ]
}
```

## Search

Search in posts on Spot On

### Request

```json
GET api/search?search=&page=&page_size=
```

### Response

```json
{
    "content_results_count": "",
    "profile_results_count": "",
    "page": "",
    "page_size": "",
    "contents": [
        {
            "id": "",
            "link": "",
            "description": "",
            "content_type": "",
            "artist_names": [""],
            "playlist_name": "",
            "album_name": "",
            "song_name": "",
            "genres": [""],
            "ai_description": "",
            "lyrics": ""
        }
    ],
    "profiles": [
        {
            "id": "",
            "user_id": "",
            "name": "",
            "surname": "",
            "labels": [""],
            "username": "",
        }
    ],

}
```


## Random Song
Fetches random songs from Spotify

### Request

```json
GET api/random-songs?limit=&genre=&q=
```

### Response

```json
{
  "songs": [
    {
       "link": "",
       "name": "",
       "artist": ""
    }
  ],
  "count": "",
}
```


## Get Pages Of Spotify Embeds
Fetch posts with AI descriptions and content suggestions

### Request

```json
GET api/get_pages_of_spot_embeds?id=&link=&start_date=&end_date=&page=&page_size=
```

### Response

```json
{
    'id': "",
    'link': "",
    'content_type': "",
    'artist_names': "",
    'playlist_name': "",
    'album_name': "",
    'song_name': "",
    'genres': "",
    'ai_description': "",
    'suggestions': [{
        'name': "",
        'artist': "",
        'spotify_url': "",
        'reason': ""
    }]
}
```


## Get Lyrics
Get lyrics from database or fetch from Musixmatch if not available.
Query parameters:
    - spotify_url: Spotify URL to lookup content and fetch lyrics
    - force_refresh: Optional boolean to force refresh lyrics from Musixmatch
### Request

```json
GET api/get_lyrics?spotify_url=&force_refresh=
```

### Response

```json
{
  "lyrics": "",
  "source": "",
  "source_url": ""
}
```


## Get Song Quiz Lyrics


### Request

```json
GET api/get_song_quiz_lyrics
```

### Response

```json
{
    "lyric_snippet": "",
    "options": [
      {
        "link": "",
        "name": "",
        "artist": ""
      },
      {
        "link": "",
        "name": "",
        "artist": ""
      },
      {
        "link": "",
        "name": "",
        "artist": ""
      }
    ],
    "correct_link": ""
  }
```

## Search Spotify
This endpoint allows searching for tracks, albums, or artists on Spotify using a query string.  
You can optionally specify the type of content to search (track, album, artist) and the number of results.

### Request

```json
GET api/search_spotify?q={query}&type={track,album,artist}&limit={1-50}
```

```json
{
    "results": {
      "tracks": [
        {
          "id": "",
          "name": "",
          "artists": [""],
          "album": "",
          "preview_url": "",
          "external_url": "",
          "image_url": ""
        }
      ],
      "albums": [
        {
          "id": "",
          "name": "",
          "artists": [""],
          "release_date": "",
          "external_url": "",
          "image_url": ""
        }
      ],
      "artists": [
        {
          "id": "",
          "name": "",
          "genres": [""],
          "external_url": "",
          "image_url": ""
        }
      ]
    },
    "query": ""
  }
```

## Authenticate on Spotify
This endpoint generates a Spotify authorization URL that the user can visit to connect their Spotify account. It does not require authentication.

### Request

```json
GET api/spotify/auth/
```

```json
{
  "auth_url": "string"
}
```


## User Spotify Status
This endpoint checks if the user is currently connected to Spotify.  
If connected, it returns `connected: true`; otherwise, `connected: false`.

### Request

```json
GET api/spotify/status/
```

### Response

```json
{
  "connected": true
}
```

## Redirect Spotify Callback
This endpoint is called by Spotify after the user grants permission. It exchanges the `code` parameter for an access token, refresh token, and user profile information. On success, it associates the tokens with the currently authenticated user and redirects the user to a predefined frontend URL.

### Request

```json
GET api/spotify/callback/?code={authorization_code}
```

### Response

On success (redirects to frontend):
No direct JSON response. The user is redirected to https://spotonapp.win/view-playlist?connected=true

On error:

```json
{
  "error": "string"
}
```
