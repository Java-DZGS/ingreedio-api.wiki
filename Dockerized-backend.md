How to run the docker app?

# FAQ
### 1. How to update backend Docker image to the newest version?
Go to terminal or command prompt and run:
```sh
docker pull ghcr.io/java-dzgs/ingreedio-api:develop
```
Then restart Docker image so it can load new version.

### 2. How to reset MongoDB/PostgresSQL database to its default state? 
Delete volume, TODO

# Frontend devs
### 1. Generate a Personal Access Token
Generate a Personal Access Token with the `read:packages` scope from your GitHub account. Go to `Settings` > `Developer settings` > `Personal access tokens` > `Generate new token`. Set expiration time to `never`, so you don't have to recreate the token! _**Make sure to save the token as it will be displayed only once!**_

### 2. Login to Github Packages
Open your terminal or command prompt and run the following command:
```sh
docker login ghcr.io -u USERNAME -p YOUR_TOKEN
```
Replace `USERNAME` with your GitHub username and `YOUR_TOKEN` with the Personal Access Token you generated in Step 1.

### 3. Copy this `docker-compose.yml`
Copy the following `docker-compose.yml` configuration somewhere into your project directory:
```yml
version: '2'

services:
  app:
    image: 'ghcr.io/java-dzgs/ingreedio-api:develop'
    ports:
      - '8080:8080'
    container_name: app
    depends_on:
      - postgres
      - mongo
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/ingreedio
      - SPRING_DATASOURCE_USERNAME=compose-postgres
      - SPRING_DATASOURCE_PASSWORD=compose-postgres
      - SPRING_JPA_HIBERNATE_DDL_AUTO=update
      - SPRING_DATA_MONGODB_HOST=mongo
      - SPRING_DATA_MONGODB_USERNAME=compose-mongo
      - SPRING_DATA_MONGODB_PASSWORD=compose-mongo

  postgres:
    image: 'postgres:13.1-alpine'
    container_name: postgres
    ports:
      - '5431:5432'
    environment:
      - POSTGRES_USER=compose-postgres
      - POSTGRES_PASSWORD=compose-postgres
      - POSTGRES_DB=ingreedio

  mongo:
    image: 'mongo'
    container_name: mongo
    restart: always
    ports:
      - '27016:27017'
    environment:
      MONGO_INITDB_ROOT_USERNAME: compose-mongo
      MONGO_INITDB_ROOT_PASSWORD: compose-mongo

  mongo-express:
    image: 'mongo-express'
    container_name: mongo-express
    restart: always
    ports:
      - '8081:8081'
    depends_on:
      - mongo
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: compose-mongo
      ME_CONFIG_MONGODB_ADMINPASSWORD: compose-mongo
      ME_CONFIG_MONGODB_URL: mongodb://compose-mongo:compose-mongo@mongo:27017/
      ME_CONFIG_BASICAUTH: false
```

### 4. Run the image!
Navigate to the directory containing your `docker-compose.yml` file in your terminal or command prompt.
Run the following command to start the backend: 😻🐈
```sh
docker compose up
```

Congratulations! Your Docker app should now be running. You can access it at `http://localhost:8080`.

# Backend devs
For ease of use it is recommended to use IntelliJ IDEA Ultimate, which is [free for students](https://www.jetbrains.com/shop/eform/students).

### 1. Clone the Repository (Optional)
If you haven't already, you may need to clone the repository to your local machine. This step is optional if you already have the project setup. 🐈

### 2. Run the `Start in Docker` configuration.
This step involves a specific configuration within IntelliJ that automates the Docker image build and initiates Docker Compose within a Docker container. This process builds the Docker image and starts Docker Compose.

![Start in Docker run configuration](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/c0611556-c288-4794-9d54-b49a4ed4cf0a)

After initiating, the process will complete after some time:

![Finished docker composition](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/12c3f4c6-3752-4ee9-9542-99c7a982e9f3)

If you encounter any issues, please contact your DevOps specialist for assistance. 😸 

Once complete, you can test the app by navigating to `localhost:8080`. You should see a `Hello, world!` greeting :3 _**Remember to stop all Docker containers!!!**_ after verifying that it works:

![Stopping docker](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/bc4112a6-38de-43c9-a836-425d0e4a91b4)

### 3. Setup the `Application` configuration
This configuration allows you to build the app outside Docker, then inject it into Docker for debugging purposes.

Here’s how you can set it up:

![Configuration](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/820a8343-0f01-4bd7-a441-42c412b32ab0)

Change the `Run on` option to `Docker compose...`:

![Run on option](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/d668c09b-f9b5-468a-960e-8d8136ac3b9b)

In the new window, select `Service: app`

![Service: app](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/167f87b0-d9db-4048-a6f8-34d3432689f2)

Confirm the selection and complete the setup. You don't need to change anything else, so just click through the rest 😸

![Final configuration](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/e924b89c-b30a-4a97-9df3-0c5a08bd9cae)

Test the 'Application' configuration by running it. Unlike the previous setup, the app will not start on port `8080`. Instead, IntelliJ provides a new, dynamic port each time: 

![Application configuration](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/126859a6-bfb1-4632-8fb6-f7acb977ea85)

### 4. Possible error
You may run into error like this: 
![Invalid Java version](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/bcf2048b-667b-45b1-ad21-3f60ae9efe89)

This error indicates that your configured Java version is too old. 🙀 To resolve this, ensure that your Gradle configuration uses the appropriate `Project SDK`. Follow these steps:

Navigate to `Settings > Build, Execution, Deployment > Build Tools > Gradle` and check following setting:
![Gradle java](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/f69323a0-a3fb-4537-af46-74c29f9f6abb)

After that, please change the `SDK` in `Project Structure` to at least 21:
![Change version](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/9de1b0b3-791d-43bd-9d9d-9a0f2a783f03)
These steps should resolve the Java version error, allowing you to proceed with running the Docker application seamlessly. 😻

