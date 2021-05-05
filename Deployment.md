## Game Server Deployment
```
git clone --recurse-submodules https://github.com/jetnew/open-worlds.git
pip install requirements.txt
```
By default, all services are hosted on localhost (127.0.0.1), the game server runs on port 8000, display server on port 8001, so agent servers should deploy on port 8002+.

Set web concurrency to 1 ([source](https://stackoverflow.com/questions/44292627/python-app-on-heroku-platform-seems-to-start-on-two-threads)):
```
heroku config:set -a <game server> WEB_CONCURRENCY=1
```
Use 2 procfiles for game and agent servers ([source](https://elements.heroku.com/buildpacks/heroku/heroku-buildpack-multi-procfile)):
```
heroku buildpacks:add -a <game server> heroku-community/multi-procfile
heroku buildpacks:add -a <agent server> heroku-community/multi-procfile
heroku config:set -a <game server> PROCFILE=Procfile
heroku config:set -a <agent server> PROCFILE=agent/Procfile
```

## Agent Deployment
[open-worlds-agents](https://github.com/jetnew/open-worlds-agents)

## User Interface Deployment
[Streamlit Sharing](http://share.streamlit.io/)