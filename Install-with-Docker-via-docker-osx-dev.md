The easiest way to get LittleSis running on your own computer is using Docker.

### Checkout out the Rails and Symfony apps from Github

Create a directory (named `littlesis-apps` below but you can call it anything) where your application code will live and checkout the [Rails](http://github.com/skomputer/lilsis) and [Symfony](http://github.com/littlesis-org/lilsis) apps into `rails/` and `symfony/` directories:

```
mkdir littlesis-apps
cd littlesis-apps
mkdir symfony && cd symfony && git clone git@github.com:littlesis-org/littlesis.git . && ./setup.sh
cd ..
mkdir rails && cd rails && git clone git@github.com:skomputer/lilsis.git . && ./setup.sh
```

### Install docker-osx-dev

A nice utility called [docker-osx-dev](https://github.com/brikis98/docker-osx-dev) allows you to run Docker using Vagrant and rsync to mount volumes. (If this is gibberish to you, no worries, the point is that Docker containers will run much faster on a Mac than if using boot2docker by itself.)

You must have homebrew installed.

Start by installing docker-osx-dev:

```
curl https://raw.githubusercontent.com/brikis98/docker-osx-dev/master/setup.sh | bash
```

Then copy the Vagrantfle from `littlesis-apps/symfony` into `littlesis-apps` and start docker-osx-dev:

```
cd littlesis-apps
cp symfony/Vagrantfile .
docker-osx-dev start
```

It may take a few minutes for docker-osx-dev to start up the first time.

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

Back outside of your container, modify your /etc/hosts file, find the line that looks like this:

```
192.168.10.10   dockerhost
```

...and add a new identical line with `dockerhost` replaced by `ls.dev` like such:

```
192.168.10.10   dockerhost
192.168.10.10   ls.dev
```

### All set!

Visit `http://ls.dev/` and login with email `dev+admin@littlesis.org` and password `littlesisdev`. If you get a blank white page, try `http://ls.dev/frontend_dev.php/`.