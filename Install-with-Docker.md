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

### Install Docker

The Docker installation process depends on your operating system. Go to the [Docker docs](https://docs.docker.com/), click on **Get Started**, and follow instructions. Once you have Docker running and can successfully `docker run hello-world`, proceed to the next step.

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

If you are running Docker in Linux, your docker container's IP address is 127.0.0.1 (localhost). If you're running OS X or Windows, run `docker-machine ls` to find the IP address of your container. Then edit your `/etc/hosts` file and add an entry for `ls.dev` with your container's IP.


### All set!

Visit `http://ls.dev/` and login with email `dev+admin@littlesis.org` and password `littlesisdev`. If you get a blank white page, try `http://ls.dev/frontend_dev.php/`.