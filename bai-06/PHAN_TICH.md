# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên
kiểu dữ liệu của batch là float vì toán tử / luôn trả về kiểu dữ liệu float
bieeuur thức chia đôi làm tròn lên ta dùng phép chia // kết hợp với cộng thêm 1 trước khi chia:
batch = (batch + 1) // 2
## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
|---|---|---|---|
| 1 | 1000 | 1000 >= 500 đúng | 500
| 2 | 500 | 500 >= 500 đúng | 250
| 3 | 250 | 250 >= 500 sai -> dừng | 250
Cách sửa điều kiện:
sửa điều kiệu từ batch >= capacity thành batch > capacity
## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt | batch |
|---|---|
| 1 |   |
 khi capacity = 0 điều kiện vòng lặp batch >= 0 nhưng do điều kiện phép chia /
 luôn tiến sát về 0 chứ không về 0 hẳn

Kiểm tra cần thêm trước vòng lặp:
thêm điều kiện kiểm tra : 
if capacity <= 0:
    return None
## 4. Số lần chia đôi theo n

| n | Số lần chia |
|---|---|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |


## 5. Vì sao là O(log n)
khi mỗi vòng lặp kích thước bài toán bị chia đôi .Nhờ giảm một nửa sau mỗi bước, 1.000.000 đơn chỉ cần chia 11 lần.
## 6. Ước lượng với 8.000.000 đơn
1.000.000 đơn cần 11 lần chia đôi, 
8.000.000 = 1.000.000 x 8 = 1.000.000 x 2^3 => từ 8.000.000 cần chia đôi thêm 3 lần
=> 11+3 = 14

