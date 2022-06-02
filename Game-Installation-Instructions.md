# MacOs standalone installation 

Installation steps:

1. Download Relanima_UI_MAC.zip file from project repository
2. Unzip file to local directory e.g. ~/Relanima

![image](https://user-images.githubusercontent.com/19345473/164956535-c2a21479-a18e-4b56-8136-4a02eab37d8c.png)

3. Inside terminal navigate to path where standalone application is extracted and run following command 
   `chmod -R a+xr "Relanima_UI_MAC.app/"`, this command adds permission to open the application
4. Run application e. g. by mouse double-click
5. MacOs might not open an application without adding it to allowed apps list:

![image](https://user-images.githubusercontent.com/19345473/164956810-76c9375e-2e09-4b11-97f2-385c6bd045ea.png)

6. In this case, add Relanima_UI_MAC application to allowed applications list, by clicking "Open Anyway" button

![image](https://user-images.githubusercontent.com/19345473/164957065-bb76ac48-5110-48ab-84c7-0aa952f4bb4d.png)

7. Application should start after all listed steps are done

<img width="880" alt="image" src="https://user-images.githubusercontent.com/19345473/164957186-b77c80b7-555f-4181-be2c-577d14d39b36.png">




# Windows standalone installation 

1. Download Relanima_UI_WIN.zip file from project repository

2. Unzip the file

<img width="313" alt="image" src="https://user-images.githubusercontent.com/63341852/167045349-2044c20f-4c21-4256-af86-a006ae54af87.png">

3. Choose the destination folder for the unzipped files

<img width="450" alt="image" src="https://user-images.githubusercontent.com/63341852/167045430-cd3c939f-6f5e-404e-b0f4-82f2c0731ddc.png">

4. Select Relanima application file in the folder to run the game

<img width="548" alt="image" src="https://user-images.githubusercontent.com/63341852/167045638-11482a6f-a42b-4734-83fc-5631ca780fbf.png">

# Docker (WebGL) installation

Relanima is also available as a Docker image. Docker is a software platform which allows code to be executed in a virtualized environment. You can run the WebGL version of Relanima with Docker on your own computer or in a cloud service of your choice. If you want to learn more about Docker check out these links: [Docker](https://www.docker.com/), [Wikipedia](https://en.wikipedia.org/wiki/Docker_(software)), [AWS](https://aws.amazon.com/docker/)

1. [Install Docker](https://docs.docker.com/get-docker/) if you don't have it already. Docker is available for Linux, Mac and Windows operating systems. 

2. Open a command line interface and type `docker pull relanima/relanima:latest` to download the Relanima Docker image from Docker Hub repository.

3. Type `docker run --name relanima -d -p 3000:3000 relanima/relanima` to create a Docker container named relanima and run it in a detached mode using port 3000.  In detached mode Docker container runs in the background of your command line interface. If you are running the application on your own computer you can access the game by opening your browser and typing `localhost:3000`. If you want to run the container in a cloud service and you want to connect to it over the Internet, you will need to use an HTTP or HTTPS port to open the connection to your container (HTTP uses port 80 and HTTPS uses port 443). So if you want to use HTTP use `-p 80:3000` or if you want to use HTTPS use `-p 443:3000` when running your container.

4. To stop the Docker container type `docker stop relanima`.

If you are interested in deploying the app to the cloud you should check out some tutorials [Heroku](https://devcenter.heroku.com/categories/deploying-with-docker) [Azure](https://docs.microsoft.com/en-us/azure/app-service/tutorial-custom-container?pivots=container-linux) [AWS](https://www.mobilise.cloud/deploy-docker-container-to-aws/).