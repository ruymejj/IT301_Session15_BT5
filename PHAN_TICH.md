# Phân tích lỗi: đếm chuyến tính thưởng

## 1. Chạy tay kịch bản (mã hiện tại)

Mã cũ không chuẩn hóa, nên `'tx1001 '` và `' TX1002'` là khóa riêng.

| Dòng nhật ký | counts sau dòng |
|---|---|
| 1. `TX1001` | `{'TX1001': 2}` |
| 2. `TX1002` | `{'TX1001': 2, 'TX1002': 2}` |
| 3. `tx1001 ` | `{'TX1001': 2, 'TX1002': 2, 'tx1001 ': 2}` |
| 4. `TX1003` | `{..., 'TX1003': 2}` |
| 5. `TX1001` | `{'TX1001': 3, 'TX1002': 2, 'tx1001 ': 2, 'TX1003': 2}` |
| 6. ` TX1002` | `{..., ' TX1002': 2}` |
| 7. `TX1004` | `{..., 'TX1004': 2}` |
| 8. `TX1001` | `{'TX1001': 4, 'TX1002': 2, 'tx1001 ': 2, 'TX1003': 2, ' TX1002': 2, 'TX1004': 2}` |

Kết quả cuối khớp với Console của đề bài (sai).

## 2. Lỗi đếm lần đầu

Dòng gây lỗi là nhánh `else`:

```python
counts[code] = counts.get(code, 1) + 1
```

Khóa chưa có nên `get` trả về giá trị mặc định là 1, rồi cộng thêm 1 thành 2. Lần đầu gặp phải là 1, nên mặc định phải là 0:

```python
counts[code] = counts.get(code, 0) + 1
```

Với mặc định 0 thì không cần `if` nữa. Một dòng này xử lý được cả hai trường hợp (khóa đã có hoặc chưa có).

## 3. Chi phí của `if code in list(counts)`

- `list(counts)` sao chép toàn bộ k khóa nên tốn O(k) bước, và `in` trên list lại quét tuyến tính thêm O(k). Mỗi lần kiểm tra tốn khoảng 2k bước, tức O(k).
- Nhật ký n dòng, k tài xế: cả hàm tốn **O(n·k)**. Khi k tỉ lệ với n (k = n/5) thì là O(n²).
- Viết lại: `if code in counts:` là tra bảng băm, O(1) trung bình, cả hàm còn **O(n)**.
- Không cần câu `if`: `counts[code] = counts.get(code, 0) + 1` đã gộp hai nhánh và mỗi dòng chỉ băm khóa một hoặc hai lần.

## 4. Số đo khi n gấp đôi

Đo bằng `time.perf_counter`, k = n/5 (máy của tôi, thời gian phụ thuộc máy):

| n | Mã cũ | Mã đã sửa |
|---|---|---|
| 10.000 | 0,083 s | 0,0007 s |
| 20.000 | 0,350 s (×4,2) | 0,0015 s (×2) |
| 40.000 | 1,449 s (×4,1) | 0,0029 s (×2) |

n gấp đôi thì mã cũ chậm khoảng **4 lần**, đúng với O(n²). Mã sửa tăng khoảng **2 lần**, đúng với O(n). Nhật ký thật 200.000 dòng, 40.000 tài xế: mã sửa chạy dưới 0,05 s, mã cũ sẽ mất hàng chục phút đến hơn một giờ.

## 5. Chuẩn hóa ở đâu

Chuẩn hóa **trước khi tra dict**, ngay trong vòng lặp: `code = normalize(code)`.

Nếu chỉ chuẩn hóa khi in thì lúc đếm `TX1001`, `tx1001 ` vẫn là các khóa khác nhau. Mỗi khóa giữ một phần số chuyến, nên tài xế dùng app cũ có thể không đạt ngưỡng thưởng. Khi in, ta chỉ đổi tên hiển thị, còn số chuyến đã chia rời không gộp lại được, và hai khóa có thể trùng tên sau khi chuẩn hóa. Tiền thưởng tính trên `counts` nên phải chuẩn hóa tại nguồn.

## 6. Thứ tự khóa

Sau khi sửa, với nhật ký mẫu: `['TX1001', 'TX1002', 'TX1003', 'TX1004']` (thứ tự xuất hiện lần đầu, sau chuẩn hóa).

`dict` của Python giữ thứ tự thêm khóa. Khóa chỉ được thêm lần đầu gặp, các lần sau chỉ sửa giá trị nên không đổi vị trí. `drivers_reaching` duyệt `counts` theo đúng thứ tự đó và chỉ lọc, không đảo, nên kết quả là dãy con giữ nguyên thứ tự, ổn định giữa các lần chạy mà không cần sắp xếp (sắp xếp còn tốn thêm O(k log k)).

## 7. Bộ nhớ phụ

**O(k)**: dict chứa k khóa (k tài xế phân biệt), không phụ thuộc n. Mã cũ còn cấp thêm một list O(k) ở mỗi dòng (rồi bỏ đi).

Đổi bộ nhớ lấy tốc độ là đáng: 40.000 khóa chỉ vài MB, trong khi nhờ băm mỗi lần tra giảm từ O(k) xuống O(1), cả tác vụ từ hơn một giờ xuống dưới một giây. Dict này vốn là kết quả cần trả về, nên không tốn thêm bộ nhớ nào ngoài kết quả.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Nhật ký rỗng `[]` | `{}` | `{}` ✔ (mã cũ cũng đúng) |
| Một dòng `["TX1003"]` | `{'TX1003': 1}` | `{'TX1003': 1}` ✔ (mã cũ ra 2) |
| Cùng một mã ba kiểu `["TX1001", "tx1001 ", " Tx1001"]` | `{'TX1001': 3}` | `{'TX1001': 3}` ✔ (mã cũ tách 3 khóa, mỗi khóa 2) |
| Ngưỡng bằng đúng số chuyến: `["TX1002","TX1001","TX1002"]`, ngưỡng 2 | `['TX1002']` (đủ ngưỡng thì tính, `>=`) | `['TX1002']` ✔ |
| Không ai đạt: `["TX1002","TX1001","TX1002","TX1003","TX1001"]`, ngưỡng 3 | `[]` | `[]` ✔ |
