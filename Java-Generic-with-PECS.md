# Java Generic with PECS
* PECS(Producer Extends, Consumer Super)
* Producer -> Read
* Consumer -> Write
* T -> Read and Write

## Summary
Responsibility | Syntax | short description
-- | -- | --
อ่านข้อมูลออกมา (Producer) | ? extends T | Read Only
เพิ่มข้อมูลเข้าไป (Consumer) | ? super T | Write Only
ทั้งอ่านและเขียน | T (ไม่ใช้ wildcard) | Read + Write