Install Cassandra 3.11.3 --> 

```bash
sudo apt update && sudo apt upgrade

wget http://dl.bintray.com/apache/cassandra/pool/main/c/cassandra/cassandra_3.11.3_all.deb
wget http://dl.bintray.com/apache/cassandra/pool/main/c/cassandra/cassandra-tools_3.11.3_all.deb

sudo apt install -y --fix-missing ./cassandra_3.11.3_all.deb ./cassandra-tools_3.11.3_all.deb

```