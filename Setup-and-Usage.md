## Requirements
- Elasticsearch (or docker)
- Python 3
- [Chrome Webdriver](https://chromedriver.chromium.org/downloads)

#### Install requirements 

1. Install python requirements 
  - `python3 -m pip install -r requirements.txt`

#### Setup local Elasticsearch 
1. Pull docker
  - `docker pull docker.elastic.co/elasticsearch/elasticsearch:7.9.0`
2. Start a docker instance for elasticsearch
  - `docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.9.0`

#### Redis server for task queue 
1. install redis
  - `sudo apt install redis-server`
1. run redis server
  - `redis-server`
2. run rq working **in project directory**
  - `rq worker`

## Usage
1. `python3 crx_hunt.py`
2. Visit the webpage in the browser at `127.0.0.1:8080`