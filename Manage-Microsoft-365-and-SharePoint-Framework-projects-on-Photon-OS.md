In engineering companies the collaboration with external partners is a key factor. To life-cycle sharepoint sites or to manage projects in Microsoft 365, there are some solutions Sharegate, Avepoint, etc. on the market.

In this project, VMware Photon OS is combined with open source cmdline tools for managing Microsoft 365 and Sharepoint Framework projects.
The modules used are MS Powershell pnp.powershell and Nodejs cli-microsoft365.


Hardware
-
- a Photon OS 4.0 bare metal or virtual machine


Installation
-
- Configure Photon OS environment to allow a specific communication port eg. port 80.
- [Dockerfile](https://github.com/dcasota/photonos-scripts/files/8511322/Dockerfile.1.txt)
- run
  ```
  sudo docker run -p 80:80/tcp -it $(sudo docker build -q .)
  ```
- Here a screenshot of a web browser window with the powershell console.
  ![ManageM365onPhoton](https://user-images.githubusercontent.com/14890243/163961353-9a5b686f-5d47-4400-9ca7-6f83613a8aea.png)

