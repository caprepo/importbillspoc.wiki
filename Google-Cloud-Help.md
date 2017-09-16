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

