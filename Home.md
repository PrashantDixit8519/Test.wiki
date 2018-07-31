# Build jobs and Docker Image creation for Rancher set-up
**Rancher** is a container management platform build for organization that deploy container in production. Rancher make it easy to run Kubernetes everywhere, meet IT requirements, and empower DevOps teams. As containers need's docker images to start services.
For creating docker image from Neuro source we use below steps*
All scripts are inside the **NeuroArtifacts** directory. This directory container below folder and files.
* **NodeBuild.sh** (To Create AdminUI tar and place it into Installer folder)
* **NeuroDatabase.sh** (To get latest DB files and place it into Installer folder)
* **ServerBuild.sh** (To get latest source and build and generate war's and place it into Installer folder)
* **NeuroBuild.sh** (To run build all from source. It will execute NodeBuild.sh, Neurodatabase.sh, ServerBuild.sh and Dockerfile. It will create 3 different images of neuro_server:latest, neuro_ui:latest and neuro_db:latest)
* StartUpScript
  * **UpdateNeuroUIConfig.sh** (Script is used for updating Neuro UI Configure file with latest instance configuration)
  * **UpdateServerConfig.sh** (Script is used for updating Neuro Servers configuration files with latest instance configuration)
* Installer (Directory for holding all wars, Neuro UI and latest DB scripts)
* dockerfile (Files for creating Docker images)
  * NeuroDB
    * **Dockerfile** (File used for creating neuro_db:latest docker image)
  * NeuroUI
    * **Dockerfile** (File used for creating neuro_ui:latest docker image)
  * NeuroServer
    * **Dockerfile** (File used for creating neuro_server:latest docker image)