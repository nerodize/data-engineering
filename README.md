# Infrastructure for the *Data Engineering for Data Science* Course


Detailed installation instructions can be found [here](https://dbis.pages.dbis-pro1.fernuni-hagen.de/docker-hadoop-cluster/)

  
## Quick Start

Clone the project

```bash
git clone https://code.dbis-pro1.fernuni-hagen.de/pub-access/data-engineering-infrastructure.git \
data-engineering-infrastructure.git
```

Change to the cloned directory

```bash
cd data-engineering-infrastructure.git 
```

Starting the cluster

```bash
docker-compose up
```

> *NOTE:* To run in background use: `docker-compose up -d`

Place your files (jupyter notebooks, etc.) under the *workspace/* folder


**WebUI-URL's:**

- Jupyter-Notebook: [**127.0.0.1:8888**](http://127.0.0.1:8888)
- Hadoop Resource-Manager: [**127.0.0.1:8088**](http://127.0.0.1:8088)

