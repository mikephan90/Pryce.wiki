# Issues
* ~~Register form broken (password field masking and validation)~~
* ~~ItemInfo is stale after first item added; screen doesn't unmount--consider clearing state in focus listener?~~
* In Register form, default value still present after user enters name in field
* ~~ItemInfo shows "undefined - undefined" after scanning and rating new item~~ 
* login form moving _after_ user press
* need to warn on adding duplicate to list (ideally show quantity on list and ask to increment)
* search does not show results

# Requirements
## Granular Requirements:
* App or responsive website (run on mobile and tablet and preferably desktop too)
* User accounts and authentication
* The store is known from GPS and reverse-geocode.
* Scan barcodes of items and enter prices.
* Users can enter a shopping list (and maybe favorite brands), and then the system will tell them which stores have the current lowest prices for their list.
* System saves user's shopping list and can clone or edit it.
* Users can enter comments and ratings for the shopping experience as a whole, which appear in the recommendations.

## Stretch Requirements:
* What is the incentive to enter the data? Merit badges kind of like Stackoverflow?
* Sale prices may have ended. What is a way to convey to users how 'stale' the data is?
* Take pics and upload to the site. Will be converted to thumbnails and appear next to recommendations.
* Deliver targeted coupons to the app in some way (3rd-party coupon integration)


## Lists
* Make list items actionable (at least delete)
* Styles for UserLists, especially New List form
* Styles for List Item table
* Added items need to conform to columns in List Item table
* Ability to delete list(s) as well as editing.
* Format list reported times.
* Duplicating list
  * I believe is a requirement. Could this be achieved by selecting a list and having a function that 'copies' that listid as a new list? add -Copy to the end of duplicate?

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