## `users`
+ `POST /api/users` - sign up

## `session`
+ `GET /api/session` - retrieve session info 
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

## `lists`
+ `POST /api/lists` - create a list (title: city location)
+ `GET /api/lists` - returns all lists for current user
+ `GET /api/lists/:id` - returns specified list
+ `GET /api/lists/title/:title` - fetches list by title
+ `DELETE /api/lists/:id` - remove a list 

## `list_items`
+ `GET /api/list_items` - returns all list items for a specific list (sorted by rated (not unrated) then highest rating to lowest rating)
+ `POST /api/list_items` - add a list item (business page) onto a list
+ `DELETE /api/list_items/:id` - remove list item from a list
> Note: would like to add filter system so user can choose to view rated/unrated businesses they have saved in a list

## `ratings`
+ `GET /api/ratings` - returns all ratings
+ `POST /api/ratings` - create a rating for a business page (out of 5, optional comment)
+ `DELETE /api/ratings/:id` - remove a rating for a business page
+ `PATCH /api/ratings/:id` - edit a rating

## `businesses`
+ `GET /api/businesses` - returns all businesses for given location
+ `GET /api/businesses/:id` - returns a business page to user
+ `POST /api/businesses` - creates a business page (automated)
> Note: would like to use yelp api to pull business info based on two queries: location and keyword "coffee shop" (https://docs.developer.yelp.com/docs/fusion-intro)

## `searches`
+ `POST /api/searches` - if city location exists in database, redirect to business index action. If does not exist, make API call to yelp to pull 20 businesses with the query params. For each business, create new business object and persist into database.
+ `GET /api/searches/recs/:business_yelp_id` - returns 3 random coffee shop recommendations based on the current business show page information