# Build jobs and Docker Image creation for Rancher set-up
**Rancher** is a **container management platform** build for organization that deploy container in production. Rancher make it easy to run Kubernetes everywhere, meet IT requirements, and empower DevOps teams. As containers need's docker images to start services. <br />
For creating docker image from Neuro source we use below steps*
All scripts are inside the **NeuroArtifacts** directory. This directory container below folder and files.
* **NodeBuild.sh** (To Create AdminUI tar and place it into Installer folder)
* **NeuroDatabase.sh** (To get latest DB files and place it into Installer folder)
* **ServerBuild.sh** (To get latest source and build and generate war and place it into Installer folder)
* **NeuroBuild.sh** (To run build all from source. It will execute NodeBuild.sh, Neurodatabase.sh, ServerBuild.sh and Dockerfile. It will create 3 different images of **_neuro_server:latest, neuro_ui:latest and neuro_db:latest_**)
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

## Execution:
To follow below steps to execute all scripts and create Docker images:
1. _svn checkout https://svn.persistent.co.in/svn/RBAC/CloudInfra_ <br />
   _git@source.accelerite.com:neuro/product.git_ (New format) <br />

Above command will get all source code into trunk folder and get all above mentioned scripts.

2. Move to directory NeuroArtifacts: <br />
 **_cd CloudInfra/NeuroArtifacts_**

3. Execute NodeBuild.sh file: <br />
**_bash NodeBuild.sh_** 

Above command will create 3 images of **_neuro_server:latest, neuro_ui:latest and neuro_db:latest_** <br />

To get the latest revision number of build we need to remove comment from line 24 to 27 and comment current line 30,32,34 and remove comment from 31,33,35 line number.

  
   