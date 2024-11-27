## "What" Docs
This page documents all the new functionality in this iteration of PopcornPicks.

## Backend
All Existing backend function documentation can be found [here](https://github.com/tanmaypardeshi/CSC-510-Project3-PopcornPicks/wiki/Backend).
New backend features are documented below:

### [recommend_for_new_user(user_rating, selected_genre, selected_year)](https://github.com/ncsuswe24/CSC-510-Project2-PopcornPicks/blob/dev/app/src/item_based.py#L28)
Generates a list of recommended movie titles for a new user based on their movie selections and filter options.
This method makes use of pre-computed, static movie embeddings, which is stored here, to make movie suggestions. It computes the average of the user selected movies' embeddings, which are weighted by their user ratings, and then compares this to every other vector in the store using a cosine similarity test to return the top 9 most similar matches. These matches are also filtered by genre/year as specified.


## Frontend
All Existing frontend function documentation can be found [here](https://github.com/tanmaypardeshi/CSC-510-Project3-PopcornPicks/wiki/Frontend).
New frontend features are documented below:

