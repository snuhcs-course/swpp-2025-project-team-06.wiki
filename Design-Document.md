# Document Revision History
| Date | Version | Details |
|-|-|-|
| 2025/10/05 | v1.0 | Initial Documentation |
| 2025/10/10 | v1.1 | Update API Specification |
| 2025/10/14 | v1.2 | Remove API Specification |
| 2025/10/19 | v2.0 | Separate PoC page, update diagrams |
| 2025/10/19 | v3.0 | Update testing plan & diagrams |
| 2025/11/02 | v4.0 | Update diagrams |
| 2025/11/02 | v4.1 | Add search & recommendation algorithm |
| 2025/11/16 | v5.0 | Update front diagram, testing result |
# System Design

## System Architecture
<img width="1258" height="auto" alt="system-architecture" src="https://github.com/user-attachments/assets/557235ca-ee5a-485a-9037-8ba711b4422e" />

The figure above illustrates overall architecture of MomenTag. MomenTag consists of 3 layers; android frontend, DRF backend and cloud-based resources.

The frontend, built with Android and jetpack compose communicates with the backend using Retrofit as HTTP client, to handle user interactions such as uploading photos, tagging images, and retrieving semantic search results.

On the backend, the application runs on containerized environment within Google Cloud Platform compute engine, using the Django REST Framework to process client requests, manage user data, and coordinate external services. When a text query or an image is uploaded, the backend utilizes a Vision Transformer model from HuggingFace for generating an embedding vector. Work distribution is performed using Celery as task queue, with redis container as broker. 

MomenTag uses two kinds of database. Image embeddings and their metadata are saved on Qdrant, a vector database optimized for similarity search, enabling fast and accurate retrieval of contextually related images. Meanwhile, user profiles, authentication data, and metadata are maintained in Cloud SQL, ensuring reliability and scalability. This modular architecture allows efficient communication between components and supports both high-performance vector search and flexible backend management for future expansion.

## Class Diagrams and Data Models

### Android Class Diagram

<img width="auto" height="auto" alt="Untitled diagram-2025-11-16-100642" src="https://github.com/user-attachments/assets/068bd49d-269a-465a-a88a-dbb61fff66c5" />

This is a class diagram of an Android application designed based on the MVVM (Model–View–ViewModel) architecture. It is structured as follows:

- **View**
  - **MainActivity**: Serves as the app’s entry point and sets up the navigation host.
  - **Navigation** (AppNavigation): A composable that manages navigation between screens using the Navigation component and `NavHostController`.
  - **Screens** (`HomeScreen`, `LoginScreen`, `RegisterScreen`, `AlbumScreen`, `LocalGalleryScreen`, `LocalAlbumScreen`, `ImageDetailScreen`, `SearchResultScreen`, `AddTagScreen`, `SelectImageScreen`, `StoryScreen`, `MyTagsScreen`):  
    Composable functions that build each UI screen.  
    Each screen observes one or more `ViewModel`s and updates its UI reactively based on the corresponding UI state.

- **ViewModel**
  - **AuthViewModel**: Manages authentication-related state (login, register, token refresh, logout) using `TokenRepository`.
  - **HomeViewModel**: Manages the home screen state including home tags, grouped photos, all photos, selection mode, pagination, and tag deletion.
  - **PhotoViewModel**: Manages photo upload logic by coordinating between `LocalRepository` and `RemoteRepository`.
  - **AlbumViewModel**: Manages photos filtered by a specific tag (tag album view).
  - **LocalViewModel**: Manages local device data such as original user images, albums, and photo selection inside a local album via `LocalRepository` and `ImageBrowserRepository`.
  - **SearchViewModel**: Manages semantic search results, tag loading, search history, and photo selection for search results using `SearchRepository` and other repositories.
  - **ImageDetailViewModel**: Manages detailed information of a single image and its browsing context (`ImageContext`) via `ImageBrowserRepository`.
  - **AddTagViewModel**: Manages tag creation (with recommendations) and the mapping between a tag and selected photos, including validation and save state.
  - **SelectImageViewModel**: Manages selecting photos for a tag, loading all photos, pagination, and recommended photos for a given tag.
  - **StoryViewModel**: Manages the “story” (moment) feature, including loading stories by tag and handling user interactions such as custom tag.
  - **MyTagsViewModel**: Manages the user’s tag list screen, including edit mode, bulk selection, sorting, tag actions (rename, delete), and associated photo selection.

- **Model**
  - **Repository Layer** (`RemoteRepository`, `LocalRepository`, `TokenRepository`, `SearchRepository`, `RecommendRepository`, `PhotoSelectionRepository`, `ImageBrowserRepository`):  
    Abstracts data sources (remote API, local storage, in-memory selection) and exposes high-level operations to the ViewModels. This separates data access logic from UI logic.
  - **Data Source / Network Layer**
    - **ApiService**: Retrofit interface that defines HTTP endpoints such as fetching tags, photos by tag, semantic search, uploading photos, authentication, recommendations, and stories.
    - **RetrofitInstance**: Provides a configured `ApiService` instance, wiring in `AuthInterceptor` and `TokenAuthenticator`.
    - **AuthInterceptor** & **TokenAuthenticator**: Handle attaching access tokens to requests and refreshing tokens when needed using `SessionStore`.
  - **Session / Persistence**
    - **SessionStore** (interface) & **SessionManager** (implementation): Manage access and refresh tokens using `DataStore`, providing a reactive token store for the rest of the app.
  - **Data Classes** (`Tag`, `Photo`, `Album`, `PhotoMeta`, `ImageContext`, `StoryModel`, etc.):  
    Represent the core domain and network data models used throughout the View and ViewModel layers.

### Backend Class Diagram

<img width="335" height="658" alt="backend_models" src="https://github.com/user-attachments/assets/bb4d882b-826f-4c07-a2f5-d3c7db97c10a" />

<img width="729" height="589" alt="backend_api_1" src="https://github.com/user-attachments/assets/309e9260-88c1-42e6-afe7-626a8c98cba1" />

<img width="946" height="149" alt="backend_api_2" src="https://github.com/user-attachments/assets/6ab219c4-58b9-4d89-81e0-a15d9824179e" />


The diagrams above represent the models and APIs of the gallery and search apps, which serve as the core components of the backend.
The backend consists of the User, Tags, Captions, RepVec, and Photos databases, along with Photo_Tag and Photo_Caption tables that connect these entities.

The backend is organized into two main applications:

the gallery app, which provides methods to add, delete, and modify data used for searching, and

the search app, which handles the actual search functionality.

The search app supports personalized tag-based search, understanding the semantic meaning of the user-created tags and using them to perform image searches tailored to each user.

The gallery app allows users to upload their photos, thereby adding them to the searchable dataset, or remove photos from search results.
Users can also add or remove tags associated with each photo.

When a user uploads a photo, the system generates a caption for it using an LLM, storing descriptive information that helps analyze the photo’s content.

To enhance user convenience, the system can recommend tag names for photos or suggest relevant photos for existing tags.

Finally, to support efficient search, the backend processes tag and caption data to create, update, or delete auxiliary structures such as graphs and representative vectors—the latter serving as embedding vectors that represent each tag.

### ER Diagram

<img width="938" height="805" alt="erd" src="https://github.com/user-attachments/assets/d89d62ce-3481-41b5-a21b-8970383623df" />

MomenTag stores the User, Tags, Photo_Tag, Captions, and Photo_Caption tables in MySQL as an RDB, while the Photos and RepVec collections are stored in Qdrant DB.

The User table contains the information (username, password, and email) for each user. id is the primary key.
The Tags table stores semantic labels, enabling flexible search and association with photos.
The Photo_Tag table serves as a junction entity, allowing many-to-many relationships between photos and tags, which captures the rich, dynamic connections between visual content and its conceptual meanings.
The Captions table stores captions for photos, which are generated by an LLM and split word by word.
The Photo_Caption table serves as a junction entity, allowing many-to-many relationships between photos and tags, which captures the rich, dynamic connections between visual content and its conceptual meanings.

Additionally, metadata related to each image is stored in the vector DB along with the image's embedding. photo_id is the primary key, and id is a foreign key that indicates who posted the photo. photo_path_id is the photo ID for using the MediaStore URL, which allows for the reconstruction of the URL to access and load the photo via the MediaStore API. The embedding field stores the photo’s semantic representation vector, while created_at, location_lat, and location_lng are metadata for the photo.

Finally, the RepVec collection stores representative vectors for each tag. For each tag, representative vectors are calculated based on the average value of vectors within $k$ groups generated through K-means clustering. Furthermore, representative vectors are also generated for outliers (특이값) if they exist.

Since two different databases are used, MomenTag has to take extra care for maintaining data integrity. However, by combining vector DB and traditional RDB, MomenTag achieves the best of both worlds: efficient semantic retrieval through vector similarity search and reliable relational integrity for user and metadata management.

# Testing Plan

## Unit Testing & Integration Testing

### Method
- Who
  - Tests for the existing code are conducted by one coder
  - Tests for future code will be conducted by each coder
- When
  - At every PR

### Android Frontend
- Unit Test: JUnit
- Integration Test: JUnit + Compose UI Test
- Architecture: MVVM 
  - Model: test coverage for all business logic 
  - View: test coverage for all UI behavior
  - ViewModel: test coverage for state and data handling 

The Android application follows the MVVM architecture. Therefore the logic is concentrated in the Repository and ViewModel layers.
For unit testing, we employ JUnit to validate core logic and synchronization between the local and remote repositories. Mock objects and MockWebServer are used for simulating network responses without depending on actual backend communication.

Since we use Jetpack Compose in our project, and composable functions are declarative without business logic, they are not a direct subject of unit test. Instead, integration tests using JUnit and Compose UI Test are performed to ensure that user interactions trigger the expected ViewModel updates and UI state changes correctly. The Compose UI Test enables simulation of user activities such as pressing the button and navigating through pages.

- Results
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/b8820fa8-e0eb-41ea-bb0f-75ec3c46d15d" />


### Backend
- Unit Test: unittest + DRF APITestCase
- Integration Test: DRF APIClient

For backend testing, we use Python’s unittest framework and Django REST Framework’s APITestCase to perform unit tests on models, serializers, and views. For integration test, we use the DRF APIClient to simulate API requests and responses. These tests simulates interactions between models, serializers, and views. 

By combining these tests, we ensure data consistency between our relational database and Qdrant, and verify that both systems work properly under realistic client actions. 

- Results
<img width="1200" height="auto" alt="image" src="https://github.com/user-attachments/assets/7801f21c-be54-41ba-96f1-33c6b2ed80c5" />

## Search & Recommendation Algorithms

### Preprocessing

<img width="497" height="421" alt="ReadyForSearch" src="https://github.com/user-attachments/assets/a2d52570-bb11-421c-b7d9-7bfb804253e8" />

To improve upload speed, the original photo's file size is reduced before uploading. Uploaded photos are embedded into vectors using an embedding model. After an initial, one-time scan for similar photos, any duplicate photos are removed, leaving only a single copy. Additionally, when a user adds a tag to a photo while using the app, this tag data is also stored. A caption is generated for each photo once at the time of upload, utilizing an LLM.

### Search Algorithms

<img width="567" height="317" alt="SearchWithTag" src="https://github.com/user-attachments/assets/89c41acc-94c3-46e3-8bc0-ec52b026b2cb" />

After distinguishing between tags and natural language within the user's input sentence, the RWR (Random Walk with Restart) algorithm is utilized, leveraging the embedded vectors, captions, and tag data.

Each weight is generated based on the Adamic/Adar index, reflecting factors such as the relationship with tags and vector similarity. This process is then used to conduct the photo search.

### Recommendation Algorithms

<img width="488" height="157" alt="ImageRecommendation" src="https://github.com/user-attachments/assets/35392b1a-78a1-4120-901d-fd26c2e54964" />

Image recommendations for an image set are calculated using the RWR (Random Walk with Restart) algorithm, which leverages the embedded vectors, captions, and tag data.

<img width="477" height="160" alt="TagRecommendation" src="https://github.com/user-attachments/assets/a6b9342d-d1bf-485b-af01-b2a59783f8d2" />

Tag recommendations for an image are calculated using representative vectors.

## Acceptance Testing

These are the five user stories for user acceptance testing. 

### Natural language photo search

**As an** user with a large photo collection,<br>
**I can** search photos using natural language,<br>
**so that** I can quickly find the images I want.

### Personalized tag aware natural language photo search

**As a** user who has photos with personalized tags,<br>
**I can** search photos based on my personalized tags,<br>
**so that** I can easily perform searches related to my personalized tags.

### Photo recommendation

**As an** user who wants to add tags to my photos,<br>
**I can** receive recommendations of similar images even if I tag only a few photos,<br>
**so that** I can easily make tags with many related photos.

### Tag recommendation

**As an** user enjoying room escape,<br>
**I can** accept automatically generated tag "room escape" for my new escape room photos,<br>
**so that** I can add tag to images effortlessly.

### Story feature

**As a** photo-heavy user,<br>
**I can** skim through recommended images,<br>
**so that** I can find forgotten photos and add tags to them.