A password can be added to the configuration file `default.ini`:
```
[SERVER]
...
PASSWORD=<your_password>
...
```
Or via [SERVER_OPTS](https://github.com/Hetsh/docker-stationeers/wiki/SERVER_OPTS) environment variable on the CLI:
```
docker run --env SERVER_OPTS="-password=<your_pasword>" ...
```