This project is currently being used as the upstream for a new version on online.cu.edu, but the structure is being built out in a way that can support other cu.edu sites (and potentially campus sites) in the future.

The upstream includes a default configuration making it easier to configure Drupal sites on Pantheon with similar roles and editor experience that meet CU's brand, security and accessibility requirements.

* Users from system (or any campus) can authenticate using CU's SSO ([requires additional site level configuration](https://github.com/cu-uis/cu-starterkit-project/wiki/SAML-Configuration))
* Once a Site Owner is added, the SO can invite additional users to any role
* Caching is configured to work with Pantheon's Fastly configuration
* Emails sent from Drupal are routed through SendGrid to avoid the issue of email sent directly from Pantheon's servers being blocked by CU and other email services
* Standard Roles and Permissions are configured for Content Editing and Media Management with Content Moderation Workflow (CMW)
* Google Tag Manager enabled add should be used to add Google Analytics and any additional tracking to pages

Some of architecture principles and design patterns used in this configuration include;

* All public facing pages are a Content Type that supports SEO features like meta tags and CMW
* All images are managed as Media with appropriate sized and formatted derivatives generated for supported devices
* Content Moderation is used to stage content changes on a live site (Pages, Paragraphs, Images, Forms)
* Configurations Management is used to stage structural changes (Settings, Menus, Blocks, Taxonomies)
* Customizations can be made to the site by users in the Site Builder role without the need to understand PHP or Composer.  

Features included to help Developers and Site Builders include;

* Structure and features borrowed from https://github.com/utdk/utdk-project/wiki
* Environmental Indicator is color coded based on Pantheon Environment
* A custom UI for Devel Switch User and [Role Test User](https://www.drupal.org/project/role_test_accounts) are included to make role testing easier






