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

> Examples

### > Calculate Pi value 
```
import findspark
findspark.init('/content/spark-2.4.8-bin-hadoop2.7')
import random
from pyspark import SparkContext
sc = SparkContext(appName="EstimatePi")
def inside(p):
    x, y = random.random(), random.random()
    return x*x + y*y < 1
NUM_SAMPLES = 1000000
count = sc.parallelize(range(0, NUM_SAMPLES)).filter(inside).count()
print("Pi is roughly %f" % (4.0 * count / NUM_SAMPLES))
sc.stop()
```



