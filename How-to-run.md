## Instructions on how to run the project
The entire code for the frontend and the microservices is packaged into Docker containers which makes running the program really simple.

### Things needed to run
- Docker installed on the device. Docker is needed to run the containers.
- docker-compose to run or pull the images, as the images need specific configurations, use the provided `docker-compose.yml` file.

### Using the Github repo
- Clone the Github repo.
- Navigate to the `src` folder.
- Use the `docker-compose build` to build the docker images followed by `docker-compose up` to run the images.
- Navigate to `localhost:8080` to access the web app.

### Using Docker Hub
- Be logged in to Docker Hub on your device.
- Navigate to the `src` folder.
- Use the `docker-compose pull` to pull the docker images followed by `docker-compose up` to run the images.
- Navigate to `localhost:8080` to access the web app.

### Notes on testing
## Testing Backend
- use the `requirements.txt` file to install all the dependencies needed.
- use the command `python -m pytest` in the folder for individual microservices to test the microservices. For example to test `blockchain` go to the `src/backend/blockchain` folder and use the command.
- you can also use `run_tests.py` file on windows to run all the tests and get the code coverage.

## Testing Frontend
- As some frontend state is shared across the browser, if you are running the application make sure different users are logged in using different incognito windows.

