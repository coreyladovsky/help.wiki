 ### Functional Component Hierarchy
 * Root
      * App
            * NavBar
            * MainPage
            * Footer

### NavBar
      * SearchBar
            * Category + Location
      * Categories for quick search
      * SessionsButtonsContainer + SessionButtons


### BusinessIndexItem
     * BusinessInfo
     * MapContainer
     * PhotoContainer
           *Route: /biz/bidId/photos 
           * props: fetchAllPhotos 
     * ReviewsIndex
*Route: /biz/bizId

### ReviewsIndexItem
*Route: /biz/bizId/reviews
     * Stars
     * ReviewForm

### Map
     * DirectionsSearch

### SearchResults
*Route: /biz
     * Filters
     * BusinessSearchIndex

### UserPage
*Route: /users/id 
     * PictureContainer
     * Info
     * ReviewIndex

### Session 
     * SessionFormContainter + SessionForm
          * Route: /login and /signup
          * State: errors.login
