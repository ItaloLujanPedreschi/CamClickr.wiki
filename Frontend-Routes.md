### Frontend Routes

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /users/:userId
  * ProfileComponent
  * AlbumIndex
    * AlbumIndexItem
* /albums/new
  * AlbumForm
* /albums/:albumId
  * AlbumComponent
  * PhotosIndex
    * PhotosIndexItem
* /albums/:albumId/edit
  * AlbumForm
* /photos/new
  * PhotoForm
* /photos/:photoId
  * PhotoComponent
  * PhotosIndex
    * PhotosIndexItem
* /photos/:photoId/edit
  * PhotoForm