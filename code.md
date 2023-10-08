## db.php
```php
<?php
$host = 'localhost';
$user = 'root';
$password = '123456';
$name = 'docxed';

$conn = new mysqli($host, $user, $password, $name);
if ($conn->connect_error) {
    die('ไม่สามารถเชื่อมต่อฐานข้อมูลได้' . $conn->connect_error);
}
```

## index.php
```php
<?php
include './db.php';
?>
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./bootstrap-5.3.2-dist/css/bootstrap.min.css">
</head>

<body>
    <h2>ฟอร์มเพิ่มข้อมูล</h2>
    <form action="./student_actions.php" method="POST">
        <label for="firstname">ชื่อ</label>
        <input type="text" name="firstname" required> <br>
        <label for="lastname">นามสกุล</label>
        <input type="text" name="lastname" required> <br>
        <label for="email">อีเมล</label>
        <input type="email" name="email" required> <br>
        <label for="age">อายุ</label>
        <input type="number" name="age" required> <br>
        <label for="sex">เพศ</label>
        <input type="radio" name="sex" value="ชาย" required> ชาย
        <input type="radio" name="sex" value="หญิง" required> หญิง <br>
        <label for="address">ที่อยู่</label>
        <textarea name="address" required></textarea><br>
        <input type="submit" name="create" value="บันทึก">
    </form>
    <br>
    <?php
    $sql = "SELECT * FROM students";
    $students = mysqli_query($conn, $sql);
    ?>
    <table class="table table-striped">
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Age</th>
            <th>Sex</th>
            <th>Address</th>
            <th>Timestamp</th>
            <th>จัดการ</th>
        </tr>
        <?php
        foreach ($students as $student) {
        ?>
            <tr>
                <td><?= $student['id']; ?></td>
                <td><?= $student['firstname'] . ' ' . $student['lastname']; ?></td>
                <td><?= $student['email']; ?></td>
                <td><?= $student['age']; ?></td>
                <td><?= $student['sex']; ?></td>
                <td><?= $student['address']; ?></td>
                <td><?= $student['timestamp']; ?></td>
                <td>
                    <a href="./view.php?studentId=<?= $student['id']; ?>"><button class="btn btn-info btn-sm">รายละเอียด</button></a>
                    <a href="./edit.php?studentId=<?= $student['id']; ?>"><button class="btn btn-secondary btn-sm">แก้ไข</button></a>
                    <a href="./student_actions.php?delete=delete&studentId=<?= $student['id']; ?>" onclick="return confirm('คุณต้องการลบใช่หรือไม่?')"><button class="btn btn-outline-danger btn-sm">ลบ</button></a>
                </td>
            </tr>
        <?php
        }
        ?>
    </table>

    <script src="./bootstrap-5.3.2-dist/js/bootstrap.bundle.min.js"></script>
</body>

</html>
```
## student_actions.php
```php
<?php
include './db.php';

if (isset($_POST['create'])) { // เพิ่ม
    $firstname = $_POST['firstname'];
    $lastname = $_POST['lastname'];
    $email = $_POST['email'];
    $age = $_POST['age'];
    $sex = $_POST['sex'];
    $address = $_POST['address'];

    $sql = "INSERT INTO students (firstname, lastname, email, age, sex, address) VALUES ('$firstname', '$lastname', '$email', '$age', '$sex', '$address')";
    $result = mysqli_query($conn, $sql);
    if ($result) {
        echo '<script>alert("เพิ่มข้อมูลสำเร็จ"); window.location.href="./index.php";</script>';
    } else {
        echo 'เพิ่มข้อมูลไม่สำเร็จ' . $conn->error;
    }
} else if (isset($_POST['update'])) { // แก้ไข
    $firstname = $_POST['firstname'];
    $lastname = $_POST['lastname'];
    $email = $_POST['email'];
    $age = $_POST['age'];
    $sex = $_POST['sex'];
    $address = $_POST['address'];
    $studentId = $_POST['studentId'];

    $sql = "UPDATE students SET firstname='$firstname', lastname='$lastname', email='$email', age='$age', sex='$sex', address='$address' WHERE id='$studentId'";
    $result = mysqli_query($conn, $sql);
    if ($result) {
        echo '<script>alert("แก้ไขข้อมูลสำเร็จ"); window.location.href="./edit.php?studentId=' . $studentId . '";</script>';
    } else {
        echo 'แก้ไขข้อมูลไม่สำเร็จ' . $conn->error;
    }
} else if (isset($_GET['delete'])) {
    $studentId = $_GET['studentId'];

    $sql = "DELETE FROM students WHERE id='$studentId'";
    $result = mysqli_query($conn, $sql);
    if ($result) {
        echo '<script>alert("ลบข้อมูลสำเร็จ"); window.location.href="./index.php";</script>';
    } else {
        echo 'ลบข้อมูลไม่สำเร็จ' . $conn->error;
    }
}

```
## edit.php
```php
<?php
include './db.php';

$studentId = $_GET['studentId'];
$sql = "SELECT * FROM students WHERE id='$studentId'";
$result = mysqli_query($conn, $sql);
$student = $result->fetch_assoc();
?>
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./bootstrap-5.3.2-dist/css/bootstrap.min.css">
</head>

<body>
    <h2>แก้ไขข้อมูล</h2>
    <form action="./student_actions.php" method="POST">
        <label for="firstname">ชื่อ</label>
        <input type="text" name="firstname" value="<?= $student['firstname']; ?>" required> <br>
        <label for="lastname">นามสกุล</label>
        <input type="text" name="lastname" value="<?= $student['lastname']; ?>" required> <br>
        <label for="email">อีเมล</label>
        <input type="email" name="email" value="<?= $student['email']; ?>" required> <br>
        <label for="age">อายุ</label>
        <input type="number" name="age" value="<?= $student['age']; ?>" required> <br>
        <label for="sex">เพศ</label>
        <input type="radio" name="sex" value="ชาย" <?php if ($student['sex'] == 'ชาย') {
                                                        echo 'checked';
                                                    } ?> required> ชาย
        <input type="radio" name="sex" value="หญิง" <?php if ($student['sex'] == 'หญิง') {
                                                        echo 'checked';
                                                    } ?> required> หญิง <br>
        <label for="address">ที่อยู่</label>
        <textarea name="address" required><?= $student['address']; ?></textarea><br>
        <input type="hidden" name="studentId" value="<?= $student['id']; ?>">
        <input type="submit" name="update" value="แก้ไข">
    </form>

    <script src="./bootstrap-5.3.2-dist/js/bootstrap.bundle.min.js"></script>
</body>

</html>
```

## view.php
```php
<?php
include './db.php';

$studentId = $_GET['studentId'];
$sql = "SELECT * FROM students WHERE id='$studentId'";
$result = mysqli_query($conn, $sql);
$student = $result->fetch_assoc();
?>
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="./bootstrap-5.3.2-dist/css/bootstrap.min.css">
</head>

<body>
    <h2>รายละเอียดข้อมูล <?= $student['id']; ?></h2>
    <p>
        Name: <?= $student['firstname'] . ' ' . $student['lastname']; ?>
    </p>
    <p>
        Email: <?= $student['email']; ?>
    </p>

    <script src="./bootstrap-5.3.2-dist/js/bootstrap.bundle.min.js"></script>
</body>

</html>
```