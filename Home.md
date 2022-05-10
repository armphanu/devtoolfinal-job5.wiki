# Flow ค้นหาหลักสูตรปริญญาโท
  * ### User flow
     ![User flow](https://media.discordapp.net/attachments/942379736447991810/973480168276492308/unknown.png?width=1106&height=151)
     > เริ่มจากผู้ใช้เข้าเว็ปไซต์มาแล้วทำการเลือกโครงการคณะหรืออื่นๆตามที่สนใจระบบจะทำการค้นหาคณะที่เปิดรับสมัครตามที่ผู้ใช้ต้องการ
     * ตอนนี้ระบบค้นหาได้จากโครงการเพียงอย่างเดียว
  * ### UI flow
     ![UI flow](https://cdn.discordapp.com/attachments/942379736447991810/973519316458811432/unknown.png)
     * หน้าหลักจะมีdropdown ให้เลือกในหมวดหมู่ต่างๆที่ต้องการค้นหา
   
     ![UI flow](https://cdn.discordapp.com/attachments/942379736447991810/973519387585830932/unknown.png)
     * ระบบจะแสดงประกาศรับสมัครตามที่ค้นหาถ้าไม่ได้ค้นหาระบบจะแสดงข้อมูลทั้งหมด
  * ### Acceptance test
   | case no | case name | case description |input|expected result |
   |------------- |------------- |------------- |------------- |------------- |
   | 1  |show success|ระบบแสดงผลการค้นหา|รับเข้าเทอม 1/2565 คณะเทคโนโลยีการเกษตร(โครงการแววนวัตกร)|หน้า home แสดงประกาศรับสมัตรของคณะที่เราค้นหาได้ถูกต้อง|
   | 2  |show fail|ระบบแสดงผลการค้นหาผิด|รับเข้าเทอม 1/2565 คณะเทคโนโลยีการเกษตร(โครงการแววนวัตกร)|ระบบแสดงประกาศของคณะที่ไม่ได้ค้นหา
 * ### Technical
    ### Frontend
    ![Frontend](https://cdn.discordapp.com/attachments/942379736447991810/973524134858461224/unknown.png)
    ### Backend
    ![Backend](https://cdn.discordapp.com/attachments/942379736447991810/973525383125274624/unknown.png)

   ### Database 
    * ใช้mongodbในการเก็บข้อมูลของpost
    ```javascript
    [{
      course: String,
      plan: String,
      time: String,
      year:String,
      round:String,
      program:String,
      faculty:String,
      date: String
    }]
    ```
   > สามารถดู data ที่ใช้ทั้งหมดได้ในไฟล์ database.json


 