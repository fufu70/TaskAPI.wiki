# Creating a Task

Tasks allow nodes to work on specific items and help define how to start, work, and finish these specific tasks. They may ential running a specific bash script and pushing the results to a server and then cleaning up the bash script from the node. Any script that can be run on the node defines a task.

```bash
$ TASK_INSTALL_COMMAND="$(git clone https://github.com/fufu70/dissemination-of-culture-js; sudo apt-get install node)"
$ TASK_START_COMMAND="$(node index.js 5 1000 3 6 > result.txt)"
$ TASK_END_COMMAND="$(curl -i -X POST -H "Content-Type: multipart/form-data" -F "file=@result.txt" 192.168.201.71/create)"
$ curl -H "Content-Type: application/json" -X POST -d "{\"install_command\"=\"TASK_INSTALL_COMMAND\",\"start_command\"=\"TASK_START_COMMAND\",\"end_command\"=\"TASK_END_COMMAND\"}" http://task.api/task/create
```

# Requesting a Task

After creating a node you can now request tasks to allow your node to work. Simply provide the HASH_ID of the current node and you will be given a task now associated with the current node. Only this node will be able to work on the task provided.

```bash
$ curl -H "Content-Type: application/json" -X POST -d "{\"hash_id\":\"${NODE_HASH_ID}\"}" http://task.api/task/request
```