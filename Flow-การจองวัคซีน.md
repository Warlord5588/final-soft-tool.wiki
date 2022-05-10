# **Project Management Tool**

## Github

สาเหตุที่เลือกใช้เพราะ ใช้ง่าย สะดวก สามารถใช้งานได้ฟรี รวมถึงมีการแสดงข้อมูลว่าสมาชิกได้ทำการ เพิ่ม ลบ หรือ ทำการแก้ไข
ข้อมูลส่วนไหนบ้าง อีกทั้งยังรอบรับ ทั้ง Platform Window และ MacOs 

# **USER FLOW**

![image](https://user-images.githubusercontent.com/56461130/167587688-c582cac9-8568-469a-835c-c654c6c46ce3.png)

# **UI FLOW**

![image](https://user-images.githubusercontent.com/56461130/167588087-9c4aa81c-b982-429d-ba61-5cdf6b5933d2.png)

![image](https://user-images.githubusercontent.com/56461130/167579605-3c3196e1-0dd8-4ba0-952a-0805c438d3e1.png)

1. First Page : User ทำการกดจองคิวลงทะเบียนวัคซีน เพื่อไปสู่หน้าถัดไป

![image](https://user-images.githubusercontent.com/56461130/167579699-af145f7e-a2fb-419f-a94b-cc101828b3b5.png)

2. Register Page : User ทำการกรอกเบอร์โทรเพื่อขอรับรหัส OTP และหลังจากได้รับให้รอผลการลงทะเบียนภายใน 2 ชั่วโมง โดยสามารถตรวจสอบรายละเอียดต่างๆ
ในการรับวัคซีนได้จากข้อมูล

# **Acceptance Test**

![image](https://user-images.githubusercontent.com/56461130/167586317-d04fdab4-4e5b-46cf-9bd4-7e0738654743.png)

# **Technical** 

## Frontend
![image](https://user-images.githubusercontent.com/56461130/167582465-e1a2372a-0215-4a02-b365-f48d470f071c.png)

* First Page
1. Design ออกแบบเพื่อให้ User เข้าใจว่าเพียงกดลงทะเบียนเพื่อไปหน้าถัดไป
2. Test ว่าสามารถกดไปหน้าถัดไปได้หรือไม่
3. Deploy การ Deploy ในส่วนของหน้า First Page จะใช้ Docker ในการ Deploy

* Register Page
1. Design ออกแบบเพื่อให้ User เข้าใจว่าเพียงกดลงทะเบียนเพื่อไปหน้าถัดไป
2. Test โดยการ Test ของหน้า Register Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า First Page จะใช้ Docker ในการ Deploy

## Backend

![image](https://user-images.githubusercontent.com/56461130/167586756-a9f5fbf3-e2b6-48ec-86d2-eeafca0b4323.png)

## Database

![image](https://user-images.githubusercontent.com/56461130/167586816-57523ab6-3df7-49ff-8360-1d9157c314a0.png)

### Register Collection Page
Field | คำอธิบาย
:---: | :---:
Telephone | เบอร์สำหรับการรับรหัส OTP
OTP Number | รหัส OTP สำหรับการลงทะเบียน