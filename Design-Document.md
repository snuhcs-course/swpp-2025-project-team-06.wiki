# Document Revision History
| Date | Version | Details |
|-|-|-|
| 2025/10/05 | v1.0 | Initial Documentation |
| 2025/10/10 | v1.1 | Update API Specifitation |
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

## Authentication APIs

### Sign up

<details>
  <summary><b>POST /api/auth/signup/</b></summary>

  Create a new user account.

  **Request**

  | Field Name | Type   | Required | Description            |
  |-----------:|--------|:--------:|------------------------|
  | username   | String |    O     | username of the user   |
  | password   | String |    O     | password of the user   |
  | email      | String |    O     | email of the user      |

  **Response**

  | Field Name | Type    | Description      |
  |-----------:|---------|------------------|
  | id         | Integer | id of the user   |

  - 201 Created: Success
  - 400 Bad Request: Request form mismatch
  - 409 Conflict: Email already in use

</details>

### Sign in

<details>
  <summary><b>POST /api/auth/signin/</b></summary>

  Sign in a user.

  **Request**

  | Field Name | Type   | Required | Description          |
  |-----------:|--------|:--------:|----------------------|
  | username   | String |    O     | username of the user |
  | password   | String |    O     | password of the user |

  **Response**

  | Field Name    | Type   | Description    |
  |--------------:|--------|----------------|
  | access_token  | String | access token   |
  | refresh_token | String | refresh token  |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch or No such user
  - 401 Unauthorized: Wrong email or password

</details>

### Sign out

<details>
  <summary><b>POST /api/auth/signout/</b></summary>

  Sign out a user.

  **Request**

  | Field Name    | Type   | Required | Description   |
  |--------------:|--------|:--------:|---------------|
  | refresh_token | String |    O     | refresh token |

  **Response**

  Empty response body.

  - 204 No Content: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired

</details>

### Refresh token

<details>
  <summary><b>POST /api/auth/refresh/</b></summary>

  Generate a new access token.

  **Request**

  | Field Name    | Type   | Required | Description   |
  |--------------:|--------|:--------:|---------------|
  | refresh_token | String |    O     | refresh token |

  **Response**

  | Field Name   | Type   | Description  |
  |-------------:|--------|--------------|
  | access_token | String | access token |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired or wrong

</details>

## Gallery APIs

### Retrieve photo list

<details>
  <summary><b>GET /api/photos/</b></summary>

  Get all the photos the user has uploaded.

  **Request**

  Empty request body.

  **Response**

  | Field Name     | Type        | Description                       |
  |---------------:|-------------|-----------------------------------|
  | photos         | Array       | array of photo objects            |
  
  photos array element
  | Field Name     | Type        | Description                       |
  |---------------:|-------------|-----------------------------------|
  | photo_id       | UUID        | photo id                          |
  | photo_path_id  | Integer     | photo path id for MediaStore url  |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired

</details>

### Retrieve photo detail

<details>
  <summary><b>GET /api/photos/{photo_id}/</b></summary>

  Get detailed information of tags of a single photo.

  **Request**

  Empty request body.

  **Response**

  | Field Name    | Type    | Description                      |
  |--------------:|---------|----------------------------------|
  | photo_path_id | Integer | photo path id for MediaStore url |
  | tags          | Array   | array of tag objects             |

  tags array element
  | Field Name    | Type    | Description                      |
  |--------------:|---------|----------------------------------|
  | tag_id        | UUID    | tag id                           |
  | tag           | String  | tag name                         |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No photo with photo_id as its id

</details>

### Upload photos

<details>
  <summary><b>POST /api/photos/</b></summary>

  Upload photos to the backend.

  **Request**

  | Field Name    | Type     | Required | Description                      |
  |--------------:|----------|:--------:|----------------------------------|
  | photos        | Array    |    O     | array of photo objects           |
  | photo         | File     |    O     | photo file                       |
  | filename      | String   |    O     | the name of the photo            |
  | photo_path_id | Integer  |    O     | photo path id for MediaStore url |
  | created_at    | DateTime |    O     | photo created timestamp          |
  | location      | Object   |    O     | location object                  |
  | lat           | Float    |    O     | latitude                         |
  | lng           | Float    |    O     | longitude                        |

  **Response**

  | Field Name | Type  | Description                        |
  |-----------:|-------|------------------------------------|
  | photo_ids  | Array | array of photo id objects          |
  
  photo_ids array element
  | Field Name | Type  | Description                        |
  |-----------:|-------|------------------------------------|
  | photo_id   | UUID  | primary key for the Photos table   |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired

</details>

### Delete a photo

<details>
  <summary><b>DELETE /api/photos/{photo_id}/</b></summary>

  Delete a photo from the app.

  **Request**

  Empty request body.

  **Response**

  Empty response body.

  - 204 No Content: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired

</details>

### Delete photos

<details>
  <summary><b>POST /api/photos/bulk-delete/</b></summary>

  Delete multiple photos from the app.

  **Request**

  | Field Name | Type  | Required | Description            |
  |-----------:|-------|:--------:|------------------------|
  | photos     | Array |    O     | array of photo objects |
  | photo_id   | UUID  |    O     | photo id               |

  **Response**

  Empty response body.

  - 204 No Content: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired

</details>

### Add a tag to a photo

<details>
  <summary><b>POST /api/photos/{photo_id}/tags/</b></summary>

  Create a new Tag-Photo relation.

  **Request**

  | Field Name | Type | Required | Description |
  |-----------:|------|:--------:|-------------|
  | tag_id     | UUID |    O     | tag id      |

  **Response**

  Empty response body.

  - 201 Created: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No such tag or photo

</details>

### Delete a tag from a photo

<details>
  <summary><b>DELETE /api/photos/{photo_id}/tags/{tag_id}/</b></summary>

  Delete a Tag-Photo relation.

  **Request**

  Empty request body.

  **Response**

  Empty response body.

  - 204 No Content: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No such tag or photo

</details>

### Retrieve photos list for a tag
<details>
  <summary><b>GET /api/photos/albums/{tag_id}/</b></summary>

  Get a list of photos in a tag album.

  **Request**

  Empty request body.

  **Response**

  | Field Name    | Type    | Description                      |
  |--------------:|---------|----------------------------------|
  | photos        | Array   | array of photo objects           |

  photos array element
  | Field Name    | Type    | Description                      |
  |--------------:|---------|----------------------------------|
  | photo_id      | UUID    | photo id                         |
  | photo_path_id | Integer | photo path id for MediaStore url |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No tags with tag_id as its id

</details>

### Retrieve tag list

<details>
  <summary><b>GET /api/tags/</b></summary>

  Get all the tags that the user created.

  **Request**

  Empty request body.

  **Response**

  | Field Name | Type   | Description |
  |-----------:|--------|-------------|
  | tags       | Array  | array of tag objects |
  tags array element
  | Field Name | Type   | Description |
  |-----------:|--------|-------------|
  | tag_id     | UUID   | tag id      |
  | tag        | String | tag name    |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No tag with tag_id as its id

</details>

### Create a tag

<details>
  <summary><b>POST /api/tags/</b></summary>

  Create a new tag.

  **Request**

  | Field Name | Type   | Required | Description |
  |-----------:|--------|:--------:|-------------|
  | tag        | String |    O     | tag name    |

  **Response**

  | Field Name | Type | Description |
  |-----------:|------|-------------|
  | tag_id     | UUID | tag id      |

  - 201 Created: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired

</details>

### Delete a tag

<details>
  <summary><b>DELETE /api/tags/{tag_id}/</b></summary>

  Delete a tag.

  **Request**

  Empty request body.

  **Response**

  Empty response body.

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No Tags such that tag's id == tag_id

</details>

### Rename a tag

<details>
  <summary><b>PUT /api/tags/{tag_id}/</b></summary>

  Change the name of a tag.

  **Request**

  | Field Name | Type   | Required | Description       |
  |-----------:|--------|:--------:|-------------------|
  | tag        | String |    O     | new name of the tag |

  **Response**

  | Field Name | Type | Description             |
  |-----------:|------|-------------------------|
  | tag_id     | UUID | tag_id of the new tag   |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No Tags such that tag's id == tag_id

</details>

### Retrieve tag detail

<details>
  <summary><b>GET /api/tags/{tag_id}/</b></summary>

  Get information about a tag.

  **Request**

  Empty request body.

  **Response**

  | Field Name | Type   | Description    |
  |-----------:|--------|----------------|
  | tag        | String | tag name       |
  | embedding  | Vector | tag embedding  |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No tag with tag_id as its id

</details>

## Search APIs

### Semantic Search with a Natural Language Query

<details>
  <summary><b>GET /api/search/semantic/</b></summary>

  Search photos using natural language query.

  **Request**

  | Field Name | Type   | Required | Description              |
  |-----------:|--------|:--------:|--------------------------|
  | query      | String |    O     | natural language query   |

  **Response**

  | Field Name    | Type    | Description                              |
  |--------------:|---------|------------------------------------------|
  | photos        | Array   | array of photo objects                   |

  photos array element
  | Field Name    | Type    | Description                              |
  |--------------:|---------|------------------------------------------|
  | photo_path_id | Integer | id for reconstructing MediaStore url     |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No tag with tag_id as its id

</details>

### Keyword-Based Search with a Query

<details>
  <summary><b>GET /api/search/keyword/</b></summary>

  Search photos using keyword query.

  **Request**

  | Field Name | Type   | Required | Description              |
  |-----------:|--------|:--------:|--------------------------|
  | query      | String |    O     | natural language query   |

  **Response**

  | Field Name    | Type    | Description                              |
  |--------------:|---------|------------------------------------------|
  | photos        | Array   | array of photo objects                   |

  photos array element
  | Field Name    | Type    | Description                              |
  |--------------:|---------|------------------------------------------|
  | photo_path_id | Integer | id for reconstructing MediaStore url     |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired
  - 404 Not Found: No tag with tag_id as its id

</details>

## Story APIs

### Get a Story Photo List

<details>
  <summary><b>GET /api/story/</b></summary>

  Get a list of photos and recommended tags for the story feature.

  **Request**

  Empty request body.

  **Response**

  | Field Name | Type    | Description           |
  |-----------:|---------|-----------------------|
  | recs       | Array   | array of rec objects  |

  recs array element
  | Field Name | Type    | Description           |
  |-----------:|---------|-----------------------|
  | tag_id1    | UUID    | the first tag id      |
  | tag_id2    | UUID    | the second tag id     |
  | photo_id   | Integer | photo id              |

  - 200 OK: Success
  - 400 Bad Request: Request form mismatch
  - 401 Unauthorized: The refresh token is expired

</details>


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
