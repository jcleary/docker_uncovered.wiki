This is a simple menu-bar tool for managing your local Docker machine. It's a BitBar (available as a `brew cask` or from [getbitbar.com](https://github.com/matryer/bitbar)) plugin, so you'll need to install that first, and then create a file inside the plugins folder called `docker.15s.sh` as follows:

```bash
#!/usr/bin/env bash
export PATH="/usr/local/bin:/usr/bin:$PATH"

whale='🐳'
machine='default'

if [ "`docker-machine status $machine`" = "Running" ]; then
	eval $(docker-machine env $machine)
	containers=(`docker ps --format "{{.Names}}"`)
	echo "${#containers[@]} ↑ $whale | color=green "
	echo "---"
	echo "Kill all processes | bash='docker kill \$(docker ps -q) && exit' refresh=true"
	echo "Stop '$machine' machine | bash='/usr/local/bin/docker-machine stop $machine && exit' refresh=true"
	echo "---"

	for i in "${containers[@]}"
	do
	   echo "$i | bash='docker exec -it $i bash'"
	done
else
	echo "↓ $whale | color=red"
	echo "---"
	echo "Start '$machine' machine | bash='/usr/local/bin/docker-machine start $machine && exit' refresh=true"
fi
```