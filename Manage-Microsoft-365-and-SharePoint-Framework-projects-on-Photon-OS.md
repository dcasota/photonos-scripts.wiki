Collaboration with internal and external teams is a key factor. Utilizing Microsoft 365 promises collaboration flexibility. To life-cycle MS sharepoint sites however is time consuming.

There are some solutions on the market, most focussing on migration projects.
- Sharegate Desktop
- Kernel Migrator for Sharepoint
- Fly Migration tool from Avepoint
- Quest Migration Solution
- Dockit Migrator from Vyapin software

Without fullblown subscriptions, how to handle best onboarding/offboarding/mutations of virtual teams, files, users and the collaboration tools?

In this tooling concept project, VMware Photon OS is combined with open source cmdline tools for managing Microsoft 365 and Sharepoint Framework projects. The modules used are MS Powershell pnp.powershell and Nodejs cli-microsoft365. 


Hardware
-
- a Photon OS 4.0 bare metal or virtual machine


Installation
-
- Configure Photon OS environment to allow a specific communication port eg. port 80.
- [Dockerfile](https://github.com/dcasota/photonos-scripts/files/8530905/Dockerfile.txt)

- run
  ```
  sudo docker run -p 80:80/tcp -it $(sudo docker build -q .)
  ```

Known issues
-
- Installing the bits with ```tdnf install cli-microsoft365``` would be super easy.
- ttyd shows up with ttyd 1.6.3-2b4dbac (libwebsockets 4.2.1-unknown), it would be helpful to avoid libwebsockets culprits. There seems no package libwebsockets?
- the webconsole created with ttyd+tini doesn't seem to allow bash history. The output just is "OA" (up) and not the last bash command. Any idea how to fix this on Photon?
- Securing the docker container with a non-root user fails (permission denied) when creating the file ~/.bash_profile. I couldn't figure out why. The dockerfile had two additional entries
  ```
  RUN useradd --system cli-microsoft365-on-photon
  USER cli-microsoft365-on-photon
  ```
with a workdir specified as ```/home/cli-microsoft365-on-photon```.
- Sharegate cmdlets do not work on Linux as they need Windows assemblies of the .NET framework. [List of cmdlets](https://github.com/dcasota/photonos-scripts/files/8531084/sharegatecmdlets.csv)


Here some screenshots of a web browser window with the powershell console
-

  Connect to the powershell web console  

  ![ManageM365onPhoton](https://user-images.githubusercontent.com/14890243/163961353-9a5b686f-5d47-4400-9ca7-6f83613a8aea.png)

  Login with m365 login  

  ![Sharepoint1](https://user-images.githubusercontent.com/14890243/164022192-577dba7a-53de-4718-9752-efdbad6d6052.png)

  Create a Sharepoint Team Site  

  ![sharepoint2](https://user-images.githubusercontent.com/14890243/164022262-af4d482d-2571-46a4-a5aa-89eff0cedb8e.png)


Research web links
-
https://github.com/vmware/photon/issues/1094  
https://github.com/vmware/photon/issues/1319  
https://pnp.github.io/cli-microsoft365  
https://docs.microsoft.com/en-us/sharepoint/dev/solution-guidance/modern-experience-customizations-provisioning-sites  