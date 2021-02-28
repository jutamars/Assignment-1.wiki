**การติดตั้ง Jenkins**
1. ก่อนจะติดตั้ง Jenkins ต้องติดตั้ง Java ในเครื่องก่อน

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/1.png)

2. โหลด Jenkins มากดติดตั้ง , สร้าง Account และ Login

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/2.png)

 
**การติดตั้ง Robot framework plugin**

1.เลือก Manage Jenkins -> Manage  Plugin 

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/3.png)

2. เลือก Available -> เสิชว่า RobotFrameWork -> ติ้กถูก และกด Download now and install after restart

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/4.png)
 
3. ทำการ restart Jenkins

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/5.png)
![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/6.png)

**Jenkins สามารถ Pull code จาก GitHub ได้**
1. กด New Item
 
![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/7.png)

2. ตั้งชื่อ และ กดเลือก Freestyle project -> OK
 
![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/8.png)

3. ทำการตั้งค่า โดยกดไปที่ Source Code Management เลือก Git และ ใส่ Repository URL ของเรา ตั้งชื่อ branch เมื่อเสร็จแล้ว กด apply และ ok 

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/9.png)
 
4. จะได้ผลลัพธ์หน้าตาแบบนี้

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/10.png)

5. กด Build Now จะได้ Result ออกมา

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/Re_PullCode.PNG)

**Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่าง ๆ เช่น ภาษา Python ได้โดยอัตโนมัติ**
1. ตั้งชื่อ และ กดเลือก Pipeline -> OK
 
![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/11.png)

2. ในส่วนการตั้งค่า เลือก Advance Project Options 
ตรง Definition เลือก Pipeline script จากนั้น เลือก try sample Pipeline -> Apply + Save

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/12.png)
 
3. จะได้ผลลัพธ์หน้าตาแบบนี้

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/13.png)

4. กด Build Now จะได้ Result ออกมา

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/Re_TestPy.PNG)
 

**ติดตั้งและตั้งค่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้**
1. ตั้งชื่อ และ เลือก Freestyle project-> OK
 
![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/14.png)

2. ทำการตั้งค่า โดยกดไปที่ Source Code Management เลือก Git และ ใส่ Repository URL ของเรา ตั้งชื่อ branch เมื่อเสร็จแล้ว กด Apply และ Save 

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/15.png)
 
3. การเพิ่มคำสั่งให้ Jenkins รันการทดสอบ ให้กดที่ Build Environment -> Add build step > Execute Windows batch command 
 
![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/16.png)

4. จากนั้นเพิ่ม robot ลงในช่อง Command

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/17.png)
 
5. มุมล่างซ้าย Add post-build action เลือก Publish Robot Framework Test Results 
 
![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/18.png)

6. ทำการใส่คำสั่งแสดงผล ดังนี้

* Directory of Robot output: . 
* Output xml name: */output.xml 
* Report html name: */report.html 
* Log html name: */log.html 
* Other file to copy: *screenshot.jpg 
* Enable cache: checked Threshold for build result: 100.0 และ 100.0 
* Use threshold for critical tests only: checked
* ตามด้วย Apply + Save
 
![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/19.png)

7. ทดสอบการรันด้วยการกด Build now

![](https://github.com/jutamars/Assignment-1/blob/main/image_jenkins/20.png)
 

 
