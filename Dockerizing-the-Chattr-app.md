Chattr is a small app I built to help demonstrate how simple and yet powerful Docker can be. It's a polling app that allows anonymous participants to vote questions. The app requires three services to run:

* *web* - the PHP app running under Apache.
* *db* - A MySQL instance used to record the questions and answers.
* *redis* - The in-memory data structure store which is used for keeping track of votes.

This is the `docker-compose.yml` file:

```yaml
version: '2'

services:
  web:
    build: .
    volumes:
      - .:/app
    links:
      - db
      - redis
    ports:
      - '80:80'

  db:
    image: mysql:5.5
    environment:
      MYSQL_ALLOW_EMPTY_PASSWORD: 'yes'
    ports:
      - '3306:3306'

  redis:
    image: redis:3.0
```



