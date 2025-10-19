# Document Revision History
| Date | Version | Details |
|-|-|-|
| 2025/10/05 | v1.0 | Initial Documentation |
| 2025/10/10 | v1.1 | Update API Specification |
| 2025/10/14 | v1.2 | Remove API Specification |
| 2025/10/19 | v1.3 | Separate PoC page |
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