# Document Revision History
| Date | Version | Details |
|------|---------|---------|
| 2025/10/05 | v1.0 | Initial Documentation |
| 2025/10/19 | v2.0 | Add user acceptance criteria, update wireframe |
| 2025/11/03 | v2.1 | Update Story UI Wireframe |

# Project Abstract

We live in an era where recent developments of smartphones make capturing countless moments effortless but finding them later increasingly difficult. Existing AI photo search tools provide simple filters such as date, location, or object recognition but often fail when users search with personalized contextual queries like “escape room photos.” To bridge this gap, we propose MomenTag, an intelligent photo search system that combines natural language processing with personalized tag-based learning. Users can attach tags to selected photos, and the system leverages these examples to recognize and group similar images, effectively adapting to each individual’s unique contexts. This tag-driven few-shot learning enables the AI to continuously improve, while natural language queries provide an intuitive way to retrieve memories such as “trip with friends” or “birthday dinner.” To reduce the effort of manual labeling, the system also suggests relevant tags, helping users organize collections more efficiently. By combining computer vision, NLP, and personalized recommendations, our application goes beyond a simple image recognition to deliver context-aware photo retrieval that fits personal needs. 

# Customer

In general, the target customer of MomenTag includes people who take a lot of photos and want an easier way to organize them or find specific moments. More specifically, we target frequent camera users who wants to organize their photos in a more personalized way and search more efficiently.

# Competitive Landscape

| Criteria | Google Photo | Samsung Gallery | PicFind | Ours(MomenTag) |
|-|-|-|-|-|
| Metadata Filters | ⚠️ | ✅ | ❌ | ✅ | 
| Photo Tagging | ⚠️ | ✅ | ❌ | ✅ |
| Natural Language Search | ⚠️ | ✅ | ✅ | ✅ |
| Tag Recommendation | ❌ | ✅ | ❌ | ✅ |
| Few-shot Personalization | ❌ | ❌ | ❌ | ✅ |

- Google photo provides basic metadata filtering, photo tagging via short description, and natural language search on images. However, its date filter only work on explicit form (e.g., Sep-2024), and its search terms tend to be too broad.
- Samsung gallery supports numerous features, including natural language search and automatic tag recommendations. However, it suggests the most recently used tags rather than the most contextually appropriate ones, meaning it falls short on few-shot personalization.
- PicFind offers local image search using on-device AI. Nevetheless, it lacks metadata filter or tagging features, which means it fulfills only one criterion of our research.

# Functional Requirements

## User Stories

### Authentication

- User story

  **As a** first-time user,<br>
  **I can** sign up and sign in using username and password,<br>
  **so that** I can use MomenTag's features.

- User acceptance criteria

  **Given** MomenTag's sign up screen,<br>
  **when** the user touches "sign up" with valid username, email and password,<br>
  **then** new account is registered and the user is signed in with the account.<br>

### Image upload

- User story

  **As an** authorized user,<br>
  **I can** upload my images to the service,<br>
  **so that** I can search uploaded images later.

- User acceptance criteria

  **Given** pop-up for image permission request,<br>
  **when** the user selects images to allow access,<br>
  **then** selected images are uploaded, and appear on later search.

### Natural language photo search

- User story

  **As an** user with a large photo collection,<br>
  **I can** search photos using natural language,<br>
  **so that** I can quickly find the images I want.

- User acceptance criteria

  **Given** search bar for text query,<br>
  **when** the user enters natural language query and touches "search" button,<br>
  **then** uploaded images are shown, in decreasing order of relevance.

### Personalized tags

- User story

  **As an** user enjoying room escape,<br>
  **I can** mark my photos taken after each room escape with tag "room escape",<br>
  **so that** I can group my photos, and search later with "room escape".

- User acceptance criteria

  **Given** a detailed screen of an image,<br>
  **when** I touch "+" on tag and enter personal keyword,<br>
  **then** I can add tag to the image, and the image can be searched using the tag.

### Tag recommendation

- User story

  **As an** user enjoying room escape,<br>
  **I can** accept automatically generated tag "room escape" for my new escape room photos,<br>
  **so that** I can add tag to images effortlessly.

- User acceptance criteria

  **Given** a detailed screen of an image,<br>
  **when** I touch "+" on recommended tag,<br>
  **then** the tag is added to the image.

### Image recommendation

- User story

  **As an** user who wants to add new tag for selected images,<br>
  **I can** also select recommended images which are similar to images already selected,<br>
  **so that** I can add tag to similar images easily.

- User acceptance criteria

  **Given** a screen of adding new tag,<br>
  **when** I touch one of the recommended images,<br>
  **then** I can add such image to selection.

### Story feature

- User story

  **As a** photo-heavy user,<br>
  **I can** skim through recommended images,<br>
  **so that** I can find forgotten photos and add tags to them.

- User acceptance criteria

  **Given** a recommended photo and two tags,<br>
  **when** the user swipe the photo to either left or right,<br>
  **then** the tag on such side is added to the photo.

# Non-functional Requirements
- Response Latency: Natural language search queries and tag recommendations should be done in at most few seconds.
- Scalability: MomenTag can handle at least 50K photos per user.

# User Interface Requirements
## Initial settings
<img width="800" height="auto" alt="initial-settings" src="https://github.com/user-attachments/assets/402be00f-dc65-4a4f-a518-a0d66d13b818" />

Users can sign up to service with username, email, and password. Signing in requires username and password, and users should allow permission to access images in their devices.

## Main Page and Search
<img width="1200" height="auto" alt="search-wireframe" src="https://github.com/user-attachments/assets/9127c86d-63f9-471e-b459-f4050802b17e" />

Users can check their images grouped by tags on home screen. They can search uploaded images with natural language query.

## Pic Detail Pages
<img width="1000" height="auto" alt="pic-detail-wireframe" src="https://github.com/user-attachments/assets/1b336b18-5b4b-4f1a-a971-8b7bd21ae9e6" />

By touching each image on search result or album, users can view detail of selected image. Tags added to the image appears on the bottom of the image, and tag recommendations are shown with slightly transparent color. By long-pressing a tag, users can delete a tag from the image. Swiping up shows metadata of the image, and swiping left and right moves to the previous/next image. Users can accept tag recommendations, i.e., adding auto-generated tags to image, by touching them.

## Tag Album
<img width="576" height="auto" alt="tag-wireframe" src="https://github.com/user-attachments/assets/1a22cb16-85ac-4a41-8c62-02499937f59b" />

Users can view their images grouped by tags in tag album screen.

## Creating new tag
<img width="576" height="auto" alt="add-tag-wireframe" src="https://github.com/user-attachments/assets/bd29b06f-73aa-4155-a2c1-c7c7337119c6" />

When creating a new tag, users can select photos to add new tag. MomenTag also recommends images similar with selected photos.

## Story feature
<img width="340" height="auto" alt="image" src="https://github.com/user-attachments/assets/0a6769f1-8f5d-450a-ae57-4c3a669fa747" />  

MomenTag's Story feature lets you easily organize your forgotten memories. You can scroll down to conveniently select recommended tags, or create and add your own custom tags by tapping the '+' button. This feature helps you find and manage your old photos effortlessly