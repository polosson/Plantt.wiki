## Installation

### Using Bower

*todo*

### Manually

Just import AngularJS, and the Plantt's javacript and CSS files:

    <link href="plantt.css" rel="stylesheet" type="text/css" />
    <script src="js/vendor/angular-1.5.8.min.js"></script>
    <script src="plantt.js"></script>

Then, make sure the file **`plantt-template.html`** is readable into your project's root folder. You can use this file
to see how functions are called, then modify it to suits your needs.

To internationalize (translate) the dates, you can add any of the ng-locale providers from AngularJs source code,
available [here](https://github.com/angular/angular.js/tree/master/src/ngLocale). For example, like in demo, add the
following line after the angular-1.5.8.min.js script src:

    <script src="js/vendor/angular-locale_fr-fr.js"></script>

