Here, in no particular order, are some ideas for improvements to our [Drupal Streamline](https://github.com/singlebrook/drupal_streamline) project starter:

* Update the [custom starter theme](https://github.com/singlebrook/drupal_streamline_theme) to use the SMACS/BEM mashup discussed in this [Style Guide Driven Development](https://www.previousnext.com.au/blog/style-guide-driven-development-new-web-development) article.
* Include the [bootstrap base theme](https://www.drupal.org/project/bootstrap) (as some kind of variant) for projects where that makes sense.
* Include a well-thought-out Panels configuration for sites where that makes sense. See [this Panels overview](http://www.palantir.net/blog/explaining-panels-overview-drupal-developers) for some good info.
* Convert the [make file](http://docs.drush.org/en/master/make/) to the YAML format. Perhaps with a base make file and some of the above-mentioned variants?
    * Consider moving closer to a [drupal.org compatible distribution](https://www.drupal.org/developing/distributions/drupalorg). (At least use the ideas there for structuring our makefile code).
    * Consider combining the Streamline components (install profile, dev module, and starter theme) back into a single repo.
* Convert the [init script](https://github.com/singlebrook/drupal_streamline/blob/master/bin/init) to PHP.
* Allow for Pantheon-compatible builds (e.g. Drupal root at repo root; use their [starter ‘drops’](https://github.com/pantheon-systems/drops-7))
* Update guard-livereload gem versions.
    * Consider a switch from guard to grunt or gulp, including browser-sync.
* Document assumptions and expected conventions on projects started with Streamline.
