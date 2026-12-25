# Phân tích và thiết kế: hợp nhất đơn flash sale Shopee

## 1. Input / Output

| Chức năng                  | Dữ liệu nhập (kiểu)                                        | Kết quả in ra khi hợp lệ                                            | Thông báo trong các bẫy                                                                       |
| -------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Xem đơn của hai máy chủ    | Không cần nhập thêm dữ liệu                                | Danh sách đơn của máy chủ A và B, gồm thời điểm, mã đơn và số lượng | Không có                                                                                      |
| Chọn giải pháp hợp nhất    | Số lựa chọn `"1"` hoặc `"2"` (str)                         | Thông báo đang sử dụng giải pháp 1 hoặc 2                           | Nếu nhập lựa chọn khác: `Giải pháp phải là 1 hoặc 2`                                          |
| Xem danh sách đơn hợp nhất | Hai danh sách đơn hàng đã được tạo; giải pháp đang sử dụng | Danh sách đơn theo thứ tự thời gian và số phép so sánh              | Hai giải pháp phải trả về cùng kết quả; không được làm thay đổi dữ liệu ban đầu               |
| Phân bổ hàng               | Số lượng hàng trong kho (str)                              | Mã đơn và số sản phẩm được nhận; tổng số đơn được giao              | Nếu số hàng không phải số nguyên từ 1 đến 100000: `Số hàng phải là số nguyên từ 1 đến 100000` |
| Đo so sánh hai giải pháp   | Kích thước dữ liệu mặc định `(2000, 4000, 8000)`           | Bảng thời gian thực thi và số phép so sánh của hai giải pháp        | Hai máy chủ có tổng số đơn bằng n; giải pháp 2 phải xử lý dữ liệu lớn trong thời gian yêu cầu |
| Thoát                      | Lựa chọn `"6"`                                             | `Tạm biệt!`                                                         | Không có                                                                                      |

**Dữ liệu đơn hàng:** Mỗi đơn được biểu diễn bằng tuple `(thời điểm, mã đơn, số lượng)`. Hai máy chủ A và B đều có danh sách đơn đã được sắp xếp tăng dần theo thời điểm đặt hàng.

**Dữ liệu mẫu:**

- Máy chủ A có 4 đơn: SP10001, SP10004, SP10005, SP10008.
- Máy chủ B có 4 đơn: SP10002, SP10003, SP10006, SP10007.
- Tổng cộng có 8 đơn hàng.

## 2. Luồng chương trình

**Bước 1: Khởi tạo dữ liệu**

- Gọi `make_servers()` để tạo danh sách đơn hàng cho hai máy chủ.
- Mặc định lựa chọn giải pháp 2 thông qua `choose("2")`.

**Bước 2: Hiển thị menu**

Chương trình sử dụng vòng lặp `while True` để hiển thị menu và nhận lựa chọn của người dùng.

**Bước 3: Xử lý chức năng**

- Chức năng 1: Hiển thị danh sách đơn hàng của hai máy chủ.
- Chức năng 2: Cho phép người dùng chọn giải pháp 1 hoặc 2. Nếu lựa chọn không hợp lệ thì bắt lỗi và tiếp tục chương trình.
- Chức năng 3: Gọi hàm hợp nhất đang được lựa chọn, hiển thị danh sách kết quả và số phép so sánh.
- Chức năng 4: Nhập số hàng tồn kho, gọi `allocate()` để phân bổ sản phẩm theo thứ tự đơn hàng.
- Chức năng 5: Gọi `benchmark()` để đo thời gian và số phép so sánh của hai giải pháp.
- Chức năng 6: In thông báo tạm biệt và kết thúc chương trình.

**Bước 4: Kết thúc**

Nếu người dùng nhập lựa chọn không hợp lệ, chương trình hiển thị thông báo và quay lại menu chính.

## 3. Hai giải pháp: ý tưởng, hình, mã giả

### Giải pháp 1: Nối hai danh sách rồi sử dụng Merge Sort

**Ý tưởng:**

- Nối danh sách máy chủ A và máy chủ B thành một danh sách mới.
- Sử dụng thuật toán Merge Sort tự cài đặt để sắp xếp danh sách theo thời điểm đặt hàng.
- Khi hai đơn có cùng thời điểm, ưu tiên phần tử bên trái trong quá trình trộn.
- Trả về danh sách đã sắp xếp và số phép so sánh.

**Hình minh họa quá trình:**

```text
Máy chủ A:
SP10001 → SP10004 → SP10005 → SP10008

Máy chủ B:
SP10002 → SP10003 → SP10006 → SP10007

              |
              v

       Nối hai danh sách

SP10001, SP10004, SP10005, SP10008,
SP10002, SP10003, SP10006, SP10007

              |
              v

           Merge Sort

              |
              v

SP10001 → SP10002 → SP10004 → SP10005
    → SP10003 → SP10006 → SP10007 → SP10008
```

**Mã giả:**

```text
Bắt đầu merge_v1(A, B)

    Nối A và B thành danh sách mới
    Khởi tạo số phép so sánh = 0

    Hàm merge_sort(danh sách):
        Nếu danh sách có tối đa 1 phần tử:
            Trả về danh sách

        Chia danh sách thành hai nửa

        Sắp xếp đệ quy nửa trái
        Sắp xếp đệ quy nửa phải

        Trộn hai nửa:
            So sánh thời điểm của hai phần tử
            Nếu thời điểm bên trái nhỏ hơn hoặc bằng:
                Lấy phần tử bên trái
            Ngược lại:
                Lấy phần tử bên phải

            Đếm mỗi lần so sánh thời điểm

            Thêm các phần tử còn lại

        Trả về danh sách đã trộn

    Trả về danh sách đã sắp xếp và số phép so sánh

Kết thúc
```

### Giải pháp 2: Trộn trực tiếp hai danh sách đã sắp xếp

**Ý tưởng:**

Do hai máy chủ đã có danh sách đơn hàng được sắp xếp theo thời gian, không cần thực hiện lại thuật toán sắp xếp.

Sử dụng hai con trỏ để lần lượt so sánh thời điểm của hai đơn hàng:

- Nếu thời điểm của A nhỏ hơn hoặc bằng B thì lấy đơn của A.
- Nếu thời điểm của B nhỏ hơn A thì lấy đơn của B.
- Nếu một máy chủ hết đơn thì thêm toàn bộ đơn còn lại của máy chủ kia.

**Hình minh họa quá trình:**

```text
Máy chủ A:
SP10001 → SP10004 → SP10005 → SP10008
    i

Máy chủ B:
SP10002 → SP10003 → SP10006 → SP10007
    j

              |
              v

       So sánh hai con trỏ

              |
              v

SP10001 → SP10002 → SP10004 → SP10005
    → SP10003 → SP10006 → SP10007 → SP10008
```

**Mã giả:**

```text
Bắt đầu merge_v2(A, B)

    Khởi tạo danh sách kết quả rỗng
    i = 0
    j = 0
    Số phép so sánh = 0

    Trong khi A và B vẫn còn phần tử:
        Tăng số phép so sánh

        Nếu thời điểm A[i] nhỏ hơn hoặc bằng B[j]:
            Thêm A[i] vào kết quả
            Tăng i
        Ngược lại:
            Thêm B[j] vào kết quả
            Tăng j

    Thêm các phần tử còn lại của A
    Thêm các phần tử còn lại của B

    Trả về danh sách kết quả và số phép so sánh

Kết thúc
```

## 4. Số phép so sánh; tính ổn định của giải pháp 1

### Số phép so sánh trên dữ liệu mẫu

Với 8 đơn hàng trong hai máy chủ, kết quả kiểm tra:

| Giải pháp                    | Số phép so sánh |
| ---------------------------- | --------------: |
| Giải pháp 1 - Merge Sort     |              15 |
| Giải pháp 2 - Trộn trực tiếp |               7 |

Giải pháp 1 phải chia và trộn lại toàn bộ danh sách nên cần nhiều phép so sánh hơn.

Giải pháp 2 chỉ cần so sánh hai phần tử đầu tiên chưa được xử lý của hai máy chủ. Khi một máy chủ hết đơn, các đơn còn lại được thêm trực tiếp mà không cần so sánh.

### Tính ổn định của giải pháp 1

Khi hai đơn hàng có cùng thời điểm, đơn của máy chủ A phải được ưu tiên trước máy chủ B.

Giải pháp 1 đảm bảo yêu cầu này nhờ hai yếu tố:

**Thứ nhất: Thứ tự nối danh sách**

Danh sách A được nối trước danh sách B:

```python
orders = server_a + server_b
```

Vì vậy, các đơn của A nằm trước các đơn của B khi có cùng thời điểm.

**Thứ hai: Tính ổn định khi trộn**

Trong hàm trộn của Merge Sort:

```python
if left[i][0] <= right[j][0]:
    result.append(left[i])
```

Khi thời điểm bằng nhau, phần tử bên trái được chọn trước.

Do đó, thứ tự tương đối của các đơn cùng thời điểm được giữ nguyên. Các đơn của A sẽ đứng trước các đơn của B.

### Độ phức tạp

| Giải pháp   | Độ phức tạp thời gian | Bộ nhớ phụ |
| ----------- | --------------------- | ---------- |
| Giải pháp 1 | O(n log n)            | O(n)       |
| Giải pháp 2 | O(n)                  | O(n)       |

Trong đó n là tổng số đơn hàng của hai máy chủ.

## 5. So sánh 5 tiêu chí và số đo

| Tiêu chí         | Giải pháp 1                                                              | Giải pháp 2                                                   |
| ---------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------- |
| Tốc độ           | Chậm hơn do phải sắp xếp lại toàn bộ danh sách bằng Merge Sort           | Nhanh hơn vì chỉ duyệt qua hai danh sách một lần              |
| Bộ nhớ           | Cần danh sách nối và các danh sách trung gian trong quá trình Merge Sort | Cần danh sách kết quả mới, không cần chia và sắp xếp lại      |
| Độ dễ đọc        | Có nhiều bước đệ quy và trộn danh sách                                   | Dễ hiểu hơn với hai con trỏ và các vòng lặp                   |
| Dễ bảo trì       | Phải quản lý thêm logic chia, sắp xếp và trộn                            | Logic đơn giản, dễ kiểm tra và chỉnh sửa                      |
| Phù hợp bối cảnh | Phù hợp khi dữ liệu đầu vào chưa được sắp xếp                            | Phù hợp khi hai máy chủ đã có danh sách đơn hàng được sắp xếp |

**Số đo thực nghiệm:**

Điền kết quả thực tế sau khi chạy `python main.py`, chọn chức năng 5 hoặc chạy `benchmark()`.

| Số đơn (n) | Giải pháp 1 (ms) | Giải pháp 2 (ms) | So sánh 1 | So sánh 2 |
| ---------: | ---------------: | ---------------: | --------: | --------: |
|       2000 |              ... |              ... |       ... |       ... |
|       4000 |              ... |              ... |       ... |       ... |
|       8000 |              ... |              ... |       ... |       ... |

Phiên bản Python, máy đo: Python 3.14.5, máy tính Windows x64 (bổ sung tên CPU nếu cần).

_Lưu ý: Thời gian thực thi có thể thay đổi theo cấu hình máy tính và môi trường chạy. Số phép so sánh được lấy trực tiếp từ kết quả của chương trình._

## 6. Lựa chọn

Sau khi phân tích hai giải pháp, lựa chọn giải pháp 2 làm phương án mặc định cho hệ thống hợp nhất đơn flash sale Shopee.

Nguyên nhân:

- Hai máy chủ đã có danh sách đơn hàng được sắp xếp theo thời gian.
- Giải pháp 2 tận dụng được thứ tự có sẵn của dữ liệu.
- Độ phức tạp thời gian O(n), thấp hơn O(n log n) của giải pháp 1.
- Số phép so sánh trên dữ liệu mẫu chỉ là 7, trong khi giải pháp 1 cần 15 phép.
- Phù hợp với yêu cầu xử lý số lượng lớn đơn hàng trong thời gian ngắn.

Tuy nhiên, giải pháp 1 vẫn có thể sử dụng khi dữ liệu từ các máy chủ chưa được sắp xếp theo thời gian. Khi đó, cần sắp xếp lại toàn bộ danh sách trước khi sử dụng để phân bổ hàng.

**Kết luận:** Giải pháp 2 phù hợp hơn với bối cảnh bài toán vì hai máy chủ đã cung cấp dữ liệu được sắp xếp sẵn. Giải pháp 1 vẫn có giá trị trong trường hợp dữ liệu đầu vào chưa có thứ tự.
