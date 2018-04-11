Remember to add config files with private data to .gitignore

* app
  * controllers
    * index
    * users
    * reservations
    * billing
    * emails
  * models
    * user
    * reservation
    * event (cost for types, number of people)
  * routes
    * index
    * users
    * reservations
    * billing
    * emails
  * tests
  * views
    * index
* config
* public
  * app
    * authentication
      * signin
      * signup
    * reservations
      * create
      * edit (all for admin, users only for user)
      * list (all for admin, users only for user)
      * view (all for admin, users only for user)
  * home