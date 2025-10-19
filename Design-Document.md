# Document Revision History
| Date | Version | Details |
|-|-|-|
| 2025/10/05 | v1.0 | Initial Documentation |
| 2025/10/10 | v1.1 | Update API Specification |
| 2025/10/14 | v1.2 | Remove API Specification |
| 2025/10/19 | v2.0 | Separate PoC page, update diagrams |
# System Design

## System Architecture
<img width="1258" height="auto" alt="system-architecture" src="https://github.com/user-attachments/assets/557235ca-ee5a-485a-9037-8ba711b4422e" />

The figure above illustrates overall architecture of MomenTag. MomenTag consists of 3 layers; android frontend, DRF backend and cloud-based resources.

The frontend, built with Android and jetpack compose communicates with the backend using Retrofit as HTTP client, to handle user interactions such as uploading photos, tagging images, and retrieving semantic search results.

On the backend, the application runs on containerized environment within Google Cloud Platform compute engine, using the Django REST Framework to process client requests, manage user data, and coordinate external services. When a text query or an image is uploaded, the backend utilizes a Vision Transformer model from HuggingFace for generating an embedding vector. Work distribution is performed using Celery as task queue, with redis container as broker. 

MomenTag uses two kinds of database. Image embeddings and their metadata are saved on Qdrant, a vector database optimized for similarity search, enabling fast and accurate retrieval of contextually related images. Meanwhile, user profiles, authentication data, and metadata are maintained in Cloud SQL, ensuring reliability and scalability. This modular architecture allows efficient communication between components and supports both high-performance vector search and flexible backend management for future expansion.

## Class Diagrams and Data Models

### Android Class Diagram
<img width="1160" height="auto" alt="frontend-class-diagram" src="https://github.com/user-attachments/assets/a19b3b93-8579-4fe6-999f-a611cb914c41" />

This is a class diagram of an Android application designed based on the MVVM (Model-View-ViewModel) architecture. It is structured as follows:

- View
  - MainActivity: App's entry point
  - AppNavigation: Manages navigation between screens using navigation component
  - Screens (HomeScreen, SearchResultScreen, etc.): Composable functions that compose each UI screen. These screens are updated based on ui state changes

- ViewModel
  - LocalViewModel: Manages local data; original user images
  - AuthViewModel: Manages authentication state
  - SearchViewModel: Manages search results
  - ServerViewModel: Manages tag related data
  - ImageDetailViewModel: Manages detailed info of images
  - PhotoViewModel: Manages photos to upload

- Model
  - Repository (LocalRepository, SearchRepository, etc.): Abstracts the data source and separates it from the ViewModel
  - Data Source: Implements APIService using Retrofit as HTTP client and communicates with the backend
  - Data Class (Tag, Photo, etc.): Representation of data

### Backend Class Diagram
<img width="800" height="auto" alt="backend-class-diagram-rdb" src="https://github.com/user-attachments/assets/d974a2ad-ba4a-4a17-9a7b-b04bb3f47784" />

The core components are the User and Tags classes. User class manages user accounts and authentication. Tags class allows users to create personalized tags, which also have their own embedding vector for similarity comparisons. A many-to-many relationship between photos and tags is established through the Photo_Tag join table, allowing a single photo to have multiple tags and a single tag to be applied to many photos. This structure supports key functionalities like searching photos via tags, adding or changing a photo's tags, and generating recommendations within the MomenTag application.

### ER Diagram

<img width="776" height="412" alt="erd-rdb" src="https://github.com/user-attachments/assets/2a88746d-4885-4c52-a216-9e00a6d43693" />

MomenTag stores User, Tags, and Photo_Tag tables in RDB.

- User table contains the information (username, password, and email) for each user. id is the primary key.
- Tags table stores semantic labels and their corresponding embeddings, enabling flexible search and association with photos. 
- Photo_Tag table serves as a junction entity, allowing many-to-many relationships between photos and tags, which captures the rich, dynamic connections between visual content and its conceptual meanings.

<img width="382" height="auto" alt="erd-qdrant" src="https://github.com/user-attachments/assets/29895517-f9d7-496b-bbdc-2681bb7c9f84" />

Also, metadata related to each images are stored in vector DB, with embedding of the image. photo_id is the primary key, and id is a foreign key that indicates who posted the photo. photo_path_id is the photo id for using MediaStore url, so we can reconstruct the url to access via MediaStore api to load the photo. embedding field stores the photo’s semantic representation vector, created_at, location_lat, location_lng is metadata of the photo. 

Since two different databases are used, MomenTag has to take extra care for maintaining data integrity. However, by combining vector DB and traditional RDB, MomenTag achieves the best of both worlds: efficient semantic retrieval through vector similarity search and reliable relational integrity for user and metadata management.

# Testing Plan

## Unit Testing & Integration Testing

### Android Frontend
- Unit Test: JUnit
- Integration Test: JUnit + Compose UI Test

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

### Authentication

**As a** first-time user,<br>
**I can** sign up and sign in using username and password,<br>
**so that** I can use MomenTag's features.

### Image upload

**As an** authorized user,<br>
**I can** upload my images to the service,<br>
**so that** I can search uploaded images later.

### Natural language photo search

**As an** user with a large photo collection,<br>
**I can** search photos using natural language,<br>
**so that** I can quickly find the images I want.

### Tag recommendation

**As an** user enjoying room escape,<br>
**I can** accept automatically generated tag "room escape" for my new escape room photos,<br>
**so that** I can add tag to images effortlessly.

### Story feature

**As a** photo-heavy user,<br>
**I can** skim through recommended images,<br>
**so that** I can find forgotten photos and add tags to them.