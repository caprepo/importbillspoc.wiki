cloud.google.com  (You should login with a google cloud account that is authorized for the CG-HSBC-POC project)  
Go to console  

Choose Compute Engine  
Choose the VM instance  
Choose SSH to open a SSH terminal  

From $ prompt  
> sudo su -  
> cd /var/www/code/importbillspoc  
> sudo git pull  
> cd importbillsms  
> mvn clean install  
> cd target  
> This redirects the output to stdout in the same directory. The & indicates background processing  
> java -jar ImportBillsServices-1.0.jar > stdout &  
> tail -f stdout  

### **To Access visionAPi response through curl command**

curl -X GET 'localhost:8085/visionapi?command=fulltext&path=gs://poc-importbills/airwaybill.png'


**### To get the path of storage bucket**

http://BUCKET_NAME.storage.googleapis.com/OBJECT_NAME

