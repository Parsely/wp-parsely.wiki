To simplify getting setup with a development environment for the plugin, we've setup a Docker image on Dockerhub that already has WP setup in development/debug mode.

**Note**: If you're using a Mac, you'll need to already have [setup boot2docker](https://docs.docker.com/installation/mac/) and have the boot2docker VM running.

### Getting the image ###

To get started, you just need to run:
    
    docker pull danblanchard/wordpress-dev

to get the image.  

### Starting container for the first time ###

Once you have it, you want to start it up such that it creates a volume pointing to your checked out copy of the `wp-parsely` repo:

    docker run --name 'wordpress-dev' -v $HOME/repos/parsely/wp-parsely:/app/wp-content/plugins/wp-parsely -p 8080:80 danblanchard/wordpress-dev

You can kill the container by pressing CTRL-C.

### Restarting container ###

If you need to restart the container at some point in the future, just run:

    docker start -a wordpress-dev

You'll want `-a` to be specified so that all STDERR and STDOUT is directed to your terminal, since we're running WP in debug mode and we have it set to print all logging directly to STDERR.

### Configuring WordPress ###

Once your container is setup, you can access your WP installation at either `http://localhost:8080` (on Linux) or `http://$(boot2docker ip):8080` (on Mac OS).  From there, you should:

1.  Create an administrator username/password
2.  Activate the Parse.ly plugin at `http://WORDPRESS_IP:8080/wp-admin/plugins.php`
3.  Set your site ID to `test.com` at `http://WORDPRESS_IP:8080/wp-admin/options-general.php?page=parsely`


