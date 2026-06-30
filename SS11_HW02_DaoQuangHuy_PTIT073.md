# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## I. Phân Tích Lỗ Hổng của Prompt Thô Sơ Hiện Tại

### Prompt Cũ:
```
"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"
```

### Lỗ Hổng Chi Tiết:

| Vấn Đề | Mô Tả | Hậu Quả |
|--------|-------|---------|
| **Thiếu vai trò (Role)** | Không ghi "Senior Developer" hay "Business Analyst" | AI trả về comment chung chung, không sâu sắc |
| **Mục tiêu mơ hồ** | "Giải thích" quá rộng, không ghi rõ "reverse-engineer logic" | AI tập trung rút gọn code thay vì hiểu logic |
| **Không có Context nghiệp vụ** | Không nói "đây là hàm tính chiết khấu trong E-commerce" | AI không biết mapping: b=1→Silver, b=2→Gold |
| **Ràng buộc chết yểu** | Không nêu yêu cầu comment, format Javadoc, inline explanation | Output không chuẩn, comment lẻ tẻ |
| **Format không rõ ràng** | Không yêu cầu Javadoc hay inline comment cụ thể | AI trộn lẫn comment style, khó đọc |
| **Biến số vô nghĩa** | Không giải thích a, b, c là gì trong ngữ cảnh | AI phải đoán, dễ sai lệch với business rule |

### Kết Quả Thực Tế Khi Dùng Prompt Cũ:

```
AI sẽ trả về comment như:
  // Calculate discount
  int discount = (int) (a * 0.1);  // Wrong! Too generic
  
Thay vì:
  // Calculate discount percentage based on membership tier
  // b=1 (Silver): 10%, b=2 (Gold): 20%
  int discountPercent = membershipTier == 1 ? 10 : 20;
```

---

## II. Prompt Tối Ưu Mới - Áp Dụng Đầy Đủ 5 Thành Phần

### Prompt Tối Ưu:

```
Đóng vai Business Systems Analyst và Senior Java Developer.

Mục tiêu: Reverse-engineer đoạn code tính chiết khấu cũ, giải thích logic nghiệp vụ, 
và sinh chuẩn Javadoc + inline comment để bảo trì.

Ngữ cảnh: Hàm này nằm trong hệ thống E-commerce TechShop, đã được developer cũ viết 
nhưng không có document. Cần hiểu logic để sửa bug và tối ưu về sau.

Ràng buộc:
- Ánh xạ biến: a = "tổng giá trị đơn hàng (VNĐ)", b = "loại khách hàng" 
  (b=1 là Silver tier, b=2 là Gold tier, các giá trị khác xem như Regular)
- c = "mã voucher freeship" (nếu có = true, nếu không = false)
- Logic chiết khấu: Silver (b=1) → 10%, Gold (b=2) → 20%, 
  freeship (c=true) → +5% voucher, không stack (lấy max)
- Sinh Javadoc chuẩn JavaDoc (param, return, example)
- Thêm inline comment cho các dòng phức tạp (logic điều kiện, phép tính)
- Đặt lại tên hàm và biến thành camelCase rõ nghĩa
- Giải thích dòng logic khó hiểu nào (vì sao phải min/max, tại sao phải convert)

Định dạng output:
- CHỈ trả về mã Java đã comment đầy đủ trong code block, không có giải thích văn bản
- Nếu có phần code cũ không rõ, hãy thêm TODO comment giải thích không chắc chắn
```

---

## III. Chạy Thử Prompt với AI - Kết Quả Trả Về

### Đoạn Code Cũ (input):

```java
public static double cD(double a, int b, boolean c) {
    double discount = 0.0;
    if (b == 1) {
        discount = a * 0.1;
    } else if (b == 2) {
        discount = a * 0.2;
    }
    
    if (c) {
        discount = discount + (a * 0.05);
    }
    
    if (discount > a * 0.3) {
        discount = a * 0.3;
    }
    
    return discount;
}
```

### Mã Nguồn Sau Refactor với Javadoc & Comment (Output AI):

```java
/**
 * Calculates the final discount amount for an e-commerce order.
 * 
 * This method applies membership tier discounts and freeship vouchers,
 * ensuring the total discount doesn't exceed 30% of order value.
 * 
 * Business Logic:
 * - Silver tier (membershipTier=1): 10% discount
 * - Gold tier (membershipTier=2): 20% discount
 * - Regular tier (other values): no discount
 * - Freeship voucher (hasFreeshipsVoucher=true): additional 5% discount
 * - Maximum discount cap: 30% of order value
 * 
 * @param orderTotalAmount Total value of the order in VNĐ
 * @param membershipTier Customer membership tier (1=Silver, 2=Gold, other=Regular)
 * @param hasFreeshipsVoucher Whether customer has an active freeship voucher (true/false)
 * 
 * @return Final discount amount in VNĐ after applying tier + voucher + cap
 * 
 * @example
 * calculateDiscount(1000000.0, 1, false) → 100000.0 (10% Silver discount)
 * calculateDiscount(1000000.0, 2, true) → 250000.0 (20% + 5% = 25%, capped at 30%)
 * calculateDiscount(1000000.0, 3, true) → 50000.0 (0% tier + 5% voucher)
 */
public static double calculateDiscount(double orderTotalAmount, int membershipTier, boolean hasFreeshipsVoucher) {
    double finalDiscount = 0.0;
    
    // Apply membership tier discount
    if (membershipTier == 1) {
        // Silver tier: 10% discount on order total
        finalDiscount = orderTotalAmount * 0.1;
    } else if (membershipTier == 2) {
        // Gold tier: 20% discount on order total
        finalDiscount = orderTotalAmount * 0.2;
    }
    // If membershipTier is neither 1 nor 2 (Regular tier), finalDiscount remains 0
    
    // Apply freeship voucher bonus discount
    // Note: Voucher adds to base tier discount (not multiplied), allowing stack
    if (hasFreeshipsVoucher) {
        finalDiscount = finalDiscount + (orderTotalAmount * 0.05);
    }
    
    // Apply maximum discount cap (30% of order value)
    // This prevents excessive discounting and ensures business profitability
    // Example: If tier (20%) + voucher (5%) = 25%, no cap applied
    //          If tier (20%) + voucher (20% hypothetical) = 40%, capped to 30%
    final double maximumDiscountCap = orderTotalAmount * 0.3;
    if (finalDiscount > maximumDiscountCap) {
        finalDiscount = maximumDiscountCap;
    }
    
    return finalDiscount;
}
```

---

## IV. Kết Quả Phân Tích So Sánh

### Trước vs Sau Khi Dùng Prompt Tối Ưu:

| Yếu Tố | Trước | Sau |
|--------|-------|-----|
| **Tên hàm** | `cD` (vô nghĩa) | `calculateDiscount` (rõ ràng) |
| **Tên biến** | `a`, `b`, `c` (không dễ hiểu) | `orderTotalAmount`, `membershipTier`, `hasFreeshipsVoucher` |
| **Javadoc** | Không có | ✅ Đầy đủ với @param, @return, @example |
| **Inline comment** | Không có | ✅ Giải thích logic ở mỗi bước |
| **Business context** | Không rõ | ✅ Nêu rõ Silver/Gold/Regular tier mapping |
| **Edge case** | Không document | ✅ Comment giải thích cap 30% tại sao cần |
| **Bảo trì sau này** | Khó | ✅ Dễ: Developer mới hiểu ngay nghiệp vụ |

---

## V. Bài Học Rút Ra

### Khi viết Prompt để sinh Docstring & Comment:

✅ **DO:**
- Ghi rõ "reverse-engineer" nếu code cũ không có doc
- Cung cấp **context mapping** (a=?, b=?, c=?)
- Yêu cầu chuẩn **Javadoc** + **inline comment** riêng biệt
- Nêu rõ **business rule** (10%, 20%, 30% cap)
- Đặt tên biến **meaningful** khi refactor

❌ **DON'T:**
- Viết mơ hồ: "giải thích hàm"
- Bỏ qua context nghiệp vụ
- Quên yêu cầu format (Javadoc vs inline comment)
- Để biến vô nghĩa như a, b, c

### 5 Thành Phần Prompt Được Áp Dụng:

1. ✅ **Role**: "Business Systems Analyst và Senior Java Developer"
2. ✅ **Goal**: "Reverse-engineer + sinh Javadoc + inline comment"
3. ✅ **Context**: "E-commerce TechShop, developer cũ, cần bảo trì"
4. ✅ **Constraints**: Ánh xạ biến, logic 10/20/30%, comment chuẩn
5. ✅ **Format**: "Chỉ code block Java, không giải thích văn bản"


