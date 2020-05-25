Welcome to the ambari-vagrant wiki!

In case of error while installing Hive:

Failed to download file from http://master:8080/resources/mysql-connector-java.jar due to HTTP error: HTTP Error 404: Not Found 
Try this on the ambari server host;

sudo yum install mysql-connector-java*
ls -al /usr/share/java/mysql-connector-java.jar
cd /var/lib/ambari-server/resources/
ln -s /usr/share/java/mysql-connector-java.jar mysql-connector-java.jar


Ref: https://community.cloudera.com/t5/Support-Questions/Cannot-install-Hive-clients/td-p/228135