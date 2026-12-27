# IT3323 – Thực hành Chương trình dịch

Bài thực hành môn Chương trình dịch (IT3323), Đại học Bách khoa Hà Nội: xây dựng từng bước trình biên dịch cho ngôn ngữ KPL bằng C.

| Thư mục | Nội dung |
|---|---|
| [Scanner](Scanner) | Phân tích từ vựng |
| [Parser](Parser) | Phân tích cú pháp |
| [Semantic_01](Semantic_01) | Phân tích ngữ nghĩa: quản lý phạm vi, bảng ký hiệu |
| [Semantic_02](Semantic_02) | Phân tích ngữ nghĩa: tương ứng kiểu |
| [CodeGen_01](CodeGen_01) | Sinh mã, phần 1 |
| [CodeGen_02](CodeGen_02) | Sinh mã, phần 2 |
| [CodeGen_03](CodeGen_03) | Sinh mã, phần 3 |

Mỗi bài gồm `code/` (mã nguồn) và `tests/` (`test/` với Parser), chứa chương trình KPL mẫu và kết quả kèm theo.

> Các bài đang trong quá trình thực hành; một số thư mục còn thiếu file hoặc chưa biên dịch được.

## Biên dịch

```bash
cd CodeGen_03/code
make
./kplc ../tests/example1.kpl output -dump
```

## Ghi công

Mã nguồn khung: © 2008 Hedspi, Hanoi University of Technology – tác giả Huu-Duc Nguyen.
