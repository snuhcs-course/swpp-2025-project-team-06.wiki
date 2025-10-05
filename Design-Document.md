# Document Revision History
| Date | Version | Details |
|-|-|-|
| 2025/10/05 | v1.0 | Initial Documentation |
# System Design

## System Architecture

<img style="width:500px; height:auto" alt="system-architecture" src="https://github.com/user-attachments/assets/b1516d82-fafd-4f74-9d1a-6b642446fd0a" />

The figure above illustrates the architecture of our application that integrates an Android frontend with a Django REST backend and multiple cloud-based resources. The frontend, built with Android and connected through Retrofit, communicates with the backend via RESTful APIs to handle user interactions such as uploading photos, tagging images, and retrieving semantic search results.

On the backend, the application runs on Amazon EC2 using the Django REST Framework to process client requests, manage user data, and coordinate external services. When an image is uploaded, the backend utilizes a Vision Transformer model from Hugging Face for generating an embedding vector that captures the image’s semantic content. These embeddings are stored in Qdrant, a vector database optimized for similarity search, enabling fast and accurate retrieval of visually or contextually related images. Meanwhile, user profiles, authentication data, and metadata are maintained in Amazon RDS (MySQL), ensuring reliability and scalability. This modular architecture allows efficient communication between components and supports both high-performance vector search and flexible backend management for future expansion.

## Class Diagrams and Data Models

### Android Class Diagram
<img style="width:1000px; height:auto" alt="image" src="https://github.com/user-attachments/assets/73de8a6d-71b3-425f-88fd-38b25b03f81e" />

This is a class diagram of an Android application designed based on the MVVM (Model-View-ViewModel) architecture. It is structured as follows:
View (UI Layer)
- MainActivity: The app's entry point
- AppNavigation: Manages navigation between screens using a Navigation Component
- Screens (HomeScreen, LocalPhotoScreen, AlbumScreen, etc.): Composable functions that compose each UI screen. These screens are updated based on data status changes.
ViewModel
- LocalViewModel: Manages local data
- ServerViewModel: Manages data received from a remote server
Model
- Repository (LocalRepository, RemoteRepository): Abstracts the data source and separates it from the ViewModel
- Data Source: Implements APIService via Retrofit and communicates with the server
- Data Class: Tag, Photo, Album

### Backend Class Diagram

<img style="width:700px; height:auto;" alt="image" src="https://github.com/user-attachments/assets/721a95b4-e98c-4aa1-87da-b7c5450f33c2" />

This class diagram outlines the backend architecture for the MomenTag app, a photo management system designed for tag-based searching and recommendations. The core components are the User, Photos, and Tags classes. The User class manages user accounts and authentication. The Photos class stores image data, including crucial attributes like a vector embedding and location data, which enable semantic search and location-based filtering. The Tags class allows users to create personalized tags, which also have their own embedding vector for similarity comparisons. A many-to-many relationship between photos and tags is established through the Photo_Tag join table, allowing a single photo to have multiple tags and a single tag to be applied to many photos. This structure supports key functionalities like searching photos via tags, adding or changing a photo's tags, and generating recommendations within the MomenTag application.

### ER Diagram

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/47422f79-ef89-4e6f-8c11-dbf0a98512ae" />

The schema consists of four main entities (User, Photos, Tags, and Photo_Tag) that together define how users, their uploaded photos, and associated semantic tags are connected.

User table contains the information (username, password, and email) for each user. id is the primary key.

Photos table contains information of the photos that are uploaded to the server. photo_id is the primary key, and id is a foreign key that indicates who posted the photo. photo_path_id is the photo id for using MediaStore url, so we can reconstruct the url to access via MediaStore api to load the photo. embedding field stores the photo’s semantic representation vector, which is primarily managed in Qdrant for fast similarity search but is also mirrored in the relational database for structural consistency and metadata queries. created_at, location_lat, location_lng is metadata of the photo. **Note that the plain file of the photos are not uploaded into RDB server and are kept safe in android local storage. Only its path id and metadata, and embedding are uploaded.**

The Tags table stores semantic labels and their corresponding embeddings, enabling flexible search and association with photos. 

The Photo_Tag table serves as a junction entity, allowing many-to-many relationships between photos and tags, which captures the rich, dynamic connections between visual content and its conceptual meanings.

By combining Qdrant for vector storage and MySQL for structured metadata, this hybrid design achieves the best of both worlds: efficient semantic retrieval through vector similarity search and reliable relational integrity for user and metadata management.

# API Specification

## 1. Register (Sign Up) and Sign In

### 1.1. Register - Create a new user account

- HTTP Method: `POST`
- URL Path: `/api/regi`
- Description: Create an account using user email, password, and username

#### Request Body (JSON)

| Field Name | Type   | Required | Description                         |
|-----------:|--------|:--------:|-------------------------------------|
| email      | String |    O     | User email (account ID)             |
| password   | String |    O     | Password (at least 8 characters, same rules apply) |
| username   | String |    O     | User display name (nickname)        |

Example:

```http
POST /api/regi
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "username": "testuser"
}
```

#### Response

| Field Name    | Type   | Required | Description |
|---------------|--------|:--------:|-------------|
| data.userId   | uuid   |    O     | User ID     |
| data.email    | String |    O     | Registered email |
| data.username | String |    O     | Nickname    |

Success (201 Created) – registration completed

```json
{
  "data": {
    "userId": "uuid-for-user-1",
    "email": "user@example.com",
    "username": "testuser"
  }
}
```

Error (409 Conflict) – email already in use

---

### 1.2. Standard Sign In

- HTTP Method: `POST`
- URL Path: `/api/signin`
- Description: Authenticate user and grant access (issue token?)

#### Request Body (JSON)

| Field Name | Type   | Required | Description               |
|-----------:|--------|:--------:|---------------------------|
| email      | String |    O     | Email used during registration |
| password   | String |    O     | Password                  |

Example:

```http
POST /api/signin
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

#### Response

| Field Name       | Type   | Required | Description                          |
|-----------------:|--------|:--------:|--------------------------------------|
| data.accessToken | String |    O     | JWT access token (signed with secret)|

Success (200 OK) – returns access token (in response header)

```
Authorization: ~~
```

Errors:

| Status | When                                |
|------:|-------------------------------------|
| 400   | Bad request format (missing/invalid) |
| 401   | Email or password mismatch          |
| 423   | Account locked/disabled             |
| 429   | Too many login attempts             |
| 500   | Server error                        |

---

## 2. Initial Permission Sync

Synchronize metadata for photos the app is allowed to access on the user's device.

### 2.1. Sync Allowed Photos Metadata

- HTTP Method: `POST`
- URL Path: `/api/photos/sync`
- Description: Upload metadata (or album metadata) of photos that the app is permitted to access on the device and store them on the server

#### Request Body (JSON)

> `photos` contains an array of photo objects

| Field Name | Type   | Required | Description                                                |
|-----------:|--------|:--------:|------------------------------------------------------------|
| photoId    | uuid   |    O     | Unique photo identifier assigned by the app               |
| filename   | String |    O     | Photo file name                                            |
| createdAt  | String |    O     | Photo creation timestamp (e.g., `2025-09-15T10:30:00Z`)   |
| location   | Object |    X     | Location info. May include `latitude` and `longitude`; can be `null` if absent |

Example:

```json
{
  "photos": [
    {
      "photoId": "uuid-for-photo-1",
      "filename": "IMG_001.jpg",
      "createdAt": "2025-09-15T10:30:00Z",
      "location": {
        "latitude": 37.5665,
        "longitude": 126.9780
      }
    }
  ]
}
```

#### Response

- Success (202 Accepted) – the sync request was accepted
- Error (400 Bad Request) – invalid photo data format

---

### 2.2. Sync Allowed Album Metadata

- HTTP Method: `POST`
- URL Path: `/api/albums/sync`
- Description: Upload metadata for albums the app is permitted to access on the device and store it on the server. An album groups multiple photos; each album has a unique ID and a list of photo IDs. Use this when permission is set at album level.

#### Request Body (JSON)

> `albums` contains an array of album objects

| Field Name | Type       | Required | Description                         |
|-----------:|------------|:--------:|-------------------------------------|
| albumId    | uuid       |    O     | Unique album identifier assigned by the app |
| title      | String     |    O     | Album name                          |
| createdAt  | String     |    O     | Album creation timestamp (e.g., `2025-08-01T00:00:00Z`) |
| photoIds   | Uuid Array |    O     | Array of `photoId` values included in the album |

Example:

```json
{
  "albums": [
    {
      "albumId": "uuid-for-album-1",
      "title": "Screenshot",
      "createdAt": "2025-08-01T00:00:00Z",
      "photoIds": ["uuid-for-photo-1"]
    }
  ]
}
```

#### Response

- Success (202 Accepted) – the sync request was accepted
- Error (400 Bad Request) – invalid album data format

---

## 3. Home Screen

### 3.1. Tag Group Album View

- HTTP Method: `GET`
- URL Path: `/api/home/tags-view`
- Description: Retrieve tag-based album information to render a grid of albums on the home screen
- Request Params: none

#### Response

| Field Name    | Type   | Required | Description   |
|--------------:|--------|:--------:|---------------|
| tagId         | uuid   |    O     | Tag ID        |
| tagName       | String |    O     | Tag name      |
| photoCount    | Number |    O     | Number of photos |
| coverPhotoUrl | String |    O     | Cover thumbnail URL |

Success (200 OK) – returns tag-grouped album info

```json
{
  "data": [
    {
      "tagId": "uuid-for-tag-1",
      "tagName": "Travel",
      "photoCount": 58,
      "coverPhotoUrl": "https://.../thumb_101.jpg"
    }
  ]
}
```

---

### 3.2. Delete Tag Completely

- HTTP Method: `DELETE`
- URL Path: `/api/tags/{tagId}`
- Description: Permanently remove a specific tag from the system (also removes it from photos that had the tag)

Path Parameter:

| Key   | Type | Required | Description      |
|------:|------|:--------:|------------------|
| tagId | uuid |    O     | ID of the tag to delete |

Example:

```http
DELETE /api/tags/uuid-for-tag-1
```

#### Response

| Field Name | Type | Required | Description |
|-----------:|------|:--------:|-------------|
| tagId      | uuid |    O     | Deleted tag ID |

- Success (204 No Content) – returns only status code with no body on success
- Error (404 Not Found) – tag not found

---

## 4. Search and Photo Details

### 4.1. Keyword Photo Search

- HTTP Method: `GET`
- URL Path: `/api/search/photos`
- Description: Search photos relevant to the user-provided query (`q`)

Query Parameter:

| Key | Type   | Required | Description |
|----:|--------|:--------:|-------------|
| q   | String |    O     | Search keyword(s) |

Example:

```http
GET /api/search/photos?q=Seoul%20travel HTTP/1.1
```

#### Response

| Field Name    | Type   | Required | Description     |
|---------------|--------|:--------:|-----------------|
| photoId       | uuid   |    O     | Photo ID        |
| thumbnailUrl  | String |    O     | Thumbnail URL   |

Success (200 OK) – returns list of photos matching the query

```json
{
  "data": [
    {
      "photoId": "uuid-for-photo-1",
      "thumbnailUrl": "https://.../thumb_101.jpg"
    }
  ]
}
```

---

### 4.2. AI Tag Recommendations for a Photo

- HTTP Method: `GET`
- URL Path: `/api/photos/{photoId}/tags/recommendations`
- Description: Returns AI-recommended tags that would be suitable to add to the specified photo

Path Parameter:

| Key     | Type | Required | Description              |
|--------:|------|:--------:|--------------------------|
| photoId | uuid |    O     | Photo ID to get recommendations for |

Example:

```http
GET /api/photos/uuid-for-photo-1/tags/recommendations
```

#### Response

| Field Name | Type   | Required | Description   |
|-----------:|--------|:--------:|---------------|
| name       | String |    O     | Recommended tag name |

Success (200 OK) – returns list of recommended tags

```json
{
  "data": [
    { "name": "sea" }
  ]
}
```

---

### 4.3. Replace Photo's Tag List

- HTTP Method: `PUT`
- URL Path: `/api/photos/{photoId}/tags`
- Description: Replace the tag list for a photo with the specified list

Path Parameter:

| Key     | Type | Required | Description         |
|--------:|------|:--------:|---------------------|
| photoId | Uuid |    O     | ID of the photo to update |

Request Body (JSON):

| Field Name | Type       | Required | Description          |
|-----------:|------------|:--------:|----------------------|
| tagIds    | Uuid Array |    O     | Array of tag IDs to set on the photo |

Example:

```http
PUT /api/photos/uuid-for-photo-1/tags
Content-Type: application/json

{
  "tagIds": ["uuid-for-tag-1"]
}
```

Response (may vary by implementation):

| Field Name | Type       | Required | Description |
|-----------:|------------|:--------:|-------------|
| tagIds     | Uuid Array |    O     | Array of tag IDs |

Success (200 OK) – photo tags were successfully updated

```json
{
  "data": [
    { "tagId": "uuid-for-tag-1", "name": "Travel" }
  ]
}
```

---

## 5. Tag-specific Features

### 5.1. Get Photos by Tag

- HTTP Method: `GET`
- URL Path: `/api/tags/{tagId}/photos`
- Description: Retrieve all photos associated with the selected tag (used from home or search screens)

Path Parameter:

| Key   | Type | Required | Description     |
|------:|------|:--------:|-----------------|
| tagId | uuid |    O     | Tag ID to query |

Example:

```http
GET /api/tags/uuid-for-tag-1/photos HTTP/1.1
```

#### Response

| Field Name    | Type   | Required | Description   |
|--------------:|--------|:--------:|---------------|
| tagId         | uuid   |    O     | Tag ID        |
| tagName       | String |    O     | Tag name      |
| photoId       | String |    O     | Photo ID      |
| thumbnailUrl  | String |    O     | Thumbnail URL |

Success (200 OK) – returns tag info and list of photos with that tag

```json
{
  "data": {
    "tagInfo": {
      "tagId": "uuid-for-tag-1",
      "tagName": "Travel"
    },
    "photos": [
      { "photoId": "uuid-for-photo-1", "thumbnailUrl": "https://.../thumb_101.jpg" }
    ]
  }
}
```

Error (404 Not Found) – tag with that `tagId` does not exist

---

### 5.2. Bulk Delete Photos

- HTTP Method: `DELETE`
- URL Path: `/api/delphotos`
- Description: Permanently delete multiple photos on the device by passing multiple photo IDs

Request Body (JSON):

| Field Name | Type       | Required | Description                 |
|-----------:|------------|:--------:|-----------------------------|
| photoIds   | Uuid Array |    O     | Array of photo IDs to delete |

Example:

```http
DELETE /api/delphotos
Content-Type: application/json

{
  "photoIds": ["uuid-for-photo-1"]
}
```

Response:

- Success (200 OK) – requested photos were deleted
- Error (400 Bad Request) – `photoIds` array is empty

---

## 6. Creating Tags

### 6.1. Create a New Tag and Return Recommended Related Photos

Create a new tag name and select base photos to attach; the response should also include recommended related photos.

- HTTP Method: `POST`
- URL Path: `/api/tags`
- Description: Create a new tag and return recommended photos

Request Body (JSON):

| Key     | Type       | Required | Description                     |
|--------:|------------|:--------:|---------------------------------|
| tagName | String     |    O     | Name of the new tag             |
| photoIds| Uuid Array |    O     | Photo IDs to initially attach to the tag |

Example:

```http
POST /api/tags
Content-Type: application/json

{
  "tagName": "Jeju Family Trip",
  "photoIds": ["uuid-for-photo-1"]
}
```

#### Response

| Field Name   | Type  | Required | Description |
|-------------:|-------|:--------:|-------------|
| photoId      | uuid  |    O     | Photo ID    |
| thumbnailUrl | String|    O     | Thumbnail URL |

Success (201 Created) – returns created tag info and recommended photos

```json
{
  "data": {
    "createdTag": {
      "tagId": "uuid-for-tag-15",
      "tagName": "Jeju Family Trip"
    },
    "recommendedPhotos": [
      { "photoId": "uuid-for-photo-2", "thumbnailUrl": "https://.../thumb_102.jpg" }
    ]
  }
}
```

Error (409 Conflict) – tag name already exists

---

### 6.2. Add Photos to an Existing Tag

- HTTP Method: `POST`
- URL Path: `/api/tags/{tagId}/photos`
- Description: Add multiple photos to a specific existing tag

Path Parameter:

| Key   | Type | Required | Description     |
|------:|------|:--------:|-----------------|
| tagId | uuid |    O     | Tag ID to add photos to |

Request Body (JSON):

| Field Name | Type       | Required | Description                 |
|-----------:|------------|:--------:|-----------------------------|
| photoIds   | Uuid Array |    O     | Array of photo IDs to add to the tag |

Example:

```http
POST /api/tags/uuid-for-tag-15/photos
Content-Type: application/json

{
  "photoIds": ["uuid-for-photo-2"]
}
```

Response:

- Success (201 Created) – photos added to tag
- Error (404 Not_found) – non-existent photo or tag

---

## 7. Stories Features

### 7.1. Story Photos Retrieval (with Recommended Tags)

- HTTP Method: `GET`
- URL Path: `/api/stories`
- Description: Retrieve automatically generated story lists; each photo should include recommended tags

Query Parameters:

| Key      | Type   | Required | Description                                |
|---------:|--------|:--------:|--------------------------------------------|
| priority | String |    X     | Sorting criteria (`latest`, `recommended`) |

Example:

```http
GET /api/stories?priority=latest
```

#### Response

| Field Name      | Type   | Required | Description      |
|----------------:|--------|:--------:|------------------|
| photoId         | uuid   |    O     | Photo ID         |
| originalUrl     | String |    O     | Original photo URL |
| details         | Object |    X     | Photo details     |
| recommendedTags | Object Array | O  | Array of recommended tags for the photo |

`recommendedTags` item structure:

| Field Name | Type   | Required | Description |
|-----------:|--------|:--------:|-------------|
| tagId      | uuid   |    O     | Tag ID      |
| name       | String |    O     | Tag name    |

Success (200 OK) – returns stories with photos and recommended tags

```json
{
  "data": [
    {
      "title": "Last weekend, Seoul outing",
      "photos": [
        {
          "photoId": "uuid-for-photo-210",
          "originalUrl": "https://.../original_210.jpg",
          "details": {},
          "recommendedTags": [
            { "tagId": "uuid-for-tag-25", "name": "sea" }
          ]
        }
      ]
    }
  ]
}
```

---

### 7.2. Select Recommended Tag for a Story Photo (A/B)

- HTTP Method: `POST`
- URL Path: `/api/photos/{photoId}/tags`
- Description: Add a single tag to a photo — typically used in the Story UI where two AI-suggested tags are shown and one is chosen

Path Parameter:

| Key     | Type | Required | Description     |
|--------:|------|:--------:|-----------------|
| photoId | uuid |    O     | Photo ID to add the tag to |

Request Body (JSON):

| Key   | Type | Required | Description       |
|------:|------|:--------:|-------------------|
| tagId | uuid |    O     | ID of the tag to add |

Example:

```http
POST /api/photos/uuid-for-photo-210/tags
Content-Type: application/json

{
  "tagId": "uuid-for-tag-1"
}
```

Response:

- Success (201 Created)

---

### 7.3. Story Retrieval (Retrospective Use?)

The app retrieves photos for stories automatically according to some criteria.

- HTTP Method: `GET`
- URL Path: `/api/stories`
- Description: Retrieve automatically generated story lists. I suggested adding `priority` to specify sort order.

Query Parameter:

| Key      | Type   | Required | Description                         |
|---------:|--------|:--------:|-------------------------------------|
| priority | String |    X     | Sort order (e.g., `latest`, `recommended`) |

Example:

```http
GET /api/v1/stories?priority=latest HTTP/1.1
```

#### Response

Success (200 OK) – returns photos included in each story

```json
{
  "isSuccess": true,
  "code": 200,
  "message": "Story retrieval successful",
  "data": [
    {
      "title": "Last weekend, Seoul outing",
      "photos": [
        {
          "photoId": "uuid-for-photo-210",
          "originalUrl": "...",
          "details": {}
        },
        {
          "photoId": "uuid-for-photo-215",
          "originalUrl": "...",
          "details": {}
        }
      ]
    }
  ]
}
```

# Testing Plan

## Unit Testing & Integration Testing

### Android Frontend
- Unit Test: jUnit
- Integration Test: jUnit + Compose UI Test

The Android application follows the MVVM architecture. Therefore the logic is concentrated in the Repository and ViewModel layers.
For unit testing, we employ JUnit to validate core logic and synchronization between the local and remote repositories. Mock objects and MockWebServer are used for simulating network responses without depending on actual backend communication.

Since we use Jetpack Compose in our project, and composable functions are declarative without business logic, they are not a direct subject of unit test. Instead, integration tests using JUnit and Compose UI Test are performed to ensure that user interactions trigger the expected ViewModel updates and UI state changes correctly. The Compose UI Test enables simulation of user activities such as pressing the button and navigating through pages.

### Backend
- Unit Test: unittest + DRF APITestCase
- Integration Test: DRF APIClient

For backend testing, we use Python’s unittest framework and Django REST Framework’s APITestCase to perform unit tests on models, serializers, and views. For integration test, we use the DRF APIClient to simulate API requests and responses. These tests simulates interactions between models, serializers, and views. 

By combining these tests, we ensure data consistency between our relational database and Qdrant, and verify that both systems work properly under realistic client actions. 

## Acceptance Testing

These are the five user stories for user acceptance testing. 

### Natural language photo search
As a user with a large photo collection,
I can search photos using natural language,
so that I can quickly find the images I want.

### Personalized Tags
As a user who struggles with ambiguous categories,
I can search by personalized tags,
so that I can easily locate and group photos that match my interests (e.g., escape room photos).

### Find similar photos effectively
As a user managing many photos,
I can filter by mood or theme tags,
so that I can select photos that fit a desired aesthetic for Instagram or product pages efficiently.

### Tag recommendations

As a user who wants better photo organization,
I can automatically generate tags and approve them via a story feature,
so that my photos are effectively categorized without manual effort.

### Incomplete memory-based photo search
As a user with incomplete memories of a specific event,
I can search for photos related to that event,
so that I can find images even if I don’t remember all the details.

# Proof of Concept

## Embedding & Natural Language Query Experiments

### Embedding Time Analysis

- Text embedding model: clip-ViT-B-32-multilingual
- Image embedding model: clip-ViT-B-32
- Dataset: COCO 2017 validation set (5000 images, ~778MB): Each image is labeled with some categories.
- Metric: Cosine similarity
- Total embedding time: 28s

### Natural Language Query (Semantic Search)

- Query Processing: Naive (embedded the whole query as a single block)
- Time: All the query took less then 1 second
- Query: 도시의 야경
<img style="width:1189px; height:auto" alt="image1" src="https://github.com/user-attachments/assets/9c776cbd-2677-4b40-8b8c-fc222413ca4f" />
<br>
<br>

- Query: 평화로운 시골 풍경
<img style="width:1225px; height:auto" alt="image2" src="https://github.com/user-attachments/assets/b1262532-6f50-4163-b981-a7f09a3461bd" />
<br>
<br>

- Query: 갈색 개
<img style="width:1232px; height:auto" alt="result0" src="https://github.com/user-attachments/assets/9801db27-573b-4161-a95f-d8afa08a4265" />
<br>
<br>

- Query: 현대적인 건물 사이로 보이는 하늘
<img style="width:1219; height:auto" alt="result3" src="https://github.com/user-attachments/assets/e486d52d-01c7-4986-a60d-6b143220aeac" />
<br>
<br>


## Tag-based Search Experiments

### Setting

- Text embedding model: clip-ViT-B-32-multilingual
- Image embedding model: clip-ViT-B-32
- Dataset: COCO 2017 validation set (5000 images, ~778MB): Each image is labeled with some categories.

### Naive Category Search

- Method: Search with the tags as a natural language query for semantic search (e.g. category : ['elephant', 'spoon', 'book', 'cup', …])
- Result: Works very well. 
- Analysis: Even though it is an expected result, further analyses with personalized photos are required.

### Similarity between A Tag and The Corresponding Center Vector

- Method: We compare the two vectors: an embedding of a tag, and its corresponding center vector. In this experiment, the corresponding center vector was set as the arithmetic mean of multiple embeddings whose original photo has the tag. The cosine similarity was used as the metric.
- Result: The cosine similarity between an embedding of a tag and its corresponding center vector is around 0.3.

### Comparing Naive Tag-Embedding Search with Center Vector Search

- Method: Two experiments were carried out. Before conducting the experiments, a category was chosen and all the photos that were categorized as the category was tagged. In this experiment, the number of photos that were included in this category was 65 out of 5000. 

1) Tag-Embedding Search (TES): The query is the natural language word a category.
2) Center Vector Search (CVS): The query is the corresponding center vector of the category used in tag-embedding search. 

After executing the semantic search on the two experiments TES and CVS, the photos were sorted in the order of similarity to the query. After that, accuracy was measured. Let the number of photos in top-k that is actually categorized as the category in TES be $l$. Top-k accuracy is defined as $\frac{l}{k}$.

- Result 

| | Similarity | Accuracy |
|-|-|-|
| Tag-Embedding Search | 0.3(#1)~0.23(#100) | 45/45 (top-45), 47/50 (top-50), 55/100 (top-100) |
| Center Vector Search | 0.93(#1)~0.76(#100) | 25/25 (top-25), 34/50 (top-50), 48/100 (top-100) |

- Analysis: Since the center vector is literally the arithmetic center of the photos that is categorized as the category, it is natural that the similarity has gone up in CVS. However, CVS showed less accuracy than TES. It seems that the embedding of a natural language word of the category(tag) represents the semantic better. On the other hand, while the center vector showed less accuracy, it is obvious that the center vector will be appropriate where much more personalization is required. Therefore, a possible option is to find the best balance between two methods.

- Possible Improvement Directions
1) Move the center vector towards the natural language embedding of the category.
2) Find another vector that can represent the information better.
3) Since two of the experiments were conducted on a single category, it is required to carry out the experiments for another categories. We might gain some information about which kind of categories work best or worst on the search.

- An example from the results: the query was 'scissors' and the following two photos were included in the high rank of the result. The first one is correct, and the second one is wrong.

<img style="width:300px; height:auto" alt="image" src="https://github.com/user-attachments/assets/90f53706-e594-4d06-a91e-3ab14db2314a" />
<img style="width:300px; height:auto" alt="image" src="https://github.com/user-attachments/assets/0b607e3d-e575-4c00-8347-2369ab4269fe" />

### Probabilistic Tagging for Recommendation

- Method: Let $A$ be a category. Instead of tagging all the photos that is categorized as $A$, we tag each photos with probability $p$ independently. After that, 
1) Calculate the representative vector (center vector) of the tagged photos.
2) Sort the non-tagged photos with respect to similarity to the representative vector. 
3) Take the top-k elements as the tag-recommendation.

We have used the cosine similarity. This experiment is repeated through all the categories. The result shows the average of recommendation accuracy defined as the ratio between the number of $A$ category photos that were recommended and the total number of recommendation.

- Result: 

| $p$ | Top-50 | Top-10 |
|-|-|-|
| 0.01 | 0.48 | 0.54 |
| 0.03 | 0.54 | 0.52 |
| 0.05 | 0.51 | 0.63 |
| 0.1 | 0.53 | 0.73 |
| 0.3 | 0.47 | 0.67 |
| 0.5 | 0.39 | 0.61 |
| 0.9 | - | 0.24 |
| 0.95 | - | 0.14 |

- Discussion: Setting a representative vector and recommending a new photo for the tag might cause positive feedback. Also, in the real photo sets of the users, there will be many similar photos that is essentially same (due to the burst mode). We should handle this issue as well.

### Comparison between Many Similarity Metrics

- Method: We compare many types of similarity metrics including the cosine similarity with respect to the accuracy and time of Tag-Embedding Search with top-10, and Center-Recommend with top-10 and $p=0.1$. 
- Result:

Tag-Embedding Search (top-10)

| | Search Accuracy | Time of Text Embedding and Sorting |
|-|-|-|
| cos | 0.81 | 0.04464 |
| euc | 0.31 | 0.01683 |
| man | 0.73 | 0.00701 |
| lin(dot) | 0.71 | 0.01536 |
| pol | 0.71 | 0.01691 |
| rbf | 0.31 | 0.00818 |

Center-Recommend (top-10, $p=0.1$)

| | Recommendation Accuracy | Time of Sorting |
|-|-|-|
| cos | 0.7 | 0.07333 |
| euc | 0.73 | 0.00597 |
| man | 0.71 | 0.00566 |
| lin(dot) | 0.52 | 0.01402 |
| pol | 0.5 | 0.01861 |
| rbf | 0.7 | 0.00334 | 

- Analysis: There are some difference in accuracy but, there is no dramatic improvement from cosine similarity. However, the difference in total time is significant. Also, between the two experiments, the most effective metric was different. Because the RBF kernel is nonlinear and local in its nature, it is not well-suited for text embeddings, which are characterized by abstraction; however, it performs well in center-based approaches where points are truly close in distance.
