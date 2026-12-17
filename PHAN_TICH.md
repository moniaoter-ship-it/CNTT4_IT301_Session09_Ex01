# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác    | \_items sau thao tác | Trả về                          |
| ------------ | --------------------- | --------------------------------- |
| Khởi tạo   | []                    | None                              |
| push("TH01") | [TH01]                | None                              |
| push("TH02") | [TH01, TH02]          | None                              |
| push("TH03") | [TH01, TH02, TH03]    | None                              |
| peek()       | [TH01, TH02, TH03]    | TH01                              |
| pop()        | [TH02, TH03]          | TH01                              |
| peek()       | [TH02, TH03]          | TH02                              |
| pop()        | [TH03]                | TH02                              |
| pop()        | []                    | TH03                              |
| peek()       | []                    | Báo lỗi list index out of range |

Thùng TH01 bị coi là thùng trên cùng, nhưng thực tế TH03 mới là thùng trên cùng.

## 2. Đỉnh ở đầu hay cuối list; push và pop

Mã hiện tại đặt đỉnh ở đầu list. Hàm push() thêm thùng vào cuối bằng append(), còn pop() lấy thùng ở đầu bằng pop(0). Hai hàm làm việc ở hai đầu khác nhau nên thứ tự lấy thùng bị sai.

Sau khi sửa, cả push() và pop() đều làm việc ở cuối list để đảm bảo thùng vào sau được lấy ra trước.

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

Với n thùng:

- Mỗi lần pop(0) phải dịch n - 1 tham chiếu.
- Lấy hết chồng phải dịch tổng cộng n(n-1)/2 tham chiếu.

Trước khi sửa:

- Một lần pop(): O(n).
- Lấy hết chồng: O(n²).

Sau khi sửa:

- Một lần pop(): O(1).
- Lấy hết chồng: O(n).

## 4. peek trên chồng rỗng

Mã cũ dùng \_items[0] nhưng không kiểm tra danh sách có rỗng hay không nên gây lỗi list index out of range.

Cách sửa là kiểm tra is_empty() trước. Nếu chồng rỗng thì báo IndexError("ngăn xếp rỗng"), nếu không thì trả về \_items[-1].

## 5. Các thứ tự lấy ra có thể với 3 thùng

Có 5 thứ tự lấy ra có thể xảy ra:

1. TH01, TH02, TH03
2. TH01, TH03, TH02
3. TH02, TH01, TH03
4. TH02, TH03, TH01
5. TH03, TH02, TH01

Thứ tự TH01, TH02, TH03 vẫn xảy ra được nếu xếp một thùng rồi lấy ngay trước khi xếp thùng tiếp theo.

## 6. Bộ dữ liệu thử

| Dữ liệu                                                | Kết quả mong đợi                                                                | Sau khi sửa |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------ |
| Chồng rỗng: []                                         | is_empty() = True, size() = 0, pop() và peek() báo IndexError("ngăn xếp rỗng") | Đúng       |
| Chồng 1 thùng: push("TH01")                            | peek() = TH01, pop() = TH01, chồng rỗng                                           | Đúng       |
| Push sau khi đã pop: push("TH01"), pop(), push("TH02") | peek() = TH02, pop() = TH02                                                         | Đúng       |
| Peek liên tiếp: push("TH01"), push("TH02")             | Cả hai lần peek() đều trả về TH02, size vẫn bằng 2                          | Đúng       |
