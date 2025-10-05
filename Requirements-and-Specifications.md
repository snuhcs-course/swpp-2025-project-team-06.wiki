# Document Revision History
| Date | Version | Details |
|------|---------|---------|
| 2025/10/05 | v1.0 | Initial Documentation |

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

| Index | Key functionality | User Story | User Acceptance Criteria |
|-|-|-|-|
| **#1** | Natural language photo search | **As a** user with a large photo collection,<br> **I can** search photos using natural language,<br> **so that** I can quickly find the images I want. | **Scenario:**<br>  **Given** ,<br> **when** ,<br> **then** . |
| **#2** | Personalized tags | **As a** user who struggles with ambiguous categories,<br> **I can** search by personalized tags,<br> **so that** I can easily locate and group photos that match my interests (e.g., escape room photos). | **Scenario:**<br>  **Given** ,<br> **when** ,<br> **then** . |
| **#3** | Find similar photos effectively | **As a** user managing many photos,<br> **I can** filter by mood or theme tags,<br> **so that** I can select photos that fit a desired aesthetic for Instagram or product pages efficiently. | **Scenario:**<br>  **Given** ,<br> **when** ,<br> **then** . |
| **#4** | Tag recommendations  | **As a** user who wants better photo organization,<br> **I can** automatically generate tags and approve them via a story feature,<br> **so that** my photos are effectively categorized without manual effort. | **Scenario:**<br>  **Given** ,<br> **when** ,<br> **then** . |
| **#5** | Incomplete memory-based photo search | **As a** user with incomplete memories of a specific event,<br> **I can** search for photos related to that event,<br> **so that** I can find images even if I don’t remember all the details. | **Scenario:**<br>  **Given** ,<br> **when** ,<br> **then** . |

# Non-functional Requirements
- Response Latency: Natural language search queries and tag recommendations should be done in a reasonably short time.
- Scalability: MomenTag can handle many photos.
- Security: Customer's plain photo data should not be directly uploaded to remote servers.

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
