### Requirements
1. Make sure you have docker engine installed. In terminal run the command:
`docker -v`
Expected output shall be similar to:
`Docker version 18.09.0-ce, build 4d60db472b`
If the command is not found [install docker engine][https://docs.docker.com/install/#supported-platforms].

### Installation

1.Clone the repository to a local machine

 `cd ~/`

 `git clone https://github.com/7cart/7cart.git`

2.Create docker containers

`cd ~/7cart/docker`

`docker-compose up`

3. In browser navigate to 
localhost:4200 to see the frotend
localhost:8000 to see the backend admin page