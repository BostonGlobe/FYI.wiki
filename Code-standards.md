### Standards
We use a subset of Globe code standards i.e. Airbnb's base js standards (this basically excludes React). We use `eslint` to enforce it.

### General tips
* Always start your project on github. Push to it often for visibility.

* Hard code, hard news! Breaking news happens and thus will have a really quick turnaround. Don’t gild the lily with your code: just get it working and out the door.

* Fonts/margins in ems/rems, border/border-radius in px

* Review each other’s code

* Say NO to jQuery! Vanilla javascript can accomplish most of what you'd want to do. We also have a bunch of [DOM helper functions](https://github.com/BostonGlobe/slush-globeapp/blob/master/templates/default/src/js/utils/dom.js) to help you do stuff like add and remove class, select, selectAll, etc. Here is an [example, sans jQuery](https://github.com/BostonGlobe/nr-apps-2019-sb-players/blob/master/src/js/groupRoster.js)

### Preprocessors
* For HTML, we use [Handlebars](http://handlebarsjs.com/)
* For CSS, we use [Stylus](http://stylus-lang.com/)
* For JS, we use [Babel](https://babeljs.io/) to transpile [ES6](http://es6-features.org/)