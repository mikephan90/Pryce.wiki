## Lists
* Make list items actionable (at least delete)
* Styles for UserLists, especially New List form
* Styles for List Item table
* Added items need to conform to columns in List Item table
* Ability to delete list(s) as well as editting.
* Duplicating this list I believe is a requirement
  * Could this be achieved by selecting a list and having a function that 'copies' that listid as a new list? add -Copy to the end of duplicate?

##  Items
* "New Item" & "New Price" form validation (avoid crash on no store selected)
* ItemInfo page has no details of newly scanned/added item
  * KP - currently it should sort the newest price at the top of the list - it needs to be formatted with a table
* ItemInfo page has no store selector
  * KP - I'm not fully understanding this - Are you saying we should have a drop down for a nearby store locator to select to see if that item is at that location?
* ItemInfo page should be styled to look more like the proposal in the wireflow.
* Adding items from search list. I think we could have a button to quickly add to list (like a shopping cart)
* Scenario should be:
  * Search -> Select Item -> ItemInfo. From here it should open the 'Reviews' screen that I had forgotten

##  Search
* Function crashes as it currently requires list_id. (Edit: looks fixed)
* Should use a table like the list details to display 'Item name' - 'Lowest Price' - 'Store Name'

## Shopping Experience Ratings/Comments in Recommendations
* Shopping experience ratings should be shown alongside "recommendations". (This is a requirement.)
  * The Ratings screen appears after adding a price, and successfully takes in comments & ratings from a user.
  * These ratings need to be displayed somewhere.  The /stores/[store_id]/comments route has been updated to include the "avg_rating" for a store alongside an array of "comments".    
  * We could meet this requirement by showing the average rating next to the store name on any price list in the application (for instance, ItemInfo page)
  * Can be represented as star icons like on the Rating screen, or could just be represented as a number (e.g. "3.5/5")
  * Clicking on a rating should bring up the list of comments for that store.
  * Maybe this means making Store.js--a simple profile page for each store?