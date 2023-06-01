## Diagram of stack
![DojoStack](https://github.com/jataware/dojo-stack/assets/651670/33cb4fe7-cadd-4c4d-bb26-735e7aef092e)

The dojo stack is made up of multiple services that work together to provide full functionality.

The primary services in the stack are (more detailed descriptions below):

* **API** - FastAPI service that handles the majority of the data storage, and CRUD endpoints
* **ElasticSearch** - Primary datastore for the the project
* **Redis** - Used as queuing back-end for RQ which is performs data-manipulation jobs in the background, also used to cache lock and connection data for the Terminal service
* **Terminal** - (Formerly Clouseau/Claudine) Provides a SSH-like connection to the interior of a docker container that is configured to run a model. This is done by actually running the model, then annotating the parameters, configurations, outputs, and accessory (media) files.
* **UI** - 
* **RQ Worker** - 
* **Airflow** - 