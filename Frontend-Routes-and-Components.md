### `/`
+ `SearchForm` - user can enter city location 
+ `ListIndex` - users can see list of created lists
  + `ListIndexItem` - when selecting and expanding a list, users can see contents of list

### `/login`
+ `SessionForm` - log in form

### `/signup`
+ `SessionForm` - sign up form 

### `/lists` - (may be redundant because already on `/`?)
+ `ListIndex` - users can see list of created lists
  + `ListIndexItem` - when selecting and expanding a list, users can see contents of list (`/lists/:id`)

### `/lists/:id` or `/lists/:listName`
+ `ListItemIndex` - displaying all list items (business)
  + `BusinessItem` - ListItemIndex contains a BusinessItem (links to business page)
    + `RatingForm` or `RatingShow` dependent on rated attribute value (each business item contains either a rating form or show)

### `/lists/new`
+ `ListForm` - users can create a new list (enter a title for a list)

### `/lists/:listId/edit`
+ `ListForm` - users can remove items from a list

### `/coffeeShop/:businessId`
+ `BusinessShow`- users can see information about a business
