Precondition:
   - install docker(ubuntu command `sudo apt install docker.io`)
Build:
1. Download Source Code
```bash
git clone https://github.com/eosiosg/nodeos-tps.git
git checkout develop
```
2. Build docker
```bash
cd nodeos-tps
docker build -t nodeos-tps .
```