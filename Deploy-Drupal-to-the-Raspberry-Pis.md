Before we deploy our Drupal 8 site to the Raspberry Pis, you should set up your local workstation's hosts file so you can enter the web address `http://pidramble.com/` in your browser and load the site through the load balancer. You will need to add the following line to the end of your hosts file:

    10.0.1.60  pidramble.com

Instructions: [edit your hosts file](http://www.rackspace.com/knowledge_center/article/how-do-i-modify-my-hosts-file).

Once you save the new version of the hosts file, go visit `http://pidramble.com/`. You should get a blank page that says "File not found." This means Nginx is ready to serve up your site, but the Drupal site isn't yet present.

## Perform the initial Drupal deployment and installation

Deploy Drupal to the Dramble by running the following command (in the root directory of this project):

    $ ansible-playbook -i inventory playbooks/drupal/main.yml

Once the deployment is complete (it will take 3-5 minutes), you should be able to reload `http://pidramble.com/`, and see a pretty generic looking Drupal 8 installation, with a few links and a login screen (this is Drupal 8's default minimal installation look and feel).

## Deploy an update to the Drupal 8 site

Let's assume that some time has passed, and you've done a bunch of great work on your Drupal site, and you've committed configuration changes and new code to the `demo-drupal-8` codebase. The initial version of the repository that was installed was `1.1.0`, but now you have a slick new `1.0.1` release.

To deploy this update, run the same command as above, but pass in the new `drupal_version` override using Ansible's `--extra-vars` command line option:

    $ ansible-playbook -i inventory playbooks/drupal/main.yml --extra-vars "drupal_version=1.0.1"

Reload `http://pidramble.com/` again, and this time, you should see the site looking a lot nicer, using Drupal's Bartik theme and some default home page content. If you log in, you'll notice the configuration in `1.0.1` of the `demo-drupal-8` project has been applied, and the site should be ready to use for simple content management.

> Note: Because Drupal 8.0.x is in active pre-release development. The instructions here guide you through deploying a site running Drupal 8.0.x beta 7. As time goes on, the default and update versions of the `demo-drupal-8` project will be updated as necessary for demonstration purposes.

## Enabling Redis caching

After the update to `drupal_version` 1.0.1, the site should have the [Redis](https://www.drupal.org/project/redis) module present and installed, but it won't yet send requests to the Redis cache server. There's a variable you can set, `drupal_redis_enabled`, which tells Drupal to use Redis for caching (instead of the default Database backend). You can set it in `playbooks/drupal/vars.yml`, or via command line, e.g.:

    $ ansible-playbook -i inventory playbooks/drupal/main.yml --extra-vars "drupal_version=1.0.1 drupal_redis_enabled=true"