Check to see if the default machine is running:
```bash
> docker-machine start default
```

Start the default machine:
```bash
> docker-machine start
```

Run `echo "Hello World!"` in a container using the `ubuntu` image:
```bash
> docker run ubuntu /bin/echo "Hello World”
```

Check to see if any containers are running:
```bash
> docker ps
```