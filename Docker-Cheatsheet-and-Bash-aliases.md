# Docker Machine / Host Commands
|  Command                 | Description                            |
| ------------------------ | -------------------------------------- |
| `docker-machine status`  | Check if the machine(host) is running  |
| `docker-machine start`   | Start the machine |
| `docker-machine stop`    | Stop the machine |
| `docker-machine restart` | Restart the machine |
| `docker-machine ls`      | Get a list of running machines |
|'eval $(docker-machine env default) | Setup environment variables in terminal for default machine |

# Containers & Processes
|  Command                | Description                                |
| ----------------------- | ------------------------------------------ |
| `docker-compose up`     | Bring up the project in the current folder |
| `docker-compose kill`   | Kill all containers for the project        |
| `docker ps`             | See which containers are running           |
| `docker images`         | See which images you have on a machine     |

# Alias
Here are some useful alias you may want to add to your `.bash_profile`
```bash
# ---------------------
# DOCKER
# ---------------------
alias denv='eval $(docker-machine env default)'
alias dp='docker ps'
alias dr='docker-machine restart default'
alias dup='denv && docker-compose up'
alias dstop='docker-machine stop default'
alias dstart='docker-machine start default && denv'
alias dstatus='docker-machine status'
```



