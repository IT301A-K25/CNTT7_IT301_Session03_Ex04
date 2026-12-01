# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

Gọi `months_to_goal(1000000, 5000000, 800000)`:

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1.000.000 | `months_to_goal(1800000, 5000000, 800000)` | Lỗi `TypeError` (không trả về được) |
| 2 | 1.800.000 | `months_to_goal(2600000, 5000000, 800000)` | Lỗi `TypeError` |
| 3 | 2.600.000 | `months_to_goal(3400000, 5000000, 800000)` | Lỗi `TypeError` |
| 4 | 3.400.000 | `months_to_goal(4200000, 5000000, 800000)` | Lỗi `TypeError` |
| 5 | 4.200.000 | `months_to_goal(5000000, 5000000, 800000)` | `None` (do thiếu `return`) |
| 6 | 5.000.000 | Không gọi (đạt cơ sở `balance == goal`) | `0` |

Tầng trả về None và lý do; vì sao lỗi là TypeError:
- Tầng 5 (khi `balance = 4.200.000`) gọi tầng 6 và nhận được `0`, sau đó thực hiện phép tính `0 + 1` nhưng **quên từ khóa `return`** nên hàm kết thúc mặc định trả về `None`.
- Tầng 4 nhận được `None` từ tầng 5 và thực hiện phép cộng `None + 1`, dẫn đến lỗi `TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'`.

## 2. Điều kiện balance == goal và cơ sở đúng

- Với số dư `0đ`, mục tiêu `1.000.000đ`, góp `300.000đ`/tháng: chuỗi `balance` lần lượt là `0 -> 300.000 -> 600.000 -> 900.000 -> 1.200.000 -> ...`. Điều kiện `balance == goal` (`== 1.000.000`) **không bao giờ đúng** vì số dư nhảy từ `900.000` lên `1.200.000` (vượt qua `1.000.000`).
- Chuyện gì xảy ra: hàm tiếp tục gọi đệ quy vô hạn cho đến khi vượt giới hạn call stack của Python và báo `RecursionError`. Tương tự nếu số dư ban đầu đã lớn hơn mục tiêu (`balance > goal`).
- Sửa cơ sở: đổi điều kiện dừng thành `if balance >= goal: return 0`.

## 3. Góp 0đ: kiểm tra cần thêm

- Với mức góp `0đ` (hoặc số âm) khi `balance < goal`, `balance + monthly` không tăng lên nên lời gọi đệ quy **không tiến về cơ sở**, dẫn đến lặp vô hạn và `RecursionError`.
- Cần kiểm tra `if monthly <= 0: return None`, đặt **ngay đầu hàm** (sau khi kiểm tra `if balance >= goal: return 0`).

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

- Mục tiêu `100.000.000đ`, số dư `0đ`, góp `50.000đ/tháng` cần `2.000` tháng, tương ứng **2.001 tầng đệ quy** (từ tầng 1 ở `0đ` đến tầng 2001 ở `100.000.000đ`).
- Dù đã sửa 3 lỗi trên, Python mặc định giới hạn độ sâu call stack khoảng `1.000` tầng (`sys.getrecursionlimit()`). Khi vượt quá giới hạn này ở mức ~1.000 tầng, chương trình vẫn báo `RecursionError`.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

```python
def months_to_goal(balance, goal, monthly):
    if balance >= goal:
        return 0
    if monthly <= 0:
        return None
    months = 0
    while balance < goal:
        balance += monthly
        months += 1
    return months
```

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | $O(n)$ (mỗi tháng tốn một khung trên call stack) |
| Vòng lặp | $O(1)$ (chỉ dùng một số lượng biến cố định) |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

- Tăng `recursionlimit` chỉ nới giới hạn phần mềm của Python, **không làm tăng kích thước stack thật của hệ điều hành**. Nếu mục tiêu cần rất nhiều tháng (ví dụ hàng chục nghìn hoặc hàng trăm nghìn tháng), chương trình có thể làm tràn bộ nhớ stack và gây sập tiến trình (Segmentation Fault / Stack Overflow) mà không bắt được ngoại lệ.
- Ngoài ra, đệ quy sâu tốn $O(n)$ bộ nhớ và chậm hơn nhiều so với vòng lặp $O(1)$.

## 7. Bốn bộ dữ liệu thử và kết quả mong đợi

1. **Số dư vượt mục tiêu:** `months_to_goal(6000000, 5000000, 800000)` -> `0`
2. **Góp vượt ở tháng cuối:** `months_to_goal(0, 1000000, 300000)` -> `4`
3. **Góp 0đ:** `months_to_goal(1000000, 5000000, 0)` -> `None`
4. **Mục tiêu cần 20.000 tháng:** `months_to_goal(0, 20000000, 1000)` -> `20000`
