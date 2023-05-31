BeanBunny is a coffee shop finder and tracking application inspired by the Beli app and Yelp. Users entering a location in the search bar will result in rendering a list of local coffee shops as well as a Google Maps display with markers attached to each business. Users can click the one of the list items to view the business page. Users are able to save a business to a list from the business show page. Users are also able to create ratings for a business. Ratings include a rating from 1-5, an optional comment, an input text for favorite orders, and allows for image uploading. All of the users ratings for a business is averaged and then updated and displayed in the business page. The business page will also contain a rating fetched from Yelp to compare Bean Bunny user's ratings versus Yelp ratings.

### 1. Hosting

### 2. User Authentication
* Users are able to sign up, sign in, and sign out.
* Users can choose to login as a demo user to explore the app.

### 3. Search location
* Users are able to enter a city location to search for coffee shops found in that city.
* The map will display pinpoints to coffee shops with their overall rating.
* Users can click/tap the pinpoint to expand information about that business.

### 4. Collections
* Collections or lists are automatically generated upon users clicking the "save" button in a business show page. Each collection's title corresponds to the business's city location. Therefore, all businesses are saved and organized by city.
* Users are able to add/remove coffee shops into/from these collections

### 5. Review/Ratings (CRUD)
* Users can create reviews/ratings for a business - rating out of 5, notes, favorite orders, and image upload
* Businesses a user has reviewed will be added to a Hopped (has-visited) list 

### 6. Business Page
* From this page, a user is able to see a scores panel, which includes the average bean rating (calculated based on ratings for the business from the database), the yelp rating (fetched from yelp), and their own rating for the business.
* Will include: business name, images from BeanBunny users, yelp/google rating + Bean rating (average rating for a business based on BeanBunny user ratings on the app), address, business hours, button to rate and add to a list.
* Contains a recommendations panel with links to other coffee shops within the city location.

### 7. Production README
