CRUD ย่อมาจากคำ 4 คำคือ (Create, Read, Update, Delete)

* C = Create หมายถึงการเพิ่มเข้ามาหรือการสร้างข้อมูลใหม่ ๆ ขึ้นมาในระบบฐานข้อมูล
* R = Read หมายถึงการสืบค้นหรือการเรียกข้อมูลขึ้นมาตรวจสอบ คำนวณหรือแสดงผลในหน้าเว็บไซต์
* U = Update หมายถึงการปรับปรุงแก้ไขข้อมูลเดิมที่มีอยู่ในระบบฐานข้อมูลอยู่แล้ว
* D = Delete หมายถึงการลบข้อมูลออกไปจากระบบฐานข้อมูล

CRUD จึงเป็นกระบวนการในการทำงานที่มีความเกี่ยวข้องกับระบบฐานข้อมูล โดยหลัก ๆ แล้วมี action อยู่ 4 อย่างด้วยกันคือการ เพิ่ม เรียกดู ปรับปรุง และลบข้อมูล

## คำสั่งเชื่อมต่อ Database
```php
<?php
$host = 'localhost';
$user = 'root';
$password = '';
$name = ''; // ชื่อ Database

$conn = new mysqli($host, $user, $password, $name);
if ($conn->connect_error) {
    die('ไม่สามารถเชื่อมต่อฐานข้อมูลได้' . $conn->connect_error);
}
```

## คำสั่ง Create ข้อมูลเข้า Database
```php
$sql = "INSERT INTO table_name (column1, column2, column3, ...) VALUES ($value1, $value2, $value3, ...)"; // สร้างคำสั่ง SQL ในการเพิ่มข้อมูล
$result = mysqli_query($conn, $sql); // สั่งให้ MySQL ทำงาน
```

## คำสั่ง Read ข้อมูลใน Database
รูปแบบเรียกข้อมูลหลายชุด
```php
$sql = "SELECT column1, column2, ... FROM table_name"; // สร้างคำสั่ง SQL ในการดึงข้อมูล
$result = mysqli_query($conn, $sql); // สั่งให้ MySQL ทำงาน
foreach ($posts as $post) { // วนลูปแสดงข้อมูลโพสต์ทั้งหมด
...
}
```
รูปแบบเรียกข้อมูลชุดเดียว
```php
$sql = "SELECT  column1, column2, ... FROM table_name WHERE condition = $condition"; // สร้างคำสั่ง SQL ในการดึงข้อมูลแบบมีเงื่อนไขด้วย
$result = mysqli_query($conn, $sql); // สั่งให้ MySQL ทำงาน
$post = $result->fetch_assoc(); // ดึงข้อมูลออกมา fetch_assoc คือ ดึงข้อมูลเป็น array 1 มิติ เช่น ['id' => 1, 'title' => 'Hello World', 'content' => '...']
```

## คำสั่ง Update ข้อมูลใน Database
```php
$sql = "UPDATE table_name SET column1=$value1, column2=$value2, ... WHERE condition = $condition"; // สร้างคำสั่ง SQL ในการอัปเดตข้อมูล
$result = mysqli_query($conn, $sql); // สั่งให้ MySQL ทำงาน
```

## คำสั่ง Delete ข้อมูลใน Database
```php
$sql = "DELETE FROM table_name WHERE condition = $condition"; // สร้างคำสั่ง SQL ในการลบข้อมูล
$result = mysqli_query($conn, $sql); // สั่งให้ MySQL ทำงาน
```

### คำสั่ง SQL เพิ่มเติม แต่หลัก ๆ ใช้แค่ CRUD(เพิ่ม แสดงผล แก้ไข ลบ)
[https://www.w3schools.com/sql/default.asp](https://www.w3schools.com/sql/default.asp)

## วิธี Import ไฟล์ .sql เข้า Database
1. สร้าง Database
2. คลิกเลือก Database ที่เราได้สร้าง
3. Drag & Drop ไฟล์ .sql มาที่หน้า Database ของเรา

![2022-12-03-20-14-01](https://user-images.githubusercontent.com/54892411/205442698-347e46b0-bac1-4827-ba35-57d14079a72a.gif)