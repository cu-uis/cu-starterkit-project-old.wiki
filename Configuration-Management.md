Drupal provides User Interfaces (UI) that allow users with specific permission to modify many settings. These changes result in .yml files. YAML is a human-readable data-serialization language commonly used for configuration files. There are really only 3 options to manage these YAML changes. 

1. Lock users out of the UIs that result in YAML changes 
1. Ignore the changes in the export or import 
1. Use a process to get the YAML updates captured in code 

Most sites need someone to modify settings managed as YAML while building the site. These users won't need to know any PHP or even CSS and Twig. They simply export the configuration from the site and add it to the version control system for the site. These users should be given the role of Site Builder and follow this process for managing these changes. 

## Making a Merge Request of Configuration Changes with SmartGit and GitLab

## Making a Merge Request of Configuration Changes with DDEV and GitLab

