Welcome to the alluxio1.8.2_wj wiki!  

wget https://downloads.alluxio.io/downloads/files/1.8.2/alluxio-1.8.2-bin.tar.gz

set java environment  
JAVA_HOME=/usr/java/jdk1.8.0_144  
JRE_HOME=/usr/java/jdk1.8.0_144/jre  
CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib  
PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin  
export JAVA_HOME JRE_HOME CLASSPATH PATH  

# Common properties  
alluxio.master.hostname=ec2-18-219-69-136.us-east-2.compute.amazonaws.com  
alluxio.underfs.address=hdfs://namenode:9000/  

workers
ip-10-0-0-66.us-east-2.compute.internal  
ip-10-0-0-230.us-east-2.compute.internal  
ip-10-0-0-202.us-east-2.compute.internal  


