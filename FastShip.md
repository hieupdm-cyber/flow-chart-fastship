# Tài liệu Giải thuật FastShip
![FastShip Flowchart](./FastShip.drawio.png)

## 1. Phân tích bài toán & Nghiệp vụ (Bước 1)

### a. Dữ liệu Đầu vào (Input)
* `D` (Số thực): Khoảng cách vận chuyển (đơn vị: km, `D > 0`).
* `W` (Số thực): Khối lượng gói hàng (đơn vị: kg, `W > 0`).
* `VIP` (Boolean): Trạng thái thành viên VIP của khách hàng (`True` hoặc `False`).

### b. Dữ liệu Đầu ra (Output)
* Thông báo `"No delivery"` nếu vượt quá phạm vi giao hàng.
* `DC` (Số nguyên): Phí vận chuyển theo khoảng cách (VNĐ).
* `WC` (Số nguyên): Phí phụ thu theo khối lượng (VNĐ).
* `Pdis` (Số thực): Tổng cước phí cuối cùng sau khi áp dụng ưu đãi (VNĐ).

### c. Các trường hợp nghiệp vụ (Business Rules)
1. **Phí khoảng cách (`DC`):**
   * `D < 5 km`: 15,000đ.
   * `5 km <= D <= 20 km`: 30,000đ.
   * `D > 20 km`: Từ chối giao hàng (`"No delivery"`), kết thúc thuật toán.
2. **Phí khối lượng (`WC`):**
   * `W < 2 kg`: 0đ (Miễn phụ thu).
   * `2 kg <= W <= 10 kg`: 10,000đ.
   * `W > 10 kg`: 50,000đ.
3. **Chính sách ưu đãi VIP (`Pdis`, với tổng phí gốc `P = DC + WC`):**
   * Khách hàng thường (`VIP = False`): Không giảm giá (`Pdis = P`).
   * Khách hàng VIP (`VIP = True`) có đơn gần và nhẹ (`D < 5` và `W < 2`): Miễn phí hoàn toàn (`Pdis = 0`).
   * Khách hàng VIP (`VIP = True`) các trường hợp còn lại: Giảm 20% tổng hóa đơn (`Pdis = P * 0.8`).

## 2. Mã giả (Pseudocode)

```text
BEGIN
    INPUT D, W, VIP

    // 1. Tính phí khoảng cách (DC)
    IF D < 5 THEN
        DC = 15000
    ELSE IF D > 20 THEN
        OUTPUT "No delivery"
        END
    ELSE
        DC = 30000
    END IF
    OUTPUT DC

    // 2. Tính phí khối lượng (WC)
    IF W < 2 THEN
        WC = 0
    ELSE IF W > 10 THEN
        WC = 50000
    ELSE
        WC = 10000
    END IF
    OUTPUT WC

    // 3. Tính tổng phí gốc (P)
    P = DC + WC

    // 4. Tính phí sau ưu đãi khách hàng VIP (Pdis)
    IF VIP == TRUE THEN
        IF D < 5 AND W < 2 THEN
            Pdis = 0
        ELSE
            Pdis = P * 0.8
        END IF
    ELSE
        Pdis = P
    END IF

    OUTPUT Pdis
END
```

---

## 3. Bảng Kiểm thử tĩnh (Trace Table / Dry-run Log)

Bảng dưới đây kiểm thử các nhánh điều kiện chính của giải thuật (đơn vị tính tiền: VNĐ):

| Test Case | Mục tiêu kiểm thử | Input (`D`, `W`, `VIP`) | `D < 5` | `D > 20` | `DC` | `W < 2` | `W > 10` | `WC` | `P = DC + WC` | `VIP == TRUE` | `D < 5 AND W < 2` | `Pdis` | Kết quả đầu ra (Output) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **TC1** | Ngoài phạm vi giao hàng (`D > 20`) | `D = 25`, `W = 3`, `VIP = False` | False | True | - | - | - | - | - | - | - | - | `"No delivery"` (Kết thúc sớm) |
| **TC2** | Khách thường, đơn gần & nhẹ | `D = 3`, `W = 1.5`, `VIP = False` | True | - | `15,000` | True | - | `0` | `15,000` | False | - | `15,000` | `DC: 15000`, `WC: 0`, `Pdis: 15000` |
| **TC3** | Khách VIP được miễn phí ship (`D < 5` & `W < 2`) | `D = 4`, `W = 1`, `VIP = True` | True | - | `15,000` | True | - | `0` | `15,000` | True | True | `0` | `DC: 15000`, `WC: 0`, `Pdis: 0` |
| **TC4** | Khách VIP được giảm 20% (đơn trung bình) | `D = 10`, `W = 5`, `VIP = True` | False | False | `30,000` | False | False | `10,000` | `40,000` | True | False | `32,000` | `DC: 30000`, `WC: 10000`, `Pdis: 32000` |
| **TC5** | Khách thường, đơn xa & nặng (`W > 10`) | `D = 15`, `W = 12`, `VIP = False` | False | False | `30,000` | False | True | `50,000` | `80,000` | False | - | `80,000` | `DC: 30000`, `WC: 50000`, `Pdis: 80000` |
| **TC6** | Giá trị biên (`D = 5`, `W = 2`, `VIP = True`) | `D = 5`, `W = 2`, `VIP = True` | False | False | `30,000` | False | False | `10,000` | `40,000` | True | False | `32,000` | `DC: 30000`, `WC: 10000`, `Pdis: 32000` |
