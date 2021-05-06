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

## Agent Deployment
[open-worlds-agents](https://github.com/jetnew/open-worlds-agents)

To stop a Heroku dyno:
```
heroku ps:scale web=0 -a open-worlds-agents
```

## User Interface Deployment
[Streamlit Sharing](http://share.streamlit.io/)