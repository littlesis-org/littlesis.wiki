The easiest way to get LittleSis running on your own computer is using Docker.

**WARNING:** If you're installing LittleSis on Mac OS X, Docker will be very slow unless you [install with docker-osx-dev instead](https://github.com/littlesis-org/littlesis/wiki/Install-with-Docker-via-docker-osx-dev).

### Checkout out the Rails and Symfony apps from Github

Create a directory (named `littlesis-apps` below but you can call it anything) where your application code will live and checkout the [Rails](http://github.com/skomputer/lilsis) and [Symfony](http://github.com/littlesis-org/lilsis) apps into `rails/` and `symfony/` directories:

```
mkdir littlesis-apps
cd littlesis-apps
mkdir symfony && cd symfony && git clone git@github.com:littlesis-org/littlesis.git . && ./setup.sh
cd ..
mkdir rails && cd rails && git clone git@github.com:skomputer/lilsis.git . && ./setup.sh
```

### Install Boot2Docker

You can download [Boot2Docker](http://boot2docker.io) for Mac, Linux, or Windows. After installing, you might need to [increase the size](https://ryanfb.github.io/etc/2015/01/28/increasing_boot2docker_allocations_on_os_x.html) of your boot2docker VM, because the LittleSis Docker image contains (most of) the full database and is over 6 GB. (If you have Docker images you don't want to lose, [these resizing instructions](https://docs.docker.com/articles/b2d_volume_resize/) might be more helpful).

Start boot2docker from your command line:

`boot2docker start`

### Download the LittleSis Docker image

Download the [LittleSis Docker image](https://registry.hub.docker.com/u/littlesis/littlesis/) from the same terminal screen you used to start boot2docker.

`docker pull littlesis/littlesis`

The download is about 6 GB and will take a while.

### Launch the LittleSis Docker image

Start the Docker container from within the `littleisis-apps` directory:

```
docker run -itp 80:80 -p 81:81 -v `pwd`:/var/www/littlesis littlesis/littlesis
```

From within the launched container, you'll need to run two setup scripts to generate search indexes and make sure all the needed services are running:

```
~/create-indexes.sh
~/restart-all.sh
```

### Add ls.dev to your hosts file

Back outside of your container run this command on :

```
echo "`boot2docker ip` ls.dev" | sudo tee -a /etc/hosts
```

### All set!

Visit `http://ls.dev/` and login with email `dev+admin@littlesis.org` and password `littlesisdev`. If you get a blank white page, try `http://ls.dev/frontend_dev.php/`.