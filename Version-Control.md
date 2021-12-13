Each site managed by UIS with this upstream that requires additional modules, custom theming or configuration will need a project defined in GitLab with a Pipeline to deploy commits and merges to the master branch of the Gitlab repository to the master branch of the dev instance of the Pantheon site.  The Pipeline configuration is a variation on what Pantheon's Andrew Taylor documented at https://about.gitlab.com/2019/03/26/connecting-gitlab-and-pantheon-streamline-wordpress-drupal-workflows.

Pantheon limits the branch name length that can be used to create a Multidev environment. To streamline the process of creating a Multidev environment, use a [GITLAB ISSUE #]-[TYPE CODE] pattern that results in branches names like 55-s, 56-f, 57-m or 58-b

Type Codes:
* s - security
* f - feature
* m - maintenance (configuration updates, non-security module updates, etc)
* b - bug fixes

## Site Specific Repository

1. Clone the site from GitLab
1. Run `composer install`
1. Configure DDEV (optional)
1. [Add `pantheon` as an additional remote](https://pantheon.io/docs/guides/collaborative-development#add-the-pantheon-site-as-a-git-remote)

While most branches can be tested locally before creating a MR, occasionally you may want to create a Multidev instance to more thoroughly test the changes. 

1. `git push pantheon 56-f`
1. Create the Multidev instance in the Pantheon Dashboard or ``

## Working with the Upstream Repository

Do NOT commit a composer.lock to the Upstream or add the composer.lock to the .gitignore.

Pantheon's documentation about this has been unclear, but Greg Andersen has confirm that the composer.lock should NEVER be part of the upstream. Because it will be created by each site, including it will result in constant merge conflicts. Unfortunately the composer.lock can not be added to the .gitignore either as that causes a different type of error during the build.

Instead, add the composer.lock to .git/info/exclude.

1. Open .git/info/exclude
1. Add 
```
# Ignore composer.lock to avoid site level conflicts #
composer.lock
```
1. Save the .git/info/exclude

This has to be done for each project as it isn't committed to the repo like changes to the .gitignore.

Core Updates:
1. Use `composer update drupal/core "drupal/core-*" --with-all-dependencies` or update to a specific version in https://github.com/cu-uis/cu-starterkit-project/blob/master/upstream-configuration/composer.json#L14
1. Commit the updates to the composer.json (composer.lock is ignored in this repo and recreated by Pantheon for each site project)
1. Push the changes to master (or create a branch and merge to master)
1. Apply the upstream changes to each site using the Pantheon Dashboard or `terminus upstream:updates:apply --updatedb --accept-upstream -- <site>.<env>`

Common Module Updates:
