# Document Revision History
| Date | Version | Details |
|------|---------|---------|
| 2025/10/05 | v1.0 | Initial Documentation |
| 2025/10/19 | v1.1 | Add user acceptance criteria |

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
- Response Latency: Natural language search queries and tag recommendations should be done in a reasonably short time.
- Scalability: MomenTag can handle at least 50K photos.

# User Interface Requirements
## From Initial Setting to The Main Page
<img style="width:500px; height:auto;" alt="image" src="https://github.com/user-attachments/assets/29d06afd-fa01-4820-a234-23c6c029d37e" />

This is the flow from the login/register step to initial setting and main page. After registering, the user is required to allow the app to access the storage. After the permission grant step is done, the app is navigated into the main page. 

## Main Page and Search
<img style="width:500px; height:auto;" alt="image" src="https://github.com/user-attachments/assets/6dcbe55b-1f70-4bfb-99a8-3dc68c041683" />

After the user goes into the main page, he can see tag albums and a search bar. The tag albums are albums of the photos that has the tag. From the search bar, we support not only both classical search with metadata and tag, but also semantic search.

## Pic Detail Pages
<img style="width:250px; height:auto;" alt="image" src="https://github.com/user-attachments/assets/95199363-6421-46bf-88d7-7f408b5d02d9" />

These are the page to view a photo in more detail. Dark gray button represents current hashtags, and light gray button represents our models recommendation to the possible tags. User can get more recommendation by pressing + button. The user can add the tag by pressing a light gray hashtag button. Deleting the current tags can be done by long-pressing a dark gray hashtag button and pressing x. 

## Tag Album
<img sytle="width:300px; height:auto;" alt="image" src="https://github.com/user-attachments/assets/cab0b65d-708b-4e78-9130-06c80ab00cdc" />

This is the tag album, where photos categorized with the tag is clustered.

## Story Pages
<img style="width:300px; height:auto;" alt="image" src="https://github.com/user-attachments/assets/3a3f1b6b-9ccf-4236-aca9-f15e3cebd800" />

These are the story pages, our main unique feature compared to other photo apps. The story page can be reached by sliding the screen sideways from the main page. The story page helps reduce the user’s effort in tagging.
