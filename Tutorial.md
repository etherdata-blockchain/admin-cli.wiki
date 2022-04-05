# 如果是Arm64
- `cd /mnt/`
- 检查存在`.env`文件
- 检查`.env`文件存在`etd_node_id` field
- 停止任何之前版本的`admin-node`, 如`docker-compose stop admin-node`
- 下载最新的cli如`wget -O cli https://github.com/etherdata-blockchain/admin-cli/releases/download/v0.4.0/etd-linux-arm64`
- `chmod 777 cli`
- `./cli --template=template id --environment=production --password=password`
- 如果需要可能要 `docker login registry.etdchain.net`
- `docker-compose up`

# 如果是amd64
- `cd /mnt/`
- 检查存在`.env`文件
- 检查`.env`文件存在`etd_node_id` field
- 停止任何之前版本的`admin-node`, 如`docker-compose stop admin-node`
- 下载最新的cli如`wget -O cli https://github.com/etherdata-blockchain/admin-cli/releases/download/v0.4.0/etd-linux-amd64`
- `chmod 777 cli`
- `./cli --template=template id --environment=production --password=password`
- 如果需要可能要 `docker login registry.etdchain.net`
- `docker-compose up`