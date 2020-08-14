## Frontend Routes

### Components
* `Root`
  * `App`
    * `Header`
    * `Sidebar`
    * **Main**

The following routes will render in the **Main** component after `Header` and `Sidebar`.

* `/`
  * `VideoIndex`
    * `VideoIndexItem`
* `/signin`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/channel/:id`
  * `ChannelShow`
  * `VideoIndex`
    * `VideoIndexItem`
* `/watch/:id`
  * `VideoShow`
  * `CommentIndex`
    * `CommentIndexItem`
* `/results/:query`
  * `SearchIndex`
    * `SearchIndexItem`



