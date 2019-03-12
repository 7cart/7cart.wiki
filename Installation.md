### Requirements
1. Check if Docker Engine is installed. In terminal run the command `docker -v`

The output shall be similar to `Docker version 18.09.0-ce, build 4d60db472b`
If the command is not found [install docker engine](https://docs.docker.com/install/#supported-platforms).

2. Check if Docker Composer is installed. In terminal run the command `docker-compose -v`

The output shall be similar to `docker-compose version 1.23.1`
If the command is not found [install docker-compose](https://docs.docker.com/compose/install/#install-compose).

### Installation
#### Linux
1.Clone the repository to a local machine

 `cd ~/`

 `git clone https://github.com/7cart/7cart.git`

2.Create docker containers

`cd ~/7cart/docker`

`docker-compose up`

3. In the browser navigate to 
localhost:4200 to see the frotend
localhost:8000 to see the backend admin page


#### Windows
1. Download zip with the source code and extract it
2. Open up a containing folder
3. Type in the address line `cmd` ->Enter
4. In the console type `docker-compose up` ->Enter
5. Wait untill you see "...Build is successful..."
6. In the browser navigate to 
localhost:4200 to see the frotend
localhost:8000 to see the backend admin page