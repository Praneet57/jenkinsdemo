# Django CI with Jenkins and Docker Compose

This project runs a Django build and test workflow in containers. The [Jenkins pipeline](Jenkinsfile) uses Windows batch commands to build the Compose services and launch Django’s test runner.

## Run the same checks locally

Install Docker with Compose and run these commands from the repository root.

```sh
docker compose build
docker compose run --rm web python manage.py test
docker compose up
```

Open [localhost:9010](http://localhost:9010/) to check the home page. The [Compose file](docker-compose.yml) maps host port 9010 to port 8000 in the container. The [Django view](devo/views.py) renders the home page template.

Stop the services with `docker compose down`.

## Jenkins setup

The current pipeline expects a Windows agent with Docker running and the `docker-compose` command available. Configure a Pipeline job to use the repository’s Jenkinsfile and inspect the **Build** and **Test** stages separately. Check the test count in the console output when evaluating a run.
