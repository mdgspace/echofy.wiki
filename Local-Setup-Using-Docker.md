1.Download and Install Docker using the following Link : https://docs.docker.com/desktop/install/linux-install/

2.Go to the root of your project directory , and in your terminal , run the following command `cp .env.example .env` , this creates a new .env file and copies the contents from .env.example

3.Put down your credentials in .env file, refer this [page](https://github.com/mdgspace/Echo/wiki/Slack-Bot-Setup)

4.run the following commands   

    docker compose build   
    docker compose up

5. You can access the application from your specified host and port