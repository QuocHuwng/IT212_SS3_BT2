# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có khả năng giảng dạy trực quan và dễ hiểu cho sinh viên.

Dựa trên đoạn tài liệu về Java Garbage Collection dưới đây, hãy thực hiện các yêu cầu:

1. Tóm tắt nội dung thành một bảng so sánh giữa Young Generation và Old Generation.
2. Bảng phải gồm các tiêu chí:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của GC
3. Sau bảng so sánh, hãy tạo một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new tại Eden Space, đi qua Survivor Space và được thăng cấp lên Old Generation.
4. Trình bày ngắn gọn, dễ ghi nhớ và phù hợp cho việc ôn tập trước khi thi.

[TÀI LIỆU]
Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap...
```

## Phản hồi từ AI sau khi chạy thử prompt tối ưu

```text
# Tóm tắt Java Garbage Collection (GC)

## Bảng so sánh Young Generation và Old Generation

| Tiêu chí               | Young Generation                     | Old Generation                                                |
|------------------------|--------------------------------------|---------------------------------------------------------------|
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không chia nhỏ như Young Generation                           |
| Loại đối tượng lưu trữ | Đối tượng mới tạo và có thời gian sống ngắn | Đối tượng tồn tại lâu, sống sót qua nhiều lần GC       |
| Điều kiện kích hoạt GC | Khi Eden Space đầy sẽ kích hoạt Minor GC | Khi Old Generation đầy sẽ kích hoạt Major GC hoặc Full GC |
| Tốc độ thực thi của GC | Nhanh hơn vì chỉ quét vùng nhớ nhỏ | Chậm hơn vì phải quét vùng nhớ lớn |
| Ảnh hưởng đến hệ thống | Ít ảnh hưởng | Có thể gây Stop-the-World và làm dừng ứng dụng tạm thời |

---

## Sơ đồ ASCII mô tả vòng đời đối tượng

           new
            |
            v
      +-----------+
      |   Eden    |
      +-----------+
            |
            | Minor GC
            v
      +-----------+
      | Survivor  |
      | S0 / S1   |
      +-----------+
            |
            | Sống sót qua nhiều lần
            | Minor GC
            v
      +-----------+
      |    Old    |
      |Generation |
      +-----------+
            |
            | Major GC / Full GC
            v
       Thu hồi bộ nhớ

## Ghi nhớ nhanh

- Đối tượng mới → Eden.
- Eden đầy → Minor GC.
- Sống sót → Survivor.
- Sống sót nhiều lần → Old Generation.
- Old Generation đầy → Major GC hoặc Full GC.
- Full GC chậm hơn nhiều và có thể gây Stop-the-World.
```
