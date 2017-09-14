### _Common Linux commands_

ls -l - For listing
cd <directory> - Change directory

sudo su - super user

## **To kill the java process**
 ps -A|grep java

 kill -9 PID
 ## **TO LIST TABLES IN POSTGRES**
 \dl

 ## **TO exit POSTGRES**
 \q

## ** To test the postgres connection**
 psql -U postgres -W

 sudo -i -u postgres - To change user

 psql db_importbills


## ** To Restart the server postgres**

 sudo service postgresql restart

## **To Start and Stop Tomcat**

Go to directory cd /opt/tomcat/bin and then do following command

sudo ./startup.sh

sudo ./stop.sh
 

