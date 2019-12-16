# "An HTTP request took too long to complete."

This is a common error to run into when running Docker compose. This error can be a bit misleading; It can happen due to a slow network or a slow hard-drive or CPU. The way we use Docker for Refuge Restrooms, most of the steps happen locally on your own computer. Only the base images (`ruby` and `postgresql`) are downloaded from a remote server. This error message actually occurs whenever `docker-compose up` takes more than the default time (usually 60 seconds) to make a certain amount of progress. It can be due to a slow/busy network connection _or_ a slow/busy hard drive or even a slow/busy CPU. (Starting the docker compose process causes a lot of reads and writes to the hard drive, and can time out on slow hard drives. Likewise, docker compose can use a large amount of CPU time.) The first solution to try here is to wait until your system is less busy, potentially close some other programs, and try again. If it times out again, you may want to try with a longer timeout value, like this: `COMPOSE_HTTP_TIMEOUT=360 docker-compose up`. (This gives 360 seconds, or in other words, six minutes. You can enter any amount of time you are comfortable waiting.)

Also, see this StackOverflow answer: https://stackoverflow.com/questions/36488209/how-to-override-the-default-value-of-compose-http-timeout-with-docker-compose-co

# General-purpose troubleshooting (starting over from scratch)

If the Refuge Restrooms app running in Docker gives you strange error messages, and the errors have to do with technology that should be working -- and the errors seem unrelated to any changes you can recall making, you can try rebuilding the docker image with `docker-compose build`. (This resets the docker image to more of a "known-working" state, ruling out problems with the image, and narrowing down the troubleshooting process to only the changes you have made.)

(If `docker-compose build` finishes rebuilding very quickly, then docker is likely using a cached image, built during a previous `docker-compose build` run. In that case, here are some good-to-know commands for cleaning up docker builds...)


## Essential docker cleanup commands:

- `docker-compose down` in the refugerestrooms project folder will shut down your existing Docker setup for this project/app. This frees up its associated image and volumes to be removed/deleted
  - (be sure you want to delete your image, because it may take a while to rebuild! On the other hand, leave your docker setup up and running with `docker-compose up` if you want Docker to refuse to delete it!)
- `docker images` will list images you have downloaded (`ruby`, `postgresql`) and built `refugerestrooms_web`).
  - `docker rmi [image-name-here]` or `docker rmi [image-hexadecimal-id-here]` will delete that image. 
    - (`docker rmi` might fail if the image is currently running. If so, open a new terminal (or "docker quickstart terminal" if using Docker Toolbox), navigate to the `refugerestrooms` project folder, and run `docker-compose down` to shut down the refugerestrooms images.)
  - You can delete multiple images with one command if you like: `docker rmi [image-1] [image-2] [image-3]` and so on.

## More-advanced stuff:

- `docker system df` will show you all artifacts/stuff you have on your system from your use of docker, grouped by type, and in terms of how much disk space they are using.
- `docker system prune` will remove most types of data, so long as they are not currently up and running or in use.
  - `docker system prune --volumes` will also remove temporary overlay "volumes," including the db/database/postgresql volume that spins up when you run `docker-compose up` for this project... As long as the db has been properly shut down first with `docker-compose down`.
  - For more information about pruning old artifacts from Docker usage over time, see: https://docs.docker.com/config/pruning/