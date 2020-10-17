ยินดีต้อนรับเข้าสู่วิกิของ Open Online Testing System (OOTS)

### Table of Contents
- [Open Online Testing System (OOTS) Architecture](#open-online-testing-system-oots-architecture)
  - [Overview of Open Online Testing System (OOTS)](#overview-of-open-online-testing-system-oots)
  - [User Management](#user-management)
  - [Testpool Management](#testpool-management)
  - [Examination Management](#examination-management)
  - [Grading](#grading)
- [Design Patterns](#design-patterns)

## Open Online Testing System (OOTS) Architecture

### Overview of Open Online Testing System (OOTS)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ระบบ Open Online Testing System เรียกอีกชื่อว่า OOTS เป็นระบบจัดการสร้างข้อสอบ พร้อมทั้งสามารถนำไปจัดการสอบได้
โดยระบบจัดทำขึ้นนั้นมีการวาง Software Architecture เพื่อให้ง่ายต่อการเพิ่มขยายฟีเจอร์ใหม่ ๆ ในอนาคต แอปพลิเคชันถูกแยกหน้าที่รับผิดชอบเป็น 3 ส่วนหลัก ได้แก่ Basic Standard View หรือ Presentation Layer เป็นส่วนที่ติดต่อกับผู้ใช้งานระบบ, Business Applications การประมวลผลข้อมูลที่ได้มาจากผู้ใช้ เพื่อจัดเก็บหรือแสดงผลกลับไปหาผู้ใช้ และ Database Layer ที่เป็นส่วนของฐานข้อมูลสำหรับจัดเก็บข้อมูลที่ผ่านการประมวลผลจากชั้น Business Applications 
แอปพลิเคชันมีการทำงานร่วมกับ Spring Framework โดยอ้างอิงหลักการการออกแบบ 3 ข้อหลักๆ คือ SOLID Princicples, Layered Architecture และ Separation of Concerns (SoC) และมีเรื่องของความปลอดภัยซึ่งอ้างอิงจาก Standard Json Web Token (JWT) และ OAuth 2.0 
ทั้งหมดถูกวางอยู่บน Infrastructure Architecture ดังแสดงในภาพด้านล่าง

![Overview Testing System  - Step 1 Overview Components](https://user-images.githubusercontent.com/24911638/94165884-e18e7700-feb4-11ea-8ede-5ddabf24413a.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;โดยส่วนต่อไปจะเป็นการอธิบายในแต่ละโมดูลของ Business Applications
และการเข้าถึงของทุก ๆ โมดูลต้องผ่านการยืนยันตัวตนซึ่งถูกพัฒนาด้วย Spring Security


### User Management
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;หน้าที่ยืนยันตัวตนผู้ใช้ และเชื่อมโยงข้อมูลผู้ใช้จากทั้งระบบภายนอกและภายใน
![Overview Testing System  - UserManagement](https://user-images.githubusercontent.com/24911638/94165959-f834ce00-feb4-11ea-9ebf-a01791261727.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;เนื่องจากเราออกแบบระบบเพื่อให้รองรับการยืดขยายในส่วนของการยืนยันตัวตนแบบต่างๆเพิ่มมากขึ้นในอนาคต จึงมี User ที่เป็น Adapter ทำหน้าที่เป็นเหมือน Model กลาง เพื่อให้ข้อมูลจาก Provider การยืนยันตัวตนจากหลายๆเจ้า (Google , Facebook) สามารถสร้าง Token ได้โดยที่ไม่ต้องเพิ่มโค้ดในส่วนของ TokenProvider เพื่อมารองรับการเพิ่มขยายอีก


### Testpool Management
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;หน้าที่สร้างคำถาม และรวบรวมคำถามมาเป็นชุดข้อสอบ
![Overview Testing System  - TestPool](https://user-images.githubusercontent.com/24911638/94165949-f66b0a80-feb4-11ea-9b78-d26cac7e29f2.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;เพื่ออนาคตสามารถรองรับคำถามที่หลากหลายยิ่งขึ้นจึงการทำ Abstraction ของคำถามไว้ ซึ่งปัจจุบันรองรับคำถาม 2 รูปแบบ คือ แบบ Objective หรือข้อช้อยส์ และ Subjective ข้อเขียน
แล้วจึงข้อมูลคำถามมาจัดเก็บลงใน Exam ชุดข้อสอบ เพื่อพร้อมสำหรับการนำไปจัดการสอบ
Category ไว้เก็บข้อมูลเชื่อมโยงกับคำถาม หรือข้อสอบ เช่น ประเภทโปรแกรมมิ่ง, ประเภทคณิตศาสตร์, ประเภทการงานอาชีพ


### Examination Management
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;หน้าที่นำชุดข้อสอบมาใช้สร้างการสอบให้กับผู้ใช้ในระบบ
![Overview Testing System  - Examination](https://user-images.githubusercontent.com/24911638/94165930-f2d78380-feb4-11ea-944e-c7779727abdd.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;นำข้อมูลชุดข้อสอบจากโมดูล Testpool และข้อมูลผู้ใช้งานจากโมดูล User Management มาเชื่อมโยงข้อมูลถึง เพื่อสามารถระบุได้ว่าผู้ใช้นั้นตอบคำถามอะไรในข้อสอบ
อีกทั้งยังมีการวางกลยุทธ์การสอบที่หลากหลายได้ เพื่อให้แตกต่างจากข้อสอบทั่วไป เช่น สุ่มการเรียงลำดับคำถามของชุดข้อสอบ ทำให้ระบบสามารถต่อยอดไปเป็นกลยุทธ์ในการแสดงคำถามแบบอื่น ๆ ได้หากอนาคตต้องการ เช่น adaptive testing ที่คำถามจะเพิ่มระดับความยากง่ายตามคำตอบก่อนหน้าของผู้ใช้งาน


### Grading
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;หน้าที่ตรวจคำตอบของชุดข้อสอบที่ส่งเข้ามาเพื่อทำคิดคะแนนและทำรายงานผล
![Overview Testing System  - Grading Architecture](https://user-images.githubusercontent.com/24911638/94165976-fc60eb80-feb4-11ea-97bb-679dcee6aac7.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;นำข้อมูลคำตอบของผู้ใช้งานจากโมดูล Examination มาคิดคะแนนของคำตอบนั้นๆ เพื่อใช้ในการทำรีพอร์ตและนำไปแสดงผล เพื่อให้รองรับกับการทำข้อสอบที่มีหลากหลายรูปแบบ เช่น Random Strategy, Traditional Strategy จึงต้องออกแบบให้สอดคล้องกับการยืดขยายของส่วนนั้น




## Design Patterns
### Overview Design Patterns
![Overview Testing System  - Overview Design Patterns](https://user-images.githubusercontent.com/24911638/94165982-fe2aaf00-feb4-11ea-8644-152a13643b91.png)

ก่อนที่จะได้ final design ที่มีการประยุกต์ใช้ design patterns เราได้มีแบ่งขอบเขตความรับผิดชอบของระบบออกเป็น  4 ส่วน โดยอ้างอิงทฤษฎี Separation of Concerns ได้แก่ Testpool, User Management, Examination, Grading หน้าของแต่ละส่วนถูกเขียนอยู่ใน post-it สีเหลือง
ซึ่งแต่ละส่วนก็ยังต้องมีความสัมพันธ์เชื่อมถึงกันตามความต้องการของระบบ อย่างเช่น Testpool ต้องการ User เนื่องจากต้องมีการเช็คสิทธิ์ว่าบุคคลนั้น ๆ สามารถเข้ามาสร้าง/แก้ไข ชุดข้อสอบได้หรือไม่
จากนั้น design patterns ที่อยู่ใน post-it สีฟ้า ถึงจะถูกเขียนขึ้นมาหลังจากได้ข้อสรุปเรื่อง Business แล้ว
หลังจากที่เรารู้ความสัมพันธ์ในแต่ละส่วนแล้ว เราจึงลงลึกไปถึงรายละเอียดในแต่ละโมดูล ยกตัวอย่างเช่น Examination มีความต้องการให้สามารถจัดรูปแบบการสอบที่หลากหลายได้ จากความรู้และประสบการณ์ที่มีอยู่ทำให้รู้ว่า design patterns ที่เหมาะสมกับปัญหานี้คือ Strategy Design Pattern เพราะ behavior ของการสอบสามารถถูกเปลี่ยนได้ตลอดที่ระบบถูกรันอยู่ อีกทั้งยังส่งเสริมเรื่อง Open-closed จากหลักการ SOLID principle ที่เราสามารถเพิ่มเติมได้อีกหลาย ๆ strategy โดยที่ไม่จำเป็นต้องไปแก้โค้ดส่วนเดิม
สำหรับรายละเอียดการออกแบบตาม design ที่เราวางไว้ในส่วนต่าง ๆ ดังภาพที่แสดงนี้ สามารถดูตัวอย่างได้ตาม UML ซึ่งแยกตามแต่ละโมดูลในส่วนต่อไปนี้


### User Management

![Overview Testing System  - UserManagement Design Patterns](https://user-images.githubusercontent.com/22396258/94165711-b4da5f80-feb4-11ea-9bf2-7cdb72570a6b.png)

### Testpool Management

![Overview Testing System  - TestPool Architecture Design Patterns](https://user-images.githubusercontent.com/22396258/94166004-0551bd00-feb5-11ea-8f9e-1a7c1285580e.png)

### Examination Management

![Overview Testing System  - Examination Design Patterns](https://user-images.githubusercontent.com/22396258/94166057-169ac980-feb5-11ea-8702-ae5805f6d076.png)

### Grading

![Overview Testing System  - Grading Design Patterns](https://user-images.githubusercontent.com/22396258/94166192-392ce280-feb5-11ea-932d-0ce2c983e81f.png)

