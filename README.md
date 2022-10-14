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

Starting the cluster (to run in background use: `docker-compose up -d`)

```bash
docker-compose up
```

> *NOTE:* Place your files (jupyter notebooks, etc.) under the `workspace/` folder


**WebUI-URL's:**

- Jupyter-Notebook: [**127.0.0.1:8888**](http://127.0.0.1:8888)
- Hadoop Resource-Manager: [**127.0.0.1:8088**](http://127.0.0.1:8088)


## Change Log

### [0.2.1](https://code.dbis-pro1.fernuni-hagen.de/pub-access/data-engineering-infrastructure/-/tree/v0.2.1) (2022-10-13)

**Bugs**

-  Variable values in the *hadoop-conf.env* file that contain other variables are now enclosed in single quotes to avoid interpretation by the host


### [0.2.0](https://code.dbis-pro1.fernuni-hagen.de/pub-access/data-engineering-infrastructure/-/tree/v0.2.0) (2022-09-30)

**Improvements**

- Support for arm64 architecture added
