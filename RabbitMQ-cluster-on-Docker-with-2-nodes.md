### Download the [configuration](https://github.com/clydeu/docker/blob/master/RabbitMQ_Docker/rabbitmq.conf) file.

### Note: Make sure the ports 5672, 4369, 25672 and 8888 is not blocked by firewall.

### Node 1:

`docker run -d -h rabbit1 --name rabbitname1 -v /home/ec2-user/rabbitmq/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf -e RABBITMQ_ERLANG_COOKIE='c-is-for-cookie-thats-good-enough-for-me' -p 8888:15672 -p 5672:5672 -p 4369:4369 -p 25672:25672 --add-host rabbit2:<IP Address of node 2> rabbitmq:management`

### Node 2:

`docker run -d -h rabbit2 --name rabbitname2 -v /home/ec2-user/rabbitmq/rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf -e RABBITMQ_ERLANG_COOKIE='c-is-for-cookie-thats-good-enough-for-me' -p 8888:15672 -p 5672:5672 -p 4369:4369 -p 25672:25672 --add-host rabbit1:<IP Address of node 1> rabbitmq:management`

### Explanation
* 5672 — Port to connect to rabbitmq server.
* 8080 — Port to connect to rabbitmq management ui.
* 4369 & 25672 — Port for RabbitMQ clustering.
* Setting the erlang cookie through  RABBITMQ_ERLANG_COOKIE env properties. (Note this needs to be same for all the nodes which needs to join the cluster).
* Mounting the config file from /home/ec2-user/rabbitmq to /etc/rabbitmq (which is where RabbitMQ looks for config file by default)
* Adding the rabbit2 host entry in /etc/host through docker add-host command.

### [Queue mirroring](https://www.rabbitmq.com/ha.html) can be done by:

`docker exec rabbitname1 rabbitmqctl set_policy ha-all "*" '{"ha-mode":"all","ha-sync-mode":"automatic"}' --apply-to queues`

### Commands for monitoring

`rabbitmqctl status` - check if Rabbit is running.

`rabbitmqctl cluster_status` - check if cluster has been successful.

* Log on to the management ui also.

## Reference
* [RabbitMQ cluestering using docker](https://blogmilind.wordpress.com/2016/03/04/rabbitmq-clustering-using-docker/)