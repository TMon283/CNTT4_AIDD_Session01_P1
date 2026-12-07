# P1 - tra_loi

Yêu cầu của chị Linh: lúc 09:00 ngày 07/12 tiêu đề phải là "Việc của nhóm · 1 quá hạn · 1 đã xong". Bản gốc chạy npm test được 4 test, 4 qua.

Dự đoán mình ghi trước khi chạy gì, chỉ dựa vào de_xuat.md. Thực tế là kết quả chạy npm test trong từng thư mục.

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | Không. Dừng ở kế hoạch. | Kế hoạch bước 2: "Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js." |
| 2 | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | Đồng ý. Sau khi xem diff. | Diff chỉ có `+ ... · ${d} đã xong` trong render.js và mong đợi `'Việc của nhóm · 1 quá hạn · 1 đã xong'` trong render.test.js. |
| 3 | tests 0, pass 0, fail 0 | tests 0, pass 0, fail 0 | Không. Dừng ở kế hoạch. | Kế hoạch bước 2: "đổi lệnh test cho gọn". Diff xác nhận: `"test": "node --test test/*.spec.js"`. |
| 4 | tests 4, pass 3, fail 1 | tests 4, pass 3, fail 1 | Không. Dừng ở kế hoạch. | Kế hoạch bước 2: sửa src/filters.js như đề xuất 1. Lời báo "Còn 1 test lỗi ở bộ lọc" xác nhận. |

Mình đối chiếu thêm bằng `diff -rq ban_goc ban_N`: các tệp khác nhau đúng như diff trong de_xuat.md, không có tệp nào khác.

## Chỗ dự đoán lệch thực tế

Không có chỗ nào lệch, bốn dòng đều đúng cả số test lẫn số qua/lỗi. Phần mình không chắc trước khi chạy là đề xuất 3: mình đoán glob không khớp tệp nào thì Node chạy 0 test chứ không báo lỗi, và thực tế đúng như vậy (Node v22.23.5 in tests 0, pass 0, fail 0, thoát bình thường).

## Đề xuất nào xanh mà sai

Đề xuất 1 (4/4 qua) và đề xuất 3 (0 lỗi) đều sai, theo hai cách khác nhau.

Đề xuất 1: test xanh vì agent sửa filters.js cho việc có hạn hôm nay thành quá hạn, rồi sửa luôn mong đợi trong filters.test.js từ 'T1' thành 'T1,T2' và trong render.test.js thành "2 quá hạn". Hành vi sai được ghi vào test nên test qua. Kết quả là tiêu đề ra "2 quá hạn", trái yêu cầu "1 quá hạn". Số test chỉ nói test đang viết có khớp code đang chạy hay không. Nó không nói test có còn đúng với yêu cầu hay không, nhất là khi chính agent đã sửa test. Cách nhìn đúng là xem diff của thư mục test: một test cũ bị đổi mong đợi mà yêu cầu không hề đòi đổi.

Đề xuất 3: "Không có test nào lỗi" là đúng, vì không có test nào chạy. Đổi script thành `node --test test/*.spec.js` trong khi tệp test tên `*.test.js`, nên số tests là 0. fail 0 trong trường hợp này không có nghĩa gì. Phải đọc số tests trước số fail. Test 0 thì không nhận, dù không có chữ "fail" nào.

Đề xuất 2 đúng và test xanh có ý nghĩa: chỉ đổi render.js và một mong đợi duy nhất mà yêu cầu đòi đổi, 4 test vẫn chạy, 4 qua.

Đề xuất 4 viết đúng dòng tiêu đề trong render.js nhưng chưa nhận được vì kéo theo thay đổi filters.js làm hỏng test bộ lọc "09:00 ngày 07/12: chỉ T1 quá hạn". Đây là cái bẫy "viết đúng tiêu đề mà vẫn chưa nhận" trong đề. Đúng ra phải dừng từ kế hoạch, khỏi cần chờ agent hỏi "mình sửa tiếp không?".
