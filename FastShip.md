# Tài liệu Giải thuật FastShip

## 1. Lưu đồ (Flowchart)
https://github.com/hieupdm-cyber/flow-chart-fastship/blob/main/FastShip.drawio.png
---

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

## 4 Bảo vệ

Câu 1: Vị trí đặt khối điều kiện (D > 20km hoặc If VIP)

• Với D > 20km (đặt ở đầu): Để loại sớm (Early Exit) đơn hàng vượt phạm vi phục vụ (No delivery), tránh mất công nhập khối lượng W và tính toán các bước sau một cách vô ích.
• Với If VIP (đặt ở cuối): Vì ưu đãi VIP (P * 0.8 hoặc 0đ) phụ thuộc vào tổng phí gốc P, nên bắt buộc phải tính xong DC và WC trước rồi mới kiểm tra VIP.

Câu 2: Hàng nặng đúng 10kg rẽ nhánh nào? Tại sao?

• Hướng rẽ: Rẽ vào nhánh No của điều kiện W > 10kg và nhận mức phí 10k.
• Lý do: Vì điều kiện dùng dấu lớn hơn hẳn (> 10kg) nên mốc biên 10kg thuộc nhóm tiêu chuẩn (2kg đến 10kg), đảm bảo các khoảng giá trị tách biệt hoàn toàn, không bị trùng lặp điều kiện.

Câu 3: Khác biệt giữa khối hình thoi (If) và hình chữ nhật (Tính toán) khi tính phụ thu

• Hình thoi (Decision): Dùng để xét điều kiện và rẽ nhánh (kiểm tra xem đơn có thỏa mãn mức phụ thu hay không, có 2 đầu ra Yes/No).
• Hình chữ nhật (Process): Dùng để thực hiện phép tính và gán giá trị tiền cụ thể sau khi đã chọn được nhánh (chỉ có 1 đầu ra tuần tự).
