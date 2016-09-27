
* On [Docker Hub](https://hub.docker.com/) create an *Automated Build* (Create | Create Autoamted Build) and selecte either a GitHub or BitBucket repo.
* Check the *Build Settings* for the repo - you will need a brach build for master with a Docker Tag Name of "latest" and another for developer called "develop"
* Create a VM on your preferred cloud provide (AWS, MS Azure, Digital Ocean, SoftLayer or Pakcet)
* Head over to [Docker Cloud](https://cloud.docker.com/) and add a Node. Choose "Bring Your Own Node" and follow the instructions.
* Go to Stack and click "Create". Here is the `Stackfile` for Chattr

```yaml
db:
  environment:
    - MYSQL_ALLOW_EMPTY_PASSWORD=yes
  image: 'mysql:5.5'
  ports:
    - '3306:3306'
redis:
  image: 'redis:3.0'
web:
  autoredeploy: true
  image: 'jcleary/chattr:develop'
  links:
    - db
    - redis
  ports:
    - '80:80'
  sequential_deployment: true
```

You'll need to edit the above to reflect your particular apps configuration. Now, once you push to your repo, Docker Hub will build a new image, and once that has finished a new container will be deployed to Docker Cloud for your app.