* `/`
  * `Splash`

* `/login`
  * `Session Form`

* `/browse`
  * `NavBar`
  * `FeaturedDocumentary`
  * `CategoryIndex`
    * `DocumentaryPreview`
      * `DescriptionComponent`
      * `EpisodeIndex`
        * `EpisodeCard`
  * `Footer`

* `/YourAccount`
  * `NavBar`
  * `AccountSettings`
  * `ChangeMaturityRestrictionsForm`
  * `UserRating`
    * `ChangeRating`
  * `Footer`

* `/browse/:genreId`
  * `NavBar`
  * `CategoryIndex`
    * `DocumentaryPreview`
  * `Footer`
* `/password`
  * `ChangePasswordForm`
* `/browse?documentaryQuery`
  * `DocumentaryPage`
* `/watch/:documentaryId?trackId=:trackId&tctx=:tctx`
  * `DocumentaryWatchComponent`
* `/search?q=:searchQueryString`
  * `NavBar`
  * `DocumentaryIndex`
    * `DocumentaryPreview`
  * `Footer`
* `/browse/my-list`
  * `NavBar`
  * `DocumentaryIndex`
    * `DocumentaryPreview`
  * `Footer`
* `/latest`
  * `NavBar`
  * `CategoryIndex`
    * `DocumentaryPreview`
  * `Footer`