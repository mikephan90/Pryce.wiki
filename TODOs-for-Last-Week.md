## Lists
* Make list items actionable (at least delete)
* Styles for UserLists, especially New List form
* Styles for List Item table
* Added items need to conform to columns in List Item table

##  Items
* "New Item" & "New Price" form validation (avoid crash on no store selected)
* ItemInfo page has no details of newly scanned/added item
* ItemInfo page has no store selector
* ItemInfo page should be styled to look more like the proposal in the wireflow.

## Shopping Experience Ratings/Comments in Recommendations
* Shopping experience ratings should be shown alongside "recommendations". (This is a requirement.)
  * The Ratings screen appears after adding a price, and successfully takes in comments & ratings from a user.
  * These ratings need to be displayed somewhere.  The /stores/[store_id]/comments route has been updated to include the "avg_rating" for a store alongside an array of "comments".    
  * We could meet this requirement by showing the average rating next to the store name on any price list in the application (for instance, ItemInfo page)
  * Can be represented as star icons like on the Rating screen, or could just be represented as a number (e.g. "3.5/5")
  * Clicking on a rating should bring up the list of comments for that store.
  * Maybe this means making Store.js--a simple profile page for each store?