## Instructions on how to run the project
The entire code for the frontend and the microservices is packaged into Docker containers which makes running the program really simple.

### Project Dependencies
- Docker installed on the device. Docker is needed to run the containers.
- docker-compose to run or pull the images. As the images need specific configurations, use the provided `docker-compose.yml` file.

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
- The Nginx reverse proxy will be hosted on port 80 of the localhost. So any request to the microservices can be made using `localhost\{microservice_name}\{route}`

## Notes on testing
### Testing Backend
- use the `requirements.txt` file to install all the dependencies needed.
- use the command `python -m pytest` in the folder for individual microservices to test the microservices. For example to test `blockchain` go to the `src/backend/blockchain` folder and use the command.
- you can also use `run_tests.py` file on windows to run all the tests and get the code coverage.

### Testing Frontend
- As some frontend state is shared across the browser if you are running the application and you want to have two different users logged in at once, at least one of these sessions **must** be in an incognito mode window/tab. Unintended functionality will occur if at least one user is not in an incognito tab. 
- To run the frontend acceptance tests, navigate to the `frontend` directory within the repo in your terminal. Then, run `npm run test:e2e`. A cypress window will open. To run and watch all tests, click the "run 14 integration tests" button.  

