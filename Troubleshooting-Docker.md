# Introduction

If the Refuge Restrooms app running in Docker gives you strange error messages, and the errors have to do with technology that should be working -- and the errors seem unrelated to any changes you can recall making, you can try rebuilding the docker image with `docker-compose build`. (This resets the docker image to more of a "known-working" state, ruling out problems with the image, and narrowing down the troubleshooting process to only the changes you have made.)

(If `docker-compose build` finishes rebuilding very quickly, then docker is likely using a cached image, built during a previous `docker-compose build` run. In that case, here are some good-to-know commands for cleaning up docker builds...)


# Essential docker cleanup commands:

- `docker-compose down` in the refugerestrooms project folder will shut down your existing Docker setup for this project/app. This frees up its associated image and volumes to be removed/deleted
  - (be sure you want to delete your image, because it may take a while to rebuild! On the other hand, leave your docker setup up and running with `docker-compose up` if you want Docker to refuse to delete it!)
- `docker images` will list images you have downloaded (`ruby`, `postgresql`) and built `refugerestrooms_web`).
  - `docker rmi [image-name-here]` or `docker rmi [image-hexadecimal-id-here]` will delete that image. 
    - (`docker rmi` might fail if the image is currently running. If so, open a new terminal (or "docker quickstart terminal" if using Docker Toolbox), navigate to the `refugerestrooms` project folder, and run `docker-compose down` to shut down the refugerestrooms images.)
  - You can delete multiple images with one command if you like: `docker rmi [image-1] [image-2] [image-3]` and so on.

# More-advanced stuff:

- `docker system df` will show you all artifacts/stuff you have on your system from your use of docker, grouped by type, and in terms of how much disk space they are using.
- `docker system prune` will remove most types of data, so long as they are not currently up and running or in use.
  - `docker system prune --volumes` will also remove temporary overlay "volumes," including the db/database/postgresql volume that spins up when you run `docker-compose up` for this project... As long as the db has been properly shut down first with `docker-compose down`.
  - For more information about pruning old artifacts from Docker usage over time, see: https://docs.docker.com/config/pruning/