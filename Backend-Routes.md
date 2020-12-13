### HTML

* GET /  StaticPagesController#root

### API Endpoints

### users

* GET /api/users - user information, albums and uploaded images
* POST /api/users - sign up

### session

* POST /api/session - log in
* DELETE /api/session - log out

### photos

* GET /api/photos - returns filtered photos
* GET /api/photos/:id - returns photo
* POST /api/photos - add a photo
* PATCH /api/photos/:id - edit a photo
* DELETE /api/photos/:id - delete a photo

### albums

* GET /api/albums - returns filtered albums
* GET /api/albums/:id - returns album
* POST /api/albums - add a album
* PATCH /api/albums/:id - edit a album
* DELETE /api/albums/:id - delete a album

### comments

* POST /api/comments - make a comment on a photo
* DELETE /api/phocommentsos/:id - delete a comment on a photo

### tags

* POST /api/tags - add a tag
* DELETE /api/tags/:id - delete a tag