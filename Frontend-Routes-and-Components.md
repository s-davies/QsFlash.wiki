# Frontend Routes and Components

The components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `MainComponent`

The following routes, defined in `App`, will render components below `NavBar`:
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/goodbye`
  * `LogoutSplash`
* `/latest`
  * `Home`
* `/settings`
  * `SettingsForm`
* `/login`
  * `SessionForm`
* `/:username`
  * `CreatedSets`
* `/:username/recent`
  * `RecentSets`
* `/:username/studied`
  * `StudiedSets`
* `/:username/folders`
  * `Folders`
* `/:username/classes`
  * `Classes`
* `/add-class`
  * `ClassForm`
* `/create-set`
  * `SetForm`
* `/:setId/edit`
  * `SetForm`
* `/:setId/flash-cards`
  * `SetStudyPage`
* `/:setId/flashcards`
  * `FlashCards`
* `/:setId/learn`
  * `Learn`
* `/subject`
  * `SearchSplash`
* `/subject/:searchTerm`
  * `Search`