Each site managed by UIS with this upstream that requires additional modules, custom theming or configuration will need a site specific project defined. This can be done with just the Pantheon development instance, but most system projects use GitLab with a Pipeline to deploy commits and merges to the master branch of the Gitlab repository which is then deployed to the master branch of the Pantheon development instance.  The Pipeline configuration for online.cu.edu is a variation on what Pantheon's Andrew Taylor documented at https://about.gitlab.com/2019/03/26/connecting-gitlab-and-pantheon-streamline-wordpress-drupal-workflows.

## Site Specific Repository

https://github.com/cu-uis/cu-starterkit-project/wiki/UIS-Onboarding-for-PHP-Drupal-Developers#branch

## Working with the Upstream Repository

Do NOT commit a composer.lock to the Upstream or add the composer.lock to the .gitignore.

Pantheon's documentation about this has been unclear, but Greg Andersen has confirm that the composer.lock should NEVER be part of the upstream. Because it will be created by each site, including it will result in constant merge conflicts. Unfortunately the composer.lock can not be added to the .gitignore either as that causes a different type of error during the build.

Instead, add the composer.lock to .git/info/exclude.

1. Open .git/info/exclude
2. Add 
```
# Ignore composer.lock to avoid site level conflicts #
composer.lock
```
3. Save the .git/info/exclude

This has to be done for each project as it isn't committed to the repo like changes to the .gitignore.

https://pantheon.io/docs/integrated-composer

Core Updates:
1. Use `composer update drupal/core "drupal/core-*" --with-all-dependencies` or update to a specific version in https://github.com/cu-uis/cu-starterkit-project/blob/master/upstream-configuration/composer.json#L14
1. Commit the updates to the composer.json (composer.lock is ignored in this repo and recreated by Pantheon for each site project)
1. Push the changes to master (or create a branch and merge to master)
1. Apply the upstream changes to each site using the Pantheon Dashboard or `terminus upstream:updates:apply --updatedb --accept-upstream -- <site>.<env>`

## Using a Module Version that is Different from the Upstream
