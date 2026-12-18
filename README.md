# My Docker Repos
## [```docker-compose.yml```](./docker-compose.yml) Services

| Service Name      | Address | Description |
| ----------- | ----------- | ----------- |
| ERM | [localhost:1111](http://localhost:1111) | ERP system |
| esscentials | [localhost:1150](http://localhost:1150)| Ecommerce Website |
| WMS | [localhost:9411](http://localhost:9411) | WMS (new, built from the esscentials skeleton) |
| Mailcatcher | [localhost:1080](http://localhost:1080) | Web UI for emails sent to SMTP `mailcatch:1025` |
| DBerm | `postgres://postgres@dberm` | ERM's database. Data in `./tmp/dberm`, image: `postgres` |
| DB | `postgres://postgres@sql` | esscentials' database. Data in `./tmp/db`, image: `postgres` |
| DBwms | `postgres://postgres@dbwms` | WMS's database. Data in `./tmp/dbwms`, image: `postgres` |
| tkolab-android | [localhost:6080](http://localhost:6080/vnc.html) | Android emulator for ERM's native app. Opt-in, see [below](#android-emulator-erm) |

## Prerequisites
### Linux
The dependencies of this project can be installed with your favourite package manager, for example in Ubuntu they can be installed with this one-liner:

```
sudo apt-get install git curl docker docker-compose --yes
```

For extended information on installing Docker in Linux, visit https://docs.docker.com/engine/install/#server

### macOS

**Commercial use of Docker Desktop in macOS requires a licence, please raise a ticket with [support](#support) to obtain one.**

* ```curl``` is available by default in macOS
* ```git``` is available as a stub in ```/usr/bin```, executing this will generate a system prompt to install Xcode. This is probably the easiest (and longest) way to get ```git``` installed. Alternate installation instructions can be found at https://git-scm.com/download/mac.
* ```docker``` and ```docker-compose``` are provided by Docker Desktop in macOS, visit https://docs.docker.com/desktop/mac/install/ for installation instructions.


## Initial Setup
- Run the script `./git-pull-all-apps` to clone or update `erm`, `esscentials` and `wms`
- Create `erm/.env` (required by the `erm` service)
- Run `docker-compose up -d --build`
- Run `docker-compose exec erm bundle exec rails db:prepare` to create, migrate and seed the ERM DB
- Run `docker-compose exec esscentials bundle exec rails db:prepare` to create, migrate and seed the esscentials DB
- Run `docker-compose exec wms bundle exec rails db:prepare` to create the WMS DB

## Tests
You can run tests by running:
- `docker-compose exec erm bundle exec rspec` for ERM
- `docker-compose exec esscentials bundle exec rspec` for esscentials
- `docker-compose exec wms bundle exec rspec` for WMS

## Android Emulator (ERM)
ERM's native Android app (`erm/mobile/android`) is tested on an emulator
(`budtmo/docker-android`, Android 14) running on the compose network. It needs
`/dev/kvm` on the host (WSL2 has it). It is behind a profile, so a plain
`docker-compose up` does not start it.

```bash
docker-compose --profile android up -d android
```

Open the screen at http://localhost:6080/vnc.html.

- **Reaching ERM:** the debug build calls `10.0.2.2:1111`, which is the
  emulator container itself. Inside it, forward the port to ERM:
  `socat TCP-LISTEN:1111,fork,reuseaddr TCP:erm:1111`.
- **Install the APK only once the home screen is up**, or the emulator is killed.
- **Restarting:** its startup deletes `root` from the container's
  `/etc/passwd`, so the next boot fails on `sudo chown /dev/kvm`. Restore
  `root:x:0:0:root:/root:/bin/bash`, or recreate it with
  `docker-compose --profile android up -d --force-recreate android`.
- **Give it the machine:** build the APK with `ghcr.io/cirruslabs/android-sdk:35`
  while the emulator is stopped; running Gradle or Playwright alongside it
  crashes it.

More detail in `erm/NATIVE_APPS.md` and `erm/AGENTS.md`.

## Appendix
### Useful Docker commands

| Command      | Description |
| ----------- | ----------- |
| ```docker ps```      | Brings the information of all services |
| ```docker inspect container_name```      | Brings all the information of a service |
| ```docker inspect container_id```      | Brings all the information of a service |
| ```docker attach container_id```      | To see the logs of a container |
| ```docker-compose up```      | Brings up all services, builds missing containers, volumes, networks|
| ```docker-compose down```   | Brings down and removes all services, containers, non-external networks      |
| ```docker-compose start```   | Starts all built containers        |
| ```docker-compose stop```   | Stops all running containers        |
| ```docker-compose restart```   | Restarts running containers        |
| ```docker-compose ps```   | Shows status and network configurations of all running containers|
| ```docker-compose exec container_name command```   | Executes ```command``` within running container ````container_name````        |
| ```docker-compose run container_name command```   | Creates a temporary container from ```container_name``` and executes ```command``` within it        |
| ```docker system prune --volumes```   | *** WARNING! *** Removes all stopped containers, unused networks, unused volumes, dangling images and dangling build cache     |
| ```docker stats```   | Provides real-time system resource usage for all running containers       |

## Docker potential issues
In docker we can set the disk space we want to reserve. If we do a lot of builds there is a chance to use most of this space.
What we have to do:
- `docker system df -v` Check whether you have any unnecessary containers and images. If your client and daemon API are running version 1.25 or later (use the docker version command on the client to check your client and daemon API versions), you can see the detailed space usage information.
- `docker system prune` If there are lots of redundant objects run it to delete them.
