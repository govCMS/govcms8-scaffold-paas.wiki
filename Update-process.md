This document details the update process used by Lagoon when the scaffold is applied to a GovCMS8 PaaS project.

It's important to note this process is not the same as a SaaS project, where the deployments are completely managed and the changes have not yet made it into the SaaS scaffold.

[Lagoon](https://github.com/amazeeio/lagoon) uses a series of commands which can be specified in a `./lagoon.yml` file. These commands are executed either before a rollout is scheduled or after a rollout is complete. The following are specified by the As described in [GovCMS8 PaaS scaffold](https://github.com/govCMS/govcms8-scaffold-paas/blob/develop/.lagoon.yml) `.lagoon.yml`:

## Pre-deployment tasks

1. [Pre-rollout database updates](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-pre-deploy-db-update)  

   This will perform a "drush updb" on an environment when the environment has the `GOVCMS_DEPLOY_PRE_UPDB` variable defined.

   In some use cases, database updates need to be performed early in the deploy process, even before the site has been bootstrapped (for example with drush status). This provides the deploy agent the ability to perform updates early in the automated flow.

2. [Snapshot the database and store](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-db-backup)

   This will perform a database backup. It is intended to be run as a pre-rollout task or early in the execution flow.

3. [Snapshot the config and store](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-config-backup)

   This will perform a configuration backup. It is intended to be run as a pre-rollout task or early in the execution flow.

## Post-deployment tasks:

1. [Prepare the site for deployment](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-config-backup)

   This will perform a configuration backup. It is intended to be run as a pre-rollout task or early in the execution flow.

2. [Synchronise the database](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-db-sync)

   This will pull a database from the production environment.

3. [Perform database updates](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-db-update)

   GovCMS update database.

4. [Perform config import](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-config-import)

   GovCMS configuration import.

5. [Perform cache rebuild](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-cache-rebuild)

   Allow a cache-rebuild to be toggled at deploy time.

6. [Ensure GovCMS/Lagoon modules are enabled](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-enable-modules)

   The GovCMS platform provides some modules to assist with running on the platform, this will ensure they're enabled every deploy.

7. [Preserve the last successful backup](https://github.com/govCMS/scaffold-tooling/blob/develop/scripts/deploy/govcms-backups-preserve)

   If a backup has been taken during a previous deployment we move that to a different location so that we have a potential restore point if something goes wrong.