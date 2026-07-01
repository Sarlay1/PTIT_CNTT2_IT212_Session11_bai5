# Bài 5: Bài Tập Sáng Tạo – Xây Dựng Workflow Tích Hợp

# 1. Thiết kế luồng (What & Why)

## Input

Hệ thống cần nhận các dữ liệu sau:

* `orderAmount` (double): Tổng giá trị đơn hàng (VNĐ).
* `purchaseDate` (LocalDate): Ngày mua hàng.
* `isVip` (boolean): Khách hàng có thuộc hạng VIP hay không.

---

## Output

* `loyaltyPoints` (int): Tổng số điểm thưởng sau khi áp dụng toàn bộ quy tắc nghiệp vụ.

---

## Business Rules

1. Cứ **100.000 VNĐ** được **1 điểm**.
2. Nếu mua vào **Thứ 7 hoặc Chủ Nhật** thì **nhân đôi số điểm**.
3. Nếu khách hàng **VIP** thì cộng thêm **20%** trên số điểm cuối cùng.
4. Nếu giá trị đơn hàng âm thì ném `IllegalArgumentException`.

---

## Luồng xử lý (ASCII)

```text
                +---------------------+
                |   Input Order Data  |
                +----------+----------+
                           |
                           v
             Kiểm tra orderAmount >= 0 ?
                           |
             +-------------+-------------+
             |                           |
            No                          Yes
             |                           |
 Throw IllegalArgumentException          |
                                         v
                         points = orderAmount / 100000
                                         |
                                         v
                    Có phải Thứ 7 hoặc Chủ Nhật?
                         /                   \
                       Yes                   No
                        |                     |
              points = points * 2            |
                        \                   /
                         +-----------------+
                                   |
                                   v
                         Khách hàng VIP?
                         /            \
                      Yes             No
                       |               |
          points = points * 1.2        |
                       \              /
                        +------------+
                               |
                               v
                     Làm tròn xuống số nguyên
                               |
                               v
                      Trả về Loyalty Points
```

---

# 2. Workflow / Mega-Prompt

```text
Đóng vai một Senior Java Developer kiêm Software Architect chịu trách nhiệm phát triển tính năng Loyalty Points cho hệ thống E-commerce sử dụng Java 17.

Nhiệm vụ:
Xây dựng hoàn chỉnh tính năng tính điểm thưởng theo yêu cầu nghiệp vụ.

Ngữ cảnh:
Đây là tính năng chuẩn bị triển khai lên Production cho chương trình Sale cuối tuần của TechShop.

Business Rules:
- Cứ mỗi 100.000 VNĐ được 1 điểm.
- Nếu mua hàng vào Thứ 7 hoặc Chủ Nhật thì nhân đôi số điểm.
- Sau khi áp dụng ưu đãi cuối tuần, nếu khách hàng là VIP thì cộng thêm 20% số điểm.
- Nếu giá trị đơn hàng âm phải ném IllegalArgumentException.

Yêu cầu:
1. Sinh class Java LoyaltyPointCalculator.
2. Viết đầy đủ Javadoc cho class và phương thức.
3. Code phải theo chuẩn Clean Code.
4. Sử dụng Java 17.
5. Không dùng magic number, khai báo hằng số.
6. Sinh đầy đủ JUnit 5 Test.
7. Bao phủ các trường hợp:
   - Đơn hàng bình thường.
   - Đơn hàng cuối tuần.
   - Khách VIP.
   - Cuối tuần + VIP.
   - Giá trị đơn hàng bằng 0.
   - Giá trị đơn hàng âm.
   - Đơn hàng rất lớn.
8. Giải thích ngắn gọn logic trước khi sinh code.

Định dạng đầu ra:
- Phần 1: Giải thích logic.
- Phần 2: Java code.
- Phần 3: JUnit 5 Test.
- Không sinh nội dung ngoài ba phần trên.
```

---

# 3. Kiểm chứng thực tế (Text Log)

## Prompt gửi cho AI

```
Đóng vai một Senior Java Developer kiêm Software Architect...

(Hoàn toàn giống Mega-Prompt ở trên)
```

---

## Phản hồi của AI

```
Giải thích logic

- Mỗi 100.000 VNĐ được 1 điểm.
- Nếu mua vào cuối tuần thì nhân đôi số điểm.
- Sau đó nếu khách hàng VIP thì cộng thêm 20%.
- Nếu tổng tiền âm thì ném IllegalArgumentException.
- Sử dụng hằng số để tránh Magic Number.
- Viết Javadoc đầy đủ.
- Sinh JUnit 5 bao phủ các Edge Cases.
```

```
AI sinh class LoyaltyPointCalculator

- Có phương thức calculatePoints(...)
- Có Javadoc đầy đủ.
- Dùng LocalDate.
- Kiểm tra IllegalArgumentException.
- Không sử dụng Magic Number.
```

```
AI sinh Unit Test

Bao gồm:

✓ testNormalOrder()

✓ testWeekendOrder()

✓ testVipCustomer()

✓ testWeekendVipCustomer()

✓ testZeroAmount()

✓ testNegativeAmount()

✓ testLargeOrder()

Tất cả đều sử dụng JUnit 5 Assertions.
```

---

