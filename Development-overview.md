1. Install Python and Flask (see [issue](https://github.com/entrity/placeholder/issues/1))
    1. Methods and objects and classes and constructors
    1. Importing modules
1. Initial development
    1. Develop "create round" HTML page
    1. Develop back end to save round to file
    1. Develop "list rounds" HTML page (see [Jinja2 Templates](http://jinja.pocoo.org/docs/2.10/templates/))
1. Database
    1. Install MySQL and a Flask module for handling db
    1. Change file I/O to database I/O
1. GUI
    1. Add [canvas](https://www.w3schools.com/html/html5_canvas.asp) element to draw archery target
    1. Add javascript for interacting with archery target
    1. Add javascript for updating HTML form by use of archery target
1. Support multiple users
    1. Find and integrate a flask module that supports user logon
    1. Add `user_id` to `rounds` database
    1. Update "create round" and "list rounds" HTML pages to make use of `user_id`
1. Add CSS framework (such as [Foundation](https://foundation.zurb.com/)) to handle mobile-vs-desktop needs