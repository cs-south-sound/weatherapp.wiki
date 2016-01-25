***

### Workflow

***

* We have been attempting as best we can to follow the [nvie](http://nvie.com/posts/a-successful-git-branching-model/)
 'A successful [Git](http://git-scm.com/) branching model' which recommends the branches: master, hot fixes, release, develop & features. 

#### Issues

* Coding must be [issue](https://github.com/Tacoma-JS/weatherapp/issues) based.  If there is no 'issue' why would we be coding?
* **If** you have an idea for improvement **then**:
  * Check the issues.
  * **If** there is already a branch for the issue **then** work on the branch with that
    issue number.  Coordinate with the other developer first of course.
  * **If** not already suggested **then** start a [new issue](https://github.com/Tacoma-JS/weatherapp/issues/new) in this github project with an adequate description.
  * Github will assign an issue number to your new issue
  * In your local workspace git pull the project
  * Before you start coding create a new branch named something like '#nn_short-feature-name'
    matching the issue description, where #nn is the issue number, do not literally write
    the 'nn'.
    * Switch to the new branch in your local work space.
    * We will be able to easily reference to what issue a branch is addressing
    * Each issue will have its own uniquely named branch, NOT one branch named 'features'...
    
#### Branch

* Where to start
  * Since we are doing development, it is likely that we will not be pulling from
    the stable production ready master branch since that will be many commits behind
    the leading edge of development.
  * To figure out project condition and figure out which branch has the latest work 
    see the [network graph](https://github.com/Tacoma-JS/weatherapp/network) on github.
  * or do ``` $ git log --graph --oneline --decorate --all ``` from the command line in
    your local workspace

* Feature
  * Only do coding in the feature branches. DO NOT work in the develop branch.
  * Once your code works adequately in the feature branch, push the committed change to github.
  * Request that the new branch be merged back into the 'develop' branch by the project lead.
  
* Develop
  * Receive features for the next big release
  * Keep a change_log.md file in the develop branch. To make the develop branch network graph
    'look right' make a change in the change_log file just before merging code from the
    feature branches.

* Release
  * Support preparation of a new production release. They allow for last-minute dotting of
    i’s and crossing t’s. Furthermore, they allow for minor bug fixes and preparing meta-data
    for a release (version number, build dates, etc.). By doing all of this work on a release
    branch, the develop branch is cleared to receive features for the next big release.

* Master
  * Only production ready code.
  
#### Version numbering

  * Reference Semantic Versioning at [semver.org](http://semver.org/).

***     

### Best Practices

***

#### Validation and Linting

* Before pushing back to github code must pass:
  * HTML - such as [validator.nu ](https://validator.nu/)
    * It might not hurt to make it beautiful with [jsbeautifier](http://jsbeautifier.org/)
  * [JSLint](http://www.jslint.com/)
  * [JSHint](http://jshint.com/) - good for debugging too!

#### Test Driven Development

* Based on familiarity [Qunit.js](http://qunitjs.com/) was chosen for
  this project, but without considering if it was a best fit.
  
#### Code documentation
  
* In this project keep up-to-date usage documentation with the code.
  
* [JSDoc](https://github.com/jsdoc3/jsdoc) - [usage](http://usejsdoc.org/about-getting-started.html)
  * Use the ``` /** Message here */ ``` format
  * Although we are currently not developing this project with node.js
    support, we want to make it easy to generate the documentation.

#### Style

* Reference the google [styleguide](https://google.github.io/styleguide/javascriptguide.xml).
