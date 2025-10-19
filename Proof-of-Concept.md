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