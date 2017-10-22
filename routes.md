## HTML 
 * GET / StaticPagesController#root

## API Endpoints
  ###Session:
     * GET "/api/session" - Log in
     * DELETE "/api/session" - Log out

  ###Business:
     * GET "/api/businesses" - returns relevant business
     * GET "/api/businesses/:id" - shows business

  ###Review:
     * DELETE "/api/reviews/:id" -deletes a review
     * POST "/api/businesses/:id/reviews" - creates a review
     * PATCH "/api/businesses/:id/reviews" -edits a review
 ###Users:

Frontend:

  "/" => landing
  "/signup" => form
  "/login"  => form
  "/search" => during search
  "/biz/businessName" => business page
  "/map/businessName" => map view for directions
  "/biz_user_photos" => add photo for a business
    