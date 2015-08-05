To get fresh jar files, please go through next steps:

1. Get source

        $ git clone https://github.com/CiscoCloud/shipped-apps.git

2. Build it with maven
    2.1 install maven (in this example, version 3.3.3 will be installed)

        $ cd
        $ wget http://apache.cp.if.ua/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz
        $ tar xzvf apache-maven-3.3.3-bin.tar.gz
        $ export PATH=$PATH:~/apache-maven-3.3.3/bin

    check maven (if install was successfull, it will show version)

        $ mvn -v

    2.2 cd to shipped-apps root directory and run:

        $ mvn clean install

3. Once built, you can just copy jar files to target cluster (or build it there via steps above, if copying impossible)
   standalone jar files:
   shipped-apps/hdfs/target/hdfs-demo-with-dependencies.jar
   shipped-apps/spark/target/spark-demo-with-dependencies.jar
   shipped-apps/cassandra/target/cassandra-demo-with-dependencies.jar
   shipped-apps/spark-cassandra/target/spark-cassandra-demo-with-dependencies.jar

4. Run demo:
    4.0 Prerequisites
    Lambda cluster has /home/centos/demos directory with all needed files to run demos. Use next steps just in case.

    **NOTE**: Currently some ips are hardcoded for lambda cluster

    export appropriate $JAVA_HOME

        $ export JAVA_HOME=/opt/mesosphere/packages/java-[Press Tab]/usr/java/

    4.1 HDFS

        $ /opt/mesosphere/bin/hadoop jar hdfs-demo-with-dependencies.jar hdfs://

    or short

        $ hadoop jar hdfs-demo-with-dependencies.jar hdfs://
      (if needed, host and port can be specified like this hdfs://localhost:50070)    

    4.2 Spark
    
    **NOTE**: Need to copy spark-demo-with-dependencies.jar to 128.107.8.171/usr/share/spark/  (it is already there so far)

        $ dcos spark run --submit-args='--class com.cisco.shippedanalytics.demos.spark.Run http://128.107.8.171/spark-demo-with-dependencies.jar'

    4.3 Cassandra
    Next command should work on regular dcos cluster

        $ $JAVA_HOME/bin/java -jar cassandra-demo-with-dependencies.jar -n cassandra-dcos-node.cassandra.dcos.mesos

    In case of given lambda cluster:

        $ $JAVA_HOME/bin/java -jar cassandra-demo-with-dependencies.jar -n 173.37.41.54

    4.4. Spark-cassandra

        $ dcos spark run --submit-args='--class com.cisco.shippedanalytics.demos.sparkcassandra.Run http://128.107.8.171/spark-cassandra-demo-with-dependencies.jar 173.37.41.54 hdfs://'

All results will be stored in hdfs:///demos

    $ hdfs dfs -ls hdfs:///demos
    You will see something like this
    hdfs
    spark
    spark-cassandra