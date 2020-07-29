# Frontend Routes & Components

## Medio's Component Organization

* `Root`
  * `App`
    * `Navigational Menu`
    * (Main component)
    * `Footer` (shows up if not in the root page)

Each route has conditions for when they will run base on how nested they are in the route

* `/`
  * Welcome to Medio Splash Page (Logged out)
  * Feed Component (Logged in)
    * Index component
    * Following author posts
    * Reading List component sidebar

* `/signin`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/@name`
  * Profile Component
  * Accordion Component
    * Authored Stories
    * Applaused Stories
    * Highlights created

* `/@name/story-title`
  * Story Component
  * Responses Component