### Frontend Routes

* Root
  * App
    * Header
    * Body
    * Footer

* /
  * HomeHeaderContainer
  * HomePageContainer
* /login
  * EmptyHeaderContainer
  * SessionFormContainer
* /signup
  * EmptyHeaderContainer
  * SessionFormContainer
* /explore
  * PhotoIndexContainer
* /photos/:displayName/:photoId
  * PhotoShowHeaderContainer
  * PhotoShowContainer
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