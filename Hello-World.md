If you haven't already done so, you'll need to create a default machine:
```bash
> docker-machine create -d virtualbox default
```

Check to see if the default machine is running:
```bash
> docker-machine start default
```

Load up the environment variables for `docker` and `docker-compose`:
```bash
> eval $(docker-machine env default)
```

Run `echo "Hello World!"` in a container using the `ubuntu` image:
```bash
> docker run ubuntu /bin/echo "Hello World”
```

Check to see if any containers are running:
```bash
> docker ps
```

Create a phpinfo page run it in a container using the PHP 7.0 image:
```bash
> echo "<?php phpinfo();" > index.php
> docker run -d -p 80:80 --name php-hello-world -v "$PWD":/var/www/html php:7.0-apache
```

[![asciicast](https://asciinema.org/a/1ab5brswzzk2qnr0m73t12ovc.png)](https://asciinema.org/a/1ab5brswzzk2qnr0m73t12ovc)