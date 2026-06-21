# BÀI TẬP VỀ NHÀ: SESSION 3 - BÀI 2
**Họ và tên:** Trần Khánh An  
**Mã sinh viên:** PTIT118  
**Tên file:** SS03_HW02_TranKhanhAn_PTIT118.md

---

## 1. NỘI DUNG PROMPT TỐI ƯU (Áp dụng 5 thành phần cốt lõi)

```text
Hãy đóng vai trò là một Giảng viên Java giàu kinh nghiệm giảng dạy trực quan. Nhiệm vụ của bạn là giúp tôi tóm tắt và hệ thống hóa tài liệu về Garbage Collection (GC) trong Java dựa trên đoạn văn bản dưới đây để phục vụ việc tự học.

Yêu cầu cụ thể về định dạng đầu ra:
1. Lập một Bảng so sánh để phân biệt rõ 2 vùng bộ nhớ: Young Generation và Old Generation. Bảng cần có các tiêu chí đánh giá sau:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của quá trình GC
2. Cung cấp một sơ đồ ASCII đơn giản để trực quan hóa đường đi của một đối tượng từ khi được khởi tạo bằng từ khóa `new` cho tới khi được thăng cấp (promoted) lên vùng Old Generation.

Tài liệu đầu vào:
"Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world)."
```

---

## 2. PHẢN HỒI TỪ AI (Kết quả chạy thử nghiệm)

```markdown
Chào em, với tư cách là một giảng viên Java, thầy/cô rất vui được giúp em hệ thống hóa lại kiến thức về Garbage Collection (GC). Tài liệu ban đầu đúng là khá nhiều chữ, nhưng nếu chúng ta chia nhỏ và trực quan hóa nó, em sẽ thấy cơ chế này rất logic và dễ nhớ!

Dưới đây là Bảng so sánh và Sơ đồ vòng đời đối tượng được thiết kế riêng cho em:

### 1. Bảng so sánh các vùng bộ nhớ trong Heap
| Tiêu chí | Young Generation (Thế hệ trẻ) | Old Generation (Thế hệ già) |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Eden Space, Survivor 0 (S0), Survivor 1 (S1) | Không chia vùng con (Một không gian duy nhất) |
| **Loại đối tượng lưu trữ** | Các đối tượng mới được tạo ra bằng `new` (tuổi thọ thường ngắn). | Các đối tượng có thời gian sống dài (đã tồn tại qua nhiều đợt dọn rác). |
| **Điều kiện kích hoạt GC** | Kích hoạt **Minor GC** khi vùng Eden Space bị đầy. | Kích hoạt **Major GC (Full GC)** khi vùng Old Generation bị đầy. |
| **Tốc độ thực thi của GC** | Rất nhanh (vì đối tượng ở đây thường chết sớm, dọn dẹp lẹ). | Chậm và tốn nhiều thời gian (phải duyệt toàn Heap, có thể gây dừng toàn bộ ứng dụng - Stop-the-world). |

---

### 2. Sơ đồ ASCII: Vòng đời của một đối tượng trong Java Heap

Dưới đây là hành trình của một đối tượng từ lúc "sinh ra" đến lúc "già đi":

```text
       [ Lệnh `new Object()` ]
                 │
                 ▼
┌──────────────────────────────────────────────┐
│             YOUNG GENERATION                 │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │               Eden Space               │  │ <--- 1. Đối tượng "sinh ra" ở đây
│  └────────────────────────────────────────┘  │
│                 │                            │
│                 │ (Khi Eden đầy -> Kích hoạt Minor GC)
│                 ▼                            │
│  ┌────────────────────────────────────────┐  │
│  │            Survivor Spaces             │  │
│  │               (S0, S1)                 │  │ <--- 2. Nếu sống sót, chuyển sang đây
│  └────────────────────────────────────────┘  │
└───────────────────────┬──────────────────────┘
                        │
                        │ 3. Sống sót qua NHIỀU đợt Minor GC 
                        │    (Đạt ngưỡng tuổi -> Được THĂNG CẤP / Promoted)
                        ▼
┌──────────────────────────────────────────────┐
│              OLD GENERATION                  │ <--- 4. Đối tượng "an hưởng tuổi già" ở đây
│                                              │
│  (Ở đây cho đến khi Old Generation đầy,      │
│   lúc đó Major GC / Full GC sẽ dọn dẹp)      │
└──────────────────────────────────────────────┘
```

**💡 Lời khuyên của giảng viên:** Em chỉ cần nhớ nguyên tắc cốt lõi: "Sống dai thì lên lão". Đối tượng sinh ra ở Eden, qua thử thách (Minor GC) thì vào Survivor, qua nhiều thử thách nữa thì thăng cấp lên Old Generation.

Hy vọng bảng tóm tắt và sơ đồ này sẽ giúp em vượt qua các thuật ngữ kỹ thuật khô khan. Chúc em học tốt và nhanh chóng master Java nhé!
```
