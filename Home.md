Setting up Spark on [Google colab notebook](https://colab.research.google.com)

> Download latest spark and un-zip it
```
!apt-get update
!apt-get install openjdk-8-jdk-headless -qq > /dev/null
!wget -q https://downloads.apache.org/spark/spark-2.4.8/spark-2.4.8-bin-hadoop2.7.tgz
!tar xf spark-2.4.8-bin-hadoop2.7.tgz
!pip install findspark
```

> Export Java and Spark home in the environment 
```
import os
oa.environ['JAVA_HOME'] = '/usr/lib/jvm/java-8-openjdk-amd64'
oa.environ['SPARK_HOME'] = '/content/spark-2.4.8-bin-hadoop2.7'
```




