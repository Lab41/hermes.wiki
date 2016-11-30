One of the easiest ways to run the Hermes code is to run spark in a standalone instance. The instructions below are how to get things running on a linux box in particular, but only the anaconda download would be different for a different operating system.  

In addition, there are currently both Python 2.7 and 3.5 compatible versions of the Hermes project at the current moment. Both versions work with Python 2.7, but the Python 2.7 version will not run on Python 3.5.  Both versions operate best with Spark version 2.0.

Install Anaconda

    wget https://repo.continuum.io/archive/Anaconda2-4.2.0-Linux-x86_64.sh 
    chmod +x Anaconda2-4.2.0-Linux-x86_64.sh
    ./Anaconda2-4.2.0-Linux-x86_64.sh 
    source ~/.bashrc

Install Hermes dependencies

    conda install networkx xlrd beautifulsoup4 
    pip install rdflib pyshp

Install Spark

    wget http://d3kbcqa49mib13.cloudfront.net/spark-2.0.2-bin-hadoop2.7.tgz 
    tar xzf spark-2.0.2-bin-hadoop2.7.tgz
    cd spark-2.0.2-bin-hadoop2.7

Run Spark

    PYSPARK_PYTHON=python3 bin/pyspark --master local[30] --driver-memory 8g

Execute a Hermes python script

    # Python 2 Version
    execfile("hermes.py")
    # Python 3 Version
    exec(open('hermes.py').read())