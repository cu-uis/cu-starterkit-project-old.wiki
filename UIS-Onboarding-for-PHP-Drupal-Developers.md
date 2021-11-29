This document provides the necessary information to setup a new developer to contribute to the CU web environment. The context of setup is around Mac Powerbooks with some M1 quirks noted. Since the steps are go from a new machine/employee setup, you may skip some to get to where you need.

***

## Table of Contents

* **[Resources](#resources)**
  * [VPN](#vpn)
  * [DUO](#duo)
  * [SSH Key Gen](#ssh-key-gen)
  * [GitHub](#github)
  * [GitLab](#gitlab)
  * [Pantheon](#pantheon)
* **[Tools](#tools)**
  * [Homebrew](#homebrew)
  * [PHP](#php)
  * [Composer](#composer)
  * [Git](#git-1)
  * [Terminus](#terminus)
  * [Docker](#docker)
  * [DDEV](#ddev)
  * [Visual Studio Code](#vscode)
  * [Xcode](#Xcode)
* **[Workflow](#workflow)**
  * [Init](#init)
  * [Branch](#branch)
  * [Pantheon](#pantheon-1)
  * [Patches](#patches)
  * [Drupal.org](#drupalorg)
  * [CU Brand Guides](#cu-brand-guides)
  * [Barrio and Bootstrap 5](#barrio-and-bootstrap-5)


***


## Resources

You need ensure these resources are setup locally and that you have proper access before you can continue further. CU utilizes SSO for most of its systems, so you will need a CU login to start out with. With SSO, most of the resources will require you to submit a request to get access and may take several days before access is granted. Work with your manager or fellow developers to insure you have the proper access and permissions to each resource.


### VPN

CU use the Cisco VPN AnyConnect client to connect to its VPN. If you don't already have it installed you can install it here [CU helpdesk](https://www.cu.edu/docs/cisco-anyconnect-vpn-guide-mac-os-x).

> Using GitLab within UIS requires using the VPN. We recommend using vpn02.cu.edu with the System-VPN-MFA group. This requires Multi-Factor authentication, which CU uses the DUO app for(see below). Once DUO is setup, login with your CU credentials and verify through DUO.

#### DUO

CU suggests using the DUO app for multi-factor authentication with its systems. The DUO app can also be utilized for MFA with other software as well; such as CU's Gitlab system. Go here to get instructions for installing and setting up DUO for CU: [CU DUO](https://www.cu.edu/docs/duo-vpn)

### SSH Key Gen
You will need to setup a local SSH key to use with GitLab, GitHub and Pantheon. Follow the instruction in CU's [Gitlab](https://support.gitlab.cu.edu/getting-started/ssh/) (VPN required) or [GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) . *Recommended not to use a passphrase as that may interfere with some processes*

### GitHub

Because Pantheon cannot access a GitLab instance that requires a VPN connection, we host our upstream at [https://github.com/cu-uis/cu-starterkit-project](https://github.com/cu-uis/cu-starterkit-project). The structure of this is modeled after [https://github.com/utdk/](https://github.com/utdk/). 

GitHub does not use a CU specific account. Anyone with access to GitHub can collaborate in issue discussion or suggest Pull Requests from a fork, but only members of the CU-UIS/CU Starter Kit Project can approve Pull Requests. You will need to share your personal GitHub account (or share a CU specific account you create for this project) with an existing member of the project or member of UIS managing the CU-UIS group to be granted access to the project.
  
> To push commits to GitHub, you will want to configure an SSH key on your local machine and add ONLY the public key to your GitHub account. We also recommend setting this account up with MFA.

### GitLab

Each Drupal project hosted on Pantheon that is developed by UIS uses a GitLab project “in front of” the git repo of the dev site instance on Pantheon. Merges to master are deployed to Pantheon using secrets stored in GitLab’s CI/CD variables.

CU utilizes a private GitLab hosted solution located here: [CU GitLab](https://gitlab.cu.edu/). You will need to connect to the VPN using the FullTunnel option to use both GitLab and Composer. You will need to request access to the projects and repos necessary to do your work. The support for CU's GitLab can be located here: [CU GitLab Support](https://support.gitlab.cu.edu/).

To setup your account, follow the instructions here: [CU GitLab - Getting Started](https://support.gitlab.cu.edu/getting-started/).

### Pantheon

Most cu.edu websites are hosted on Pantheon. To use Pantheon’s multidev feature, you will need to be added to ArcheType5 organization. This not only gives you access to the Pantheon Dashboard for all CU sites, but it also gives you access to all other ArcheType5 client sites.
> You will need to add your SSH public key, which you created above, to your account. You will also need to create a [Machine Token](https://pantheon.io/docs/machine-tokens) for Terminus to use, but you will need to have [Terminus installed](#terminus) before completing the Machine Token authentication.


***


## Tools

You will need to install some standard tools to be able to develop for CU and contribute code. We currently are DDEV with Docker for our local virtualization. There is not requirement or standard code editor but we recommend VScode as it integrates well with DDEV, Docker and Pantheon. PHPStorm is compatible but is not covered in these steps.

### Homebrew

You should install [Homebrew](https://brew.sh/) in order to manage your local global packages. The following command will install:
  * `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

### PHP

You'll need to install the latest PHP and link it with brew to have the latest PHP. Run the following commands to install:
  * `brew update`
  * `brew install php@7.4`
  * `brew link --overwrite --force php@7.4`
  * `echo 'export PATH="/opt/homebrew/opt/php@7.4/bin:$PATH"' >> ~/.profile`
  * `echo 'export PATH="/opt/homebrew/opt/php@7.4/sbin:$PATH"' >> ~/.profile`
  * `exec bash -l`
  * `php -v` - check to see you are running the correct version

### Composer

Composer is our primary build deploy through Pantheon. Run the following commands to install:
  * `brew update`
  * `brew install composer`

### Git

Git is used for all of our development and you should have a base understanding of it. First check to see if you have Git installed by running `git --version` in Terminal. If it is not installed, use the following commands to install:
  * `brew update`
  * `brew install git`

You should also config your Git with your Name and Email. You can do this either locally or globally.
  * `git config --global user.name "<MY-NAME>"`
  * `git config --global user.email "<MY-CU-EMAIL>"`

The `--global` option sets these values for all projects you manage with Git.

To set a default editor for commit messages:
  * `git config --global core.editor nano`

Replace `nano` with your preferred text editor or IDE. For example, `atom` or `code` (for VScode).

> Here is a good [cheat sheet](https://ohshitgit.com) for correcting some issues you may come across.

### Terminus

You will need to install [Terminus](https://pantheon.io/docs/terminus/) to run Commands against Pantheon. The following commands will install the standalone:
  * `mkdir ~/terminus && cd ~/terminus` - create a terminus folder in your home directory (~/)
  * ```curl -L https://github.com/pantheon-systems/terminus/releases/download/`curl --silent "https://api.github.com/repos/pantheon-systems/terminus/releases/latest" | perl -nle'print $& while m#"tag_name": "\K[^"]*#g'`/terminus.phar --output terminus``` - get the latest release tag of Terminus | download and save the release as ~/terminus/terminus
  * `chmod +x terminus` - make the file executable
  * `sudo ln -s ~/terminus/terminus /usr/local/bin/terminus` - add a symlink to your local bin directory for the Terminus executable

> Now you can install your Pantheon [Machine Token](https://pantheon.io/docs/machine-tokens). _**BE SURE TO SAVE YOUR TOKEN STRING, AS YOU WILL NEED IT AGAIN.**_

### Docker

You'll need to download and install [Docker](https://www.docker.com/get-started). If you like, you can create a Docker account as well.

### DDEV

You'll need to download and install [DDEV](https://ddev.readthedocs.io/en/stable/). The following command will install DDEV:
  * `brew install drud/ddev/ddev`
  * `mkcert -install` - As a one-time initialization. You should already have all the browsers you intend to test with installed as it adds the cert to them.

> Each project is currently configured with default DDEV settings for local development in the `.ddev` directory. Once you follow the steps to configure a [Machine Token](https://pantheon.io/docs/machine-tokens) on Pantheon, you’ll be able to use commands like `ddev pull pantheon` to reclone your local development instance from the latest backup of the Pantheon instance specified in your `.dev/providers/pantheon.yml` configuration


### VScode

We recommend using [Visual Studio Code(VScode)](https://code.visualstudio.com/) for code editing. We'll go over project setup below in the [Workflow](#workflow).

### Xcode

[Xcode](https://developer.apple.com/xcode/) is recommended if you're interested in some of the iOS features or tools that used to be in OSx but now reside in Xcode.app. Tools such as [FileMerge](https://apple.stackexchange.com/questions/42345/where-can-i-download-filemerge-the-app-for-comparing-two-tools-and-merging-the) which a great option for File and Directory comparisons.


***


## Workflow

The Workflow section will cover initial project setup as well as CU's branch flow for the project and Pantheon's integration processes/workflows.

### Init

For the initial setup of the project, please be sure you have installed the necessary resources/tools from above. 

  1. Setup a local directory to hold your development repos. We will use `~/Sites/` for our purposes here.
  2. In your terminal, navigate to the directory where you keep your projects.  `cd ~/Sites`
  3. Login to the GitLab project [online-cu-starterkit](https://gitlab.cu.edu/ode/online-cu-starterkit) and copy the Clone with SSH option from the project details navigation. `git@gitlab.cu.edu:ode/online-cu-starterkit.git`
  4. Use the following command to clone the repository to your `~/Sites` directory. Git will create a directory as part of the clone, so you don't need to create one: `git clone git@gitlab.cu.edu:ode/online-cu-starterkit.git`
     * If you run into permission problems, check your SSH key setup. If the clone starts but can't complete, confirm that you have a current version of Git.
  5. Initiate your DDEV project:
     * `cd online-cu-starterkit`
     * `ddev config` - fill out questions in the config setup
        1. Project name: D9-online-cu
        2. Docroot location: web
        3. Project type: drupal9
     * `ddev start`
        1. If you get the `docker-compose v2` issue then either uncheck the option in your Docker desktop `Settings -> Experimental Features` and restart Docker or run `docker-compose disable-v2` in Terminal. Then re-run `ddev start`. You may be asked to power off and get updates, which is fine.
     * `ddev composer install`
  6. Now you can create your DDEV integration with Pantheon by following the instructions here: https://ddev.readthedocs.io/en/stable/users/providers/pantheon/. Since we are using GitLab you can skip the steps with getting the Pantheon code base (steps 5-7). In step 8 it is recommended that you create a `pantheon.yaml` for each environment appropriately such as; 'pantheon-dev.yaml, pantheon-test.yaml, pantheon-live.yaml'.
     * Once your Pantheon files are created run `ddev restart` and then pull down the Pantheon Dev files and DB `ddev pull pantheon-dev`. You may need to run `ddev auth ssh` to connect first.
     * Now you should have a local copy of the Pantheon Dev site. Now run `ddev launch` to launch the site locally.
  7. At this stage we recommend you setup your `settings.local.php` file for debug. Here are some recommendations for adding to the file:
     * There is a `/sites/development.services.local.yml` you can use for local development services. This turns on more debugging options for Twig.
     * We also recommend adding the following to the end of your file as well:
```// Change kint max_depth setting.
if (class_exists('Kint')) {
    // Set the max_depth to prevent out-of-memory.
    \Kint::$max_depth = 6;
}

// WebP - https://www.drupal.org/project/webp/issues/3186383
$config['image.settings']['allow_insecure_derivatives'] = TRUE;
```
  8. If you're feeling lucky you can also setup [x-debug](https://ddev.readthedocs.io/en/stable/users/step-debugging/#visual-studio-code-vscode-debugging-setup).



### Branch

We use a standard [Git Branch Workflow](https://guides.github.com/introduction/flow/) with a specific naming convention due to GitLab and Pantheon. GitLab will automatically track work on branches that begin with the issue number, but Pantheon limits multidev name length. To facilitate both, we use a simple branch naming convention of `[ISSUE NUMBER]-f` for feature, `-b` for bug and `–s` for security.

Here are the typical steps for developing a new feature:
  1. `git checkout master`
  2. `git fetch`
  3. `git pull`
  4. Get the latest DB and files from Pantheon Dev.
     * Go to Pantheon Dev Dashboard as well as Drupal Admin.
     * Check to make sure there are no configuration synchronizations outstanding. If there are, discuss with team and see if you can import them or not.
     * Go to the Pantheon Dashboard to check when the last backup was done. If it has been awhile then do a new back up.
     * Then pull down files and DB locally: `ddev pull pantheon-dev`
  5. Go into GitLab and identify the issue you will be working and change status to `Doing`. If there isn't a ticket, then create one.
  6. Then create a new Git branch with the proper issue tracking info: `git checkout -b 007-f`
  7. Make your changes and commit changes to upstream repo:
     * `git add <FILES>`
     * `git commit -m "DESCRIPTIVE MESSAGES OF CHANGES."`
     * `git push` - if you haven't associated an upstream already it will notify you and give you the proper `git command` to run, such as; `git push --set-upstream origin 007-f`
  8. Capture any config changes locally and add them as a commit as well.
     * `ddev drush config:export --destination=/var/www/html/web/sites/default/files/sync`
     * Do a directory compare between the codebase configs `/config` and your recently exported at `/sites/default/files/sync`. Move files from `/sites/default/files/sync` to `/config` that you want to include with your work.
     * `git add <FILES>`
     * `git commit -m "DESCRIPTIVE MESSAGES OF CHANGES."`
     * `git push`
  8. Before doing a merge, you will need to grab any outstanding config changes from live. You can use terminus commands to export those to a temp directory and then SFTP in to get them locally. The following steps are an example to pull them locally and add the changes into your work.
     * `terminus drush XXXXXX-XXXX-XXXX-XXXX-XXXXXX.live -- config:export --destination=/tmp/drush-/config -y` - replace X's with correct ID
     * Connect with your SFTP client using Pantheon's connection info and copy the files locally.
     * The admin user always is blocked on the live site for security reasons. If you want to use the admin user locally, unblock it with `ddev drush uublk admin` and reset the password with `ddev drush user:password admin "password"`.
     * Run a directory comparison and add/remove the changes to the codebase `/config`.
     * `git add <FILES>`
     * `git commit -m "Live config changes."`
     * `git push`
> This is a good time to check if there were changes merged into master.
>   * `git checkout master`
>   * `git fetch`
>   * `git pull` - if there are any changes, do the following to merge them into your BRANCH
>   * `git checkout BRANCH`
>   * `git merge origin/master`
>   * `git push`
  9. Once you have pushed all of your commits, go into GitLab and create a Merge request to `master` ensuring it closes your issue. You can assign a reviewer if you would like another developer to look at your changes. Then merge your changes and resolve any conflicts if necessary.
  10. Go into Pantheon Dev Dashboard and make sure your merge was included by looking at the `</> Code` screen.
     * At this time our pipelines are not import configs automatically so will need to import them yourself: `terminus drush XXXXXX-XXXX-XXXX-XXXX-XXXXXX.dev -- config:import` - replace X's with correct ID
  11. Login to the Pantheon Dev site and clear caches, then check for your changes. If everything is there you can go back and delete your branch in GitLab and locally.


### Pantheon

Pantheon has a Multidev process that allows us to spin up an instance for special cases. You can also spin one up based on a branch. To do this, follow the steps below:

  1. Create your branch in GitLab and push all your changes you wish to test/view.
  2. Push the branch to the Git repo: `git push pantheon BRANCH`
  3. Then go into Pantheon Dev Dashboard and create a Multidev environment from the branch you just pushed.


### Patches

Because Pantheon is constantly rebuilding code artifacts for each project, patches need to be applied by Composer. The easiest and most productive way to do that is to add the patch we are using to a Drupal.org issue. This will then run any tests of the patched version on Drupal.org as well as continue applying the patch to each future release. If the patch fails on a new release, we can either update the patch or pin the module to a specific version in Composer. Moving a patches contrib module to the `/modules/custom` directory and removing it from Composer "hides” this module from the build process and security scans that rely on the Composer manifest files. Our process for maintaining Drupal requires being able to use commands like `composer outdated "drupal/*"` and `composer update drupal/modulename --with-dependencies` which do not work when contrib modules are treated like custom modules in the codebase.


### Drupal.org

CU Boulder was often recognized as a top, non-agency contributor to Drupal 7. For Drupal.org’s credit system to work, each developer needs to add the University of Colorado organization to the Work section of their profile.


### CU Brand Guides

  * https://www.cu.edu/university-relations/style-guidelines
  * https://www.cu.edu/brand-and-identity-guidelines

### Barrio and Bootstrap 5

The CU D8 sites developed by ArcheType 5 still use a gulp process to generate CSS from SASS. That is documented at https://gitlab.cu.edu/ode/online-cu/-/wikis/Theming While the new, D9 build is also using a Barrio sub-theme, very little theming has been done so there is still time to evaluate different base theme options. The D9 Barrio sub-theme is utilizing Bootstrap 5, which is not completely integrated at this time. We also are using the `Drupal/simple_styleguide` module to generate the bootstrap components and patterns used, which can be seen publicly at https://online-d9-dev.cu.edu/simple-styleguide.

