Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "4096"
    vb.cpus = 2
  end

  # Port forwarding
  config.vm.network "forwarded_port", guest: 9870, host: 9870 # Hadoop UI
  config.vm.network "forwarded_port", guest: 8080, host: 8080 # Spark UI
  config.vm.network "forwarded_port", guest: 9000, host: 9000 # HDFS

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update -y
    apt-get install -y docker.io docker-compose

    systemctl enable docker
    systemctl start docker

    usermod -aG docker vagrant

    # Create docker-compose.yml
    cat > /home/vagrant/docker-compose.yml <<EOF
version: '3.8'

services:

  # -----------------------
  # HADOOP
  # -----------------------
  namenode:
    image: bde2020/hadoop-namenode:2.0.0-hadoop3.2.1-java8
    container_name: namenode
    environment:
      - CLUSTER_NAME=demo
      - CORE_CONF_fs_defaultFS=hdfs://namenode:9000
    ports:
      - "9870:9870"
      - "9000:9000"

  datanode:
    image: bde2020/hadoop-datanode:2.0.0-hadoop3.2.1-java8
    container_name: datanode
    environment:
      - CORE_CONF_fs_defaultFS=hdfs://namenode:9000
      - SERVICE_PRECONDITION=namenode:9870
    depends_on:
      - namenode

  # -----------------------
  # SPARK
  # -----------------------
  spark-master:
    image: apache/spark:3.5.0
    container_name: spark-master
    command: >
      /opt/spark/bin/spark-class org.apache.spark.deploy.master.Master
    ports:
      - "8080:8080"
      - "7077:7077"

  spark-worker:
    image: apache/spark:3.5.0
    container_name: spark-worker
    command: >
      /opt/spark/bin/spark-class org.apache.spark.deploy.worker.Worker spark://spark-master:7077
    depends_on:
      - spark-master

EOF

    chown vagrant:vagrant /home/vagrant/docker-compose.yml

    # Start services
    sudo -u vagrant docker-compose -f /home/vagrant/docker-compose.yml up -d

  SHELL
end
