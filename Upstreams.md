Each site managed by UIS with this upstream that requires additional modules, custom theming or configuration will need a site specific project defined. This can be done with just the Pantheon development instance, but most system projects use GitLab with a Pipeline to deploy commits and merges to the master branch of the Gitlab repository which is then deployed to the master branch of the Pantheon development instance.  The Pipeline configuration for online.cu.edu is a variation on what Pantheon's Andrew Taylor documented at https://about.gitlab.com/2019/03/26/connecting-gitlab-and-pantheon-streamline-wordpress-drupal-workflows.

## Site Specific Repository

https://github.com/cu-uis/cu-starterkit-project/wiki/UIS-Onboarding-for-PHP-Drupal-Developers#branch

## Preparing to Make Changes to the Upstream

Not all changes made to the Upstream will require running `composer install` or generating a local site directly from the Upstream using DDEV, but if you do need to do that you need to make changes to your local git configuration so that specific files are not modified in the upstream. 

NEVER commit a composer.lock to the Upstream.
NEVER add the composer.lock to the .gitignore.

Pantheon updated https://pantheon.io/docs/integrated-composer in December to make it clear that composer.lock should NEVER be part of the upstream. Because a composer.lock will be created by each site, including in the upstream will result in constant merge conflicts. Unfortunately the composer.lock can not be added to the .gitignore either as that causes a different type of error during the build.

Instead, add the composer.lock to .git/info/exclude.

1. Open .git/info/exclude
2. Add 
```
# Ignore composer.lock to avoid site level conflicts #
composer.lock
```
3. Save the .git/info/exclude

This has to be done for each project as it isn't committed to the repo like changes to the .gitignore.

## Updating Core with Dependencies

In most cases, the recommended/supported version of Drupal core will automatically be applied to any sites using the upstream. There are cases where you don't want sites moving to that version like when not all contrib dependencies are compatible with a major core version update like 9.3.0. In that case, we want to keep the sites using 9.2.10.

Pinning Core to a Specific Version:
1. in the upstream project `cd drupal-recommended`
1. Use `composer update drupal/core "drupal/core-*" --with-all-dependencies`
1. Commit the updates to the /upstream-configuration/composer.json 
1. Push the changes to master (or create a branch and merge to master)
1. Apply the upstream changes to each site using the Pantheon Dashboard or `terminus upstream:updates:apply --updatedb --accept-upstream -- <site>.<env>`

Overriding the Pinned version of Core at the Site Level:


## Adding or Updating a Dependency in the Upstream



## Using a Module Version that is Different from the Upstream
