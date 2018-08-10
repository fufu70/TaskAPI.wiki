# Creating a node

Initializing information with [inxi](https://www.tecmint.com/inxi-command-to-find-linux-system-information/). Before running this command

```bash
$ NODE_SYSTEM="$(inxi -S)"
$ NODE_CPU="$(inxi -C)"
$ NODE_HARD_DISK="$(inxi -p)"
$ curl -H "Content-Type: application/json" -X POST -d "{\"system\":\"${NODE_SYSTEM}\",\"cpu\":\"${NODE_CPU}\",\"hard_disk\":\"${NODE_HARD_DISK}\"}" http://task.api/node/create
```



# Creating a node moment

After you've created your node you operate similar inxi commands to store a snapshot of how the node is doing with cpu and memory information. This way we can determine which node might soon be overloaded and delay its request to choose new task. Don't forget to include the nodes current HASH_ID when providing the snapshot.

```bash
$ NODE_CPU_USAGE="$(inxi -t c)"
$ NODE_MEMORY_USAGE="$(inxi -t m)"
$ NODE_HARD_DISK_USAGE="$(inxi -p)"
$ NODE_TEMPERATURE="$(inxi -s)"
$ NODE_WEATHER="$(inxi -w)"
$ curl -H "Content-Type: application/json" -X POST -d "{\"hash_id\":\"${NODE_HASH_ID}\",\"cpu_usage\":\"${NODE_CPU_USAGE}\",\"memory_usage\":\"${NODE_MEMORY_USAGE}\",\"hard_disk_usage\":\"${NODE_HARD_DISK_USAGE}\",\"temperature\":\"${NODE_TEMPERATURE}\",\"weather\":\"${NODE_WEATHER}\"}" http://task.api/nodemoment/create
```

