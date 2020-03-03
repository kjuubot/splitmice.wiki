# Frontend Routes

The components are organized as follows:

* `Root`
    * `Home`
        * `NavBar`
        * (main component goes here)
        * `Footer`

The following routes, defined in `Home`, will render components between `NavBar` and `Footer`.

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/dashboard`
    * `UnpaidGroupIndex`
        * `UnpaidGroupIndexItem`
* `/groups`
    * `GroupIndex`
        * `GroupIndexItem`
* `/groups/:groupId`
    * `ExpenseIndex`
        * `ExpenseIndexItem`