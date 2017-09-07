Local start
java -DGOOGLE_APPLICATION_CREDENTIALS=D:\workspace\googlecloud\googlecloudpoc\config\googlecloud\CG-HSBC-PoC-484cfa11e0db.json -Dspring.profiles.active=default -jar ImportBillsService-1.0.jar

Googlecloud start
java -Dspring.profiles.active=googlecloud -jar ImportBillsService-1.0.jar
