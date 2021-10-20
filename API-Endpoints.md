# without sessionUser
  - route = '/'- splash page  
  - route = '/login' method=['GET', 'POST'] - log-in  
    - updates sessionUser
  - route = '/signup' method=['GET', 'POST'] - sign-up
    - updates sessionUser

# with sessionUser
  - route = '/'- dashboard

    - BP = '/users/'
      - endpoint = '/<int:id>/photos' methods=["POST", "PATCH", "DELETE"]
        - updates user_photos

      - endpoint = '/<int:id>/albums/<int:album_id>' methods=["POST", "PATCH", "DELETE"]
      - endpoint = '/<int:id>/albums' methods=["GET", "POST", "DELETE"]
        - updates user_albums
      - endpoint = '/<int:id>/favorites' methods=["POST", "PATCH", "DELETE"]
        - updates favorites


   - BP = '/photos'
     - endpoint = '/photos' methods=["POST", "PATCH", "DELETE"]
       - updates photos
     - endpoint = '/<int:id>/comments/<int:comment_id>' methods=["POST", "PATCH", "DELETE"]
       - updates comments

   - BP = '/albums'
     - endpoint = '/' methods=["POST", "PATCH", "DELETE"]
       - updates albums
     - endpoint = '/<int:id>/comments/<int:comment_id>' methods=["POST", "PATCH", "DELETE"]
       - updates comments