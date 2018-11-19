## Who is this tutorial for

All good folks already familiar with docker willing to play with the clustered docker environment for the first time. It'll take approximately 30 minutes of your precious time. 

## What you’ll learn

We’ll guide you through the setup and management basics of Docker Swarm using the [Swarmpit](http://www.swarmpit.io) tool.

## Prerequisities

You’ll need the following tools installed locally in order to successfully pass the tutorial.

* Docker Community Edition  - [https://www.docker.com/get-started](https://www.docker.com/get-started)
* VirtualBox - [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

## Cluster setup

First we going to spin up a bunch of local virtual machines representing the physical nodes. Docker Swarm relies on two types of nodes - managers and workers. We’re going to create 1 manager and 2 worker nodes for the sake of simplicity (and also to save your precious hardware resources). You’re of course free to create as much nodes as you wish.

Let’s first create the nodes. The following commands will create fullblown VirtualBox images, so be patient. Each image is a [boot2docker.iso](https://github.com/boot2docker/boot2docker) with all docker goodies necessary.

`docker-machine create --driver virtualbox node1`

`docker-machine create --driver virtualbox node2`

`docker-machine create --driver virtualbox node3`

Quick check the created nodes  

`docker-machine ls`

You should see similar output as follows

[[/images/tutorial1/docker-machine-ls.png]]

Let’s continue with the setup by forming the cluster aka Docker Swarm.
For this to happen, we need to init the Swarm by creating the first manager node.

First ssh to  `node1`  

`docker-machine ssh node1`

and initialize the cluster. VirtualBox default setup put the node behind the NAT. You need to specify the public IP of your node. In our case it’s `192.168.99.100` (so be yours most probably).

`docker swarm init --advertise-addr 192.168.99.100`

[[/images/tutorial1/docker-swarm-init.png]]

The output of the command is another command, which you need to copy-paste and run on the remaining nodes. This will make them to join the initialised cluster as workers.  Let’s do it

`docker-machine ssh node2`

and run the copied command (your token is different of course)

`docker swarm join --token SWMTKN-1-13kekibfmji54pd2a2hwos2d5vrk1cbbna30r16i2iro1cx49f-3sdqqs3wh3ot6u8yq40lwmv59 192.168.99.100:2377`

Repeat the same for the `node3`.

If you ssh to the _node1_  again, you should be able to see the status of the cluster.

`docker node ls`

[[/images/tutorial1/docker-node-ls.png]]

From now on, you would be able to control the cluster using the command line. You will find out very soon how tedious task it’s. That’s where our Swarmpit and it’s beautiful web UI comes into play. It’s deployed as docker app running directly in the cluster. Installation is thus easy.
Stay on the `node1` and run

`git clone https://github.com/swarmpit/swarmpit`

and

`docker stack deploy -c swarmpit/docker-compose.yml swarmpit`

Check the service is installed ok and started. It might take a minute, so be patient.

`docker service ls`

And if you see the following, you’re good to go. Grab your favourite cookie as a small reward.

[[/images/tutorial1/docker-service-ls.png]]

Now it’s the right moment to make a confession. We have created a script in Swarmpit automating exactly what you’ve done so far.  But hey, it’s not bad to know what’s going on under the hood. You can find the script in [https://github.com/swarmpit/tooling](https://github.com/swarmpit/tooling) repo. For the sake of completeness, the command would be

`infrastructure/virtualbox/swarm-create.sh 1 2`

Navigate to [http://192.168.99.100:888](http://192.168.99.100:888) to view Swarmpit web UI. Note, that you can use IP of any of the created nodes eg. address [http://192.168.99.101:888](http://192.168.99.101:888) would work too. This is thanks to the `ingress` load-balancer running in you cluster by default.

## Service deployment

Let’s deploy our first own service. One of the cool Swarmpit features is the search in public but also private docker registries. Let’s spin up `topmonks/docker-napp` service. This service simply returns the id of the host the request is served from.

On the left, pick the _Services_ item. Click the _New Service_ button

[[/images/tutorial1/new-service-open.png]]

Find the _topmonks/docker-napp_ in the public repositories.

[[/images/tutorial1/new-service-find.png]]

Provide the necessary details e.g. the service name. Another interesting parameter is the number of **replicas** of the service. Note you can have as many replicas as needed. Docker swarm is trying to distribute the replicas among the cluster meaning you can have more than 1 replica on the same node. Another important detail is the setup of the port published out of the swarm. We export the container port `8080` to port `9999` .The mode will be `ingress` , so the published port `9999` will be accessible on all nodes (even those not hosting the service replica directly).

[[/images/tutorial1/new-service-details.png]]

Also note, that docker swarm can distribute the service replicas anywhere even on manager nodes. Usually you want manager nodes to be dedicated for cluster orchestration work. Use the following option to restrict the service to worker nodes only.

[[/images/tutorial1/new-service-placement.png]]

After a while you should see your service running in 2 replicas in your cluster.

[[/images/tutorial1/service-running.png]]

Try to access the service couple of times to see, how the load-balancer distributes evenly the incoming requests to target nodes within the cluster.

[[/images/tutorial1/curl-service.png]]

Here is the last task for you. Go to the Swarmpit UI and try to drain the `node3`. This action effectively causes replicas to be moved to the remaining active nodes.

[[/images/tutorial1/node-drain.png]]

Your service should be running solely on the `node2` in two replicas.

[[/images/tutorial1/service-same-node.png]]

Alright, enough for today. These were your first steps in the world of scalable services built on top of docker. Other tutorials will guide you through more advanced topics. Stay tuned.
