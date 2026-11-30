---
title: "Việc số hóa các văn bản thời Phục Hưng đã đi đến đâu?"
subtitle: "362 nguồn tài nguyên, 71 ngôn ngữ, 2,19 tỷ từ: bức tranh toàn cảnh của Renascor"

summary: >
  AI đang đưa dây chuyền tạo ra một ấn bản phê bình kỹ thuật số vào tầm tay của một nhà nghiên cứu đơn lẻ, và số lượng dự án sắp bùng nổ.
  Trước làn sóng ấy, cần biết những gì đã tồn tại: bằng ngôn ngữ nào, theo giấy phép nào, ở định dạng nào.
  Renascor lập danh mục 362 nguồn tài nguyên và đo lường, bằng con số, những gì còn thiếu.

date: "2026-11-30T00:00:00Z"
lastmod: "2026-11-30T00:00:00Z"

draft: false
featured: true
machine_translated: true

image:
  caption: 'Danh mục [Renascor](https://pantagrueliste.github.io/renascor/), phiên bản 1.6.0, dữ liệu tính đến ngày 29 tháng 11 năm 2026.'
  focal_point: "Top"
  placement: 2
  preview_only: false

authors:
- clement

tags:
- Nhân văn số
- Ấn bản kỹ thuật số
- TEI
- AI
- Đa ngữ
- Trực quan hóa dữ liệu

categories:
- Nhân văn số
---

Việc số hóa các văn bản thời Phục Hưng đã đi đến đâu, sau hàng chục năm của các dự án nhân văn số? Câu hỏi này ngày nay mang một tính cấp bách chưa từng có: AI đang đưa việc tạo ra một ấn bản phê bình kỹ thuật số vào tầm tay của những người không biết lập trình, với chi phí không đáng kể, và số lượng dự án sắp bùng nổ. Trước làn sóng ấy, cần biết những gì đã tồn tại: bằng ngôn ngữ nào, theo giấy phép nào, ở định dạng nào. Đó chính là công việc của [Renascor](https://pantagrueliste.github.io/renascor/).

## Những con số

Renascor ([v1.6.0](https://github.com/Pantagrueliste/renascor), dữ liệu tính đến ngày 29 tháng 11 năm 2026, [DOI 10.5281/zenodo.23345610](https://doi.org/10.5281/zenodo.23345610)) lập danh mục 362 nguồn tài nguyên kỹ thuật số bao phủ 71 ngôn ngữ, tạo thành một kho ngữ liệu gồm 224.816 văn bản và 2,19 tỷ từ. Danh mục cũng ghi lại những trường hợp bị từ chối: 85 nguồn tài nguyên bị loại, kèm lý do. Mã nguồn theo giấy phép MIT, dữ liệu theo CC0.

Ba con số tóm tắt hiện trạng:

- **53 %** số nguồn tài nguyên ở định dạng TEI/XML, định dạng biên tập đọc được bằng máy của ngành nhân văn số;
- **65 %** cung cấp API hoặc bản sao dữ liệu có thể tải về;
- **63 %** không có bất kỳ giấy phép mở nào: phần lớn thuộc bản quyền, "hỗn hợp", hoặc hoàn toàn không ghi gì.

[Atlas](https://pantagrueliste.github.io/renascor-atlas/) bổ sung cho danh mục một lớp trích xuất: 2,22 triệu lượt đề cập đến người và địa danh, rút ra từ 80 bộ sưu tập TEI của kho ngữ liệu. Ý tưởng rất đơn giản: đọc chính văn bản đã mã hóa, thay vì chỉ liệt kê nó.

## Được số hóa không có nghĩa là được in: so sánh với USTC

[Universal Short Title Catalogue](https://www.ustc.ac.uk) phản ánh thực tế của ngành in châu Âu giai đoạn 1450-1700: 3,40 triệu ấn bản, trong đó 1,22 triệu được đánh dấu là đã số hóa. Khi đối chiếu phân bố theo ngôn ngữ của nó với phân bố của kho ngữ liệu Renascor, hai thiên lệch hiện ra, và chúng trái ngược nhau.

Thiên lệch thứ nhất là sự nghiêng hẳn về tiếng Anh:

| Ngôn ngữ | Tỷ trọng trong ấn phẩm in (USTC) | Tỷ trọng số từ đã số hóa (Renascor) | Tỷ lệ |
| --- | --- | --- | --- |
| Tiếng Anh | 9,6 % | 63,6 % | 6,6× |
| Tiếng Latinh | 32,4 % | 8,8 % | 0,27× |
| Tiếng Đức | 20,6 % | 3,6 % | 0,17× |

Tiếng Anh nặng gấp 6,6 lần tỷ trọng của nó trong ấn phẩm in; tiếng Latinh chỉ nhỉnh hơn một phần tư tỷ trọng của mình. Các bộ sưu tập tiếng Anh lớn, mở và đã mã hóa, trước hết là [EEBO-TCP](https://www.textcreationpartnership.org/), một cách máy móc chiếm trọng số rất lớn.

Thiên lệch thứ hai thú vị hơn: cái đuôi dài về ngôn ngữ được đại diện vượt trội. Tiếng Ả Rập nặng gấp 466 lần tỷ trọng in của nó, tiếng Slovenia 120 lần, tiếng Ireland 73 lần, tiếng Wales 26 lần.

Trên hết, 47 ngôn ngữ trong kho ngữ liệu hoàn toàn không có một ấn bản nào trong USTC: 11.960 văn bản và 15,7 triệu từ hoàn toàn vô hình trong bảng tổng kết của ngành in. Trong đó có các ngôn ngữ bản địa châu Mỹ (Nahuatl, Zapotec, Quechua, Guaraní, Tupi, Mapudungun, Kʼicheʼ, Maya Yucatec) và các ngôn ngữ nhỏ của châu Âu: tiếng Scots (riêng nó đã 8,9 triệu từ), tiếng Cornwall, tiếng Occitan, tiếng Sardinia, tiếng Norman, tiếng Frisia.

Vậy nên kỹ thuật số không phản chiếu thứ bậc của ấn phẩm in: nó vẽ lại thứ bậc ấy ở cả hai đầu. Rất thiên về tiếng Anh ở các ngôn ngữ lớn, nó lại là người tiên phong ở nơi ngành in châu Âu chưa từng đặt chân: các bản thảo thuộc địa và các truyền thống ngôn ngữ nhỏ, được số hóa bởi những dự án chuyên biệt.

## Những gì còn thiếu, nên tập trung vào đâu

Ba điểm nghẽn, được đo lường thay vì chỉ khẳng định:

1. **Giấy phép.** 63 % số nguồn tài nguyên không mở.
2. **Truy cập bằng máy.** Trong 54 nguồn tài nguyên từ danh bạ EMR được kiểm tra, chỉ 15 có thể đọc hàng loạt. Số còn lại chặn bằng HTTP 403, thử thách Anubis, Cloudflare Turnstile hoặc xác thực: những cơ chế đã được kiểm tra và gọi tên từng cái một.
3. **Định dạng.** 47 % số nguồn tài nguyên vẫn chỉ ở dạng HTML, không có mã hóa khai thác được.

Thêm vào đó là một thách thức thứ tư: tổng hợp các thực thể có tên mà rất nhiều dự án đã mã hóa một cách riêng lẻ.

## Tại sao là bây giờ

Vì AI đang phá vỡ rào cản kỹ thuật. Những gì trước đây đòi hỏi một lập trình viên, một xưởng TEI và ngân sách dự án nay nằm trong tầm tay của một nhà nghiên cứu đơn lẻ: không phải bản thân ấn bản phê bình, vốn vẫn là công việc ngữ văn học, mà là dây chuyền tạo ra nó. Do đó trọng tâm chuyển sang việc khám phá, giấy phép và khả năng tương tác: chính xác những gì một danh mục sống cung cấp khi dựa trên một kho ngữ liệu có phiên bản, với một lớp trích xuất đọc được TEI. Từ đó có câu trả lời cho câu hỏi mở đầu: 362 nguồn tài nguyên đã được chẩn đoán, 2,19 tỷ từ, 71 ngôn ngữ, và một bản đồ về những gì còn phải làm.

Danh mục, kho ngữ liệu và Atlas đều mở: [trang web Renascor](https://pantagrueliste.github.io/renascor/), [dữ liệu trên Zenodo (CC0)](https://doi.org/10.5281/zenodo.23345610), [mã nguồn trên GitHub (MIT)](https://github.com/Pantagrueliste/renascor). Mỗi nguồn tài nguyên bị từ chối đều được ghi lại, và mọi sự chỉnh sửa đều được hoan nghênh.

**Nguồn.** Renascor v1.6.0 (trang web và `data.json`); kho GitHub (MIT); Zenodo (CC0, DOI 10.5281/zenodo.23345610); `ustc_banded_2026-07-16.csv` (USTC, 1450-1700); `corpus_master.2026-11-28.v2026.11b.sqlite`; bản dựng Atlas v2.5 (cụm máy Hypatia, St Andrews).

**Những thiên lệch đã nhận biết.** USTC chỉ đếm ấn phẩm in châu Âu, theo nhan đề; kho ngữ liệu Renascor đếm từ, kể cả bản thảo; một vài khoảng trống của USTC là do cách mã hóa ngôn ngữ (tiếng Hy Lạp cổ/hiện đại, tiếng Scots/tiếng Anh).
