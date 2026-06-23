# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp

## Chain-of-thought - CoT

## 1. Tầm quan trọng của thứ tự ưu tiên tính toán

Trong các nghiệp vụ kế toán, tài chính và thương mại điện tử, thứ tự tính toán ảnh hưởng trực tiếp đến số tiền cuối cùng khách hàng phải trả. Nếu áp dụng sai thứ tự, hệ thống có thể tính sai điều kiện coupon, sai chiết khấu thành viên, sai VAT hoặc sai phí vận chuyển.

Ví dụ, nếu tính VAT trước khi trừ khuyến mãi thì khách hàng có thể bị tính thuế trên phần tiền đã được giảm. Nếu kiểm tra miễn phí vận chuyển trên tổng tiền chưa trừ chiết khấu, doanh nghiệp có thể miễn phí sai điều kiện. Vì vậy, cần dùng prompt CoT để yêu cầu AI phân tích từng bước, dry-run bằng dữ liệu cụ thể rồi mới sinh code.

## 2. Prompt CoT do em thiết kế

```text
Bạn là Senior Java Backend Developer kiêm chuyên gia nghiệp vụ thương mại điện tử.

Tôi đang xây dựng chức năng tính tổng tiền thanh toán cho hệ thống SpeedyCart. Đây là nghiệp vụ tài chính nên thứ tự áp dụng khuyến mãi, thuế và phí vận chuyển phải chính xác.

Yêu cầu quan trọng:
Đừng viết code ngay. Hãy phân tích từng bước trước, sau đó mới sinh mã nguồn Java.

Bối cảnh nghiệp vụ:
1. Tính tổng tiền gốc của các mặt hàng trong giỏ hàng.
2. Áp dụng giảm giá sản phẩm nếu sản phẩm có giảm giá trực tiếp.
3. Áp dụng coupon:
   - Coupon giảm 50,000 VND.
   - Chỉ áp dụng nếu tổng tiền sau giảm giá sản phẩm đạt tối thiểu 500,000 VND.
4. Áp dụng chiết khấu thành viên:
   - Gold giảm 5%.
   - Platinum giảm 10%.
   - Tính trên tổng tiền đã trừ coupon.
5. Cộng VAT 10% tính trên tổng tiền sau khi đã trừ tất cả chiết khấu.
6. Cộng phí vận chuyển:
   - Mặc định 30,000 VND cho khoảng cách dưới hoặc bằng 10km.
   - Mỗi km tiếp theo cộng 5,000 VND.
   - Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước thuế lớn hơn 1,000,000 VND.

Yêu cầu CoT:
1. Xác định đúng thứ tự tính toán và giải thích ngắn gọn lý do.
2. Liệt kê công thức tính cho từng bước.
3. Dry-run bằng tay với ca kiểm thử:
   - Sản phẩm A: số lượng 2, giá gốc 400,000 VND/sản phẩm, giảm trực tiếp 10%.
   - Sản phẩm B: số lượng 1, giá gốc 300,000 VND, không giảm.
   - Coupon giảm 50,000 VND, đơn hàng tối thiểu 500,000 VND.
   - Khách hàng hạng Gold, giảm 5%.
   - Địa chỉ cách kho 12km.
4. Sau khi phân tích xong, sinh class Java OrderCalculator có phương thức calculateTotal(Order order).
5. Sử dụng BigDecimal cho toàn bộ phép tính tiền tệ.
6. Code cần có các class tối thiểu: Order, OrderItem, Coupon, CustomerLevel, OrderCalculator.
7. Trình bày mã nguồn Java hoàn chỉnh trong khối code markdown.
```

## 3. Minh chứng chạy thực tế - Text log phản hồi AI

````markdown
## Phản hồi AI

### 1. Thứ tự tính toán đúng

Thứ tự xử lý nên là:

1. **Tính tổng tiền gốc**  
   Đây là tổng giá trị ban đầu của tất cả sản phẩm trước mọi ưu đãi.

2. **Áp dụng giảm giá trực tiếp trên sản phẩm**  
   Giảm giá sản phẩm gắn với từng item nên cần xử lý trước coupon.

3. **Áp dụng coupon**  
   Coupon phụ thuộc vào tổng tiền sau giảm giá sản phẩm, nên phải tính sau bước giảm giá sản phẩm.

4. **Áp dụng chiết khấu thành viên**  
   Chiết khấu thành viên được tính trên tổng tiền đã trừ coupon.

5. **Tính VAT**  
   VAT 10% được tính trên số tiền sau khi trừ tất cả chiết khấu.

6. **Tính phí vận chuyển**  
   Phí vận chuyển dựa trên khoảng cách và điều kiện miễn phí dựa trên tổng tiền sau chiết khấu, trước thuế.

7. **Tổng thanh toán cuối cùng**  
   Tổng cuối cùng = tiền sau chiết khấu + VAT + phí vận chuyển.

---

### 2. Công thức tính từng bước

```text
grossTotal = SUM(unitPrice * quantity)

productDiscountedTotal =
    SUM(unitPrice * quantity * (1 - productDiscountRate))

couponDiscount =
    nếu productDiscountedTotal >= coupon.minimumAmount
    thì min(coupon.discountAmount, productDiscountedTotal)
    ngược lại 0

afterCoupon = productDiscountedTotal - couponDiscount

loyaltyDiscount =
    nếu GOLD: afterCoupon * 5%
    nếu PLATINUM: afterCoupon * 10%
    nếu NORMAL: 0

beforeTax = afterCoupon - loyaltyDiscount

vat = beforeTax * 10%

shippingFee =
    nếu beforeTax > 1,000,000 thì 0
    nếu distanceKm <= 10 thì 30,000
    nếu distanceKm > 10 thì 30,000 + (distanceKm - 10) * 5,000

finalTotal = beforeTax + vat + shippingFee
```

---

### 3. Dry-run ca kiểm thử

#### Dữ liệu

```text
Sản phẩm A:
- Số lượng: 2
- Giá gốc: 400,000 VND / sản phẩm
- Giảm trực tiếp: 10%

Sản phẩm B:
- Số lượng: 1
- Giá gốc: 300,000 VND
- Không giảm

Coupon:
- Giảm: 50,000 VND
- Điều kiện tối thiểu: 500,000 VND

Khách hàng:
- Hạng Gold: giảm 5%

Khoảng cách:
- 12km
```

#### Bước 1: Tính tổng tiền gốc

```text
A = 400,000 * 2 = 800,000
B = 300,000 * 1 = 300,000

grossTotal = 800,000 + 300,000 = 1,100,000 VND
```

#### Bước 2: Áp dụng giảm giá sản phẩm

```text
A giảm 10%:
800,000 * 10% = 80,000
A sau giảm = 800,000 - 80,000 = 720,000

B không giảm:
300,000

productDiscountedTotal = 720,000 + 300,000 = 1,020,000 VND
```

#### Bước 3: Áp dụng coupon

```text
productDiscountedTotal = 1,020,000 >= 500,000
=> Đủ điều kiện áp dụng coupon

couponDiscount = 50,000

afterCoupon = 1,020,000 - 50,000 = 970,000 VND
```

#### Bước 4: Áp dụng chiết khấu thành viên Gold

```text
loyaltyDiscount = 970,000 * 5% = 48,500

beforeTax = 970,000 - 48,500 = 921,500 VND
```

#### Bước 5: Tính VAT

```text
VAT = 921,500 * 10% = 92,150 VND
```

#### Bước 6: Tính phí vận chuyển

```text
beforeTax = 921,500 <= 1,000,000
=> Không được miễn phí vận chuyển

distance = 12km
10km đầu = 30,000
2km vượt thêm = 2 * 5,000 = 10,000

shippingFee = 30,000 + 10,000 = 40,000 VND
```

#### Bước 7: Tổng thanh toán cuối cùng

```text
finalTotal = 921,500 + 92,150 + 40,000
finalTotal = 1,053,650 VND
```

---

### 4. Mã nguồn Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

enum CustomerLevel {
    NORMAL,
    GOLD,
    PLATINUM
}

class OrderItem {

    private final String productName;
    private final BigDecimal unitPrice;
    private final int quantity;
    private final BigDecimal productDiscountRate;

    public OrderItem(
            String productName,
            BigDecimal unitPrice,
            int quantity,
            BigDecimal productDiscountRate
    ) {
        this.productName = productName;
        this.unitPrice = unitPrice;
        this.quantity = quantity;
        this.productDiscountRate = productDiscountRate;
    }

    public BigDecimal getOriginalSubtotal() {
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }

    public BigDecimal getDiscountedSubtotal() {
        BigDecimal discountAmount =
                getOriginalSubtotal().multiply(productDiscountRate);

        return getOriginalSubtotal().subtract(discountAmount);
    }

    public String getProductName() {
        return productName;
    }
}

class Coupon {

    private final BigDecimal discountAmount;
    private final BigDecimal minimumOrderAmount;

    public Coupon(
            BigDecimal discountAmount,
            BigDecimal minimumOrderAmount
    ) {
        this.discountAmount = discountAmount;
        this.minimumOrderAmount = minimumOrderAmount;
    }

    public BigDecimal getDiscountAmount() {
        return discountAmount;
    }

    public BigDecimal getMinimumOrderAmount() {
        return minimumOrderAmount;
    }
}

class Order {

    private final List<OrderItem> items;
    private final Coupon coupon;
    private final CustomerLevel customerLevel;
    private final int distanceKm;

    public Order(
            List<OrderItem> items,
            Coupon coupon,
            CustomerLevel customerLevel,
            int distanceKm
    ) {
        this.items = items;
        this.coupon = coupon;
        this.customerLevel = customerLevel;
        this.distanceKm = distanceKm;
    }

    public List<OrderItem> getItems() {
        return items;
    }

    public Coupon getCoupon() {
        return coupon;
    }

    public CustomerLevel getCustomerLevel() {
        return customerLevel;
    }

    public int getDistanceKm() {
        return distanceKm;
    }
}

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_DISCOUNT_RATE =
            new BigDecimal("0.05");

    private static final BigDecimal PLATINUM_DISCOUNT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal FREE_SHIPPING_THRESHOLD =
            new BigDecimal("1000000");

    private static final BigDecimal BASE_SHIPPING_FEE =
            new BigDecimal("30000");

    private static final BigDecimal EXTRA_SHIPPING_FEE_PER_KM =
            new BigDecimal("5000");

    public BigDecimal calculateTotal(Order order) {
        validateOrder(order);

        BigDecimal productDiscountedTotal =
                calculateProductDiscountedTotal(order);

        BigDecimal couponDiscount =
                calculateCouponDiscount(
                        productDiscountedTotal,
                        order.getCoupon()
                );

        BigDecimal afterCoupon =
                productDiscountedTotal.subtract(couponDiscount);

        BigDecimal loyaltyDiscount =
                calculateLoyaltyDiscount(
                        afterCoupon,
                        order.getCustomerLevel()
                );

        BigDecimal beforeTax =
                afterCoupon.subtract(loyaltyDiscount);

        BigDecimal vat =
                beforeTax.multiply(VAT_RATE);

        BigDecimal shippingFee =
                calculateShippingFee(
                        beforeTax,
                        order.getDistanceKm()
                );

        return beforeTax
                .add(vat)
                .add(shippingFee)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateProductDiscountedTotal(Order order) {
        BigDecimal total = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {
            total = total.add(item.getDiscountedSubtotal());
        }

        return total;
    }

    private BigDecimal calculateCouponDiscount(
            BigDecimal productDiscountedTotal,
            Coupon coupon
    ) {
        if (coupon == null) {
            return BigDecimal.ZERO;
        }

        if (productDiscountedTotal.compareTo(
                coupon.getMinimumOrderAmount()
        ) < 0) {
            return BigDecimal.ZERO;
        }

        return coupon.getDiscountAmount().min(productDiscountedTotal);
    }

    private BigDecimal calculateLoyaltyDiscount(
            BigDecimal afterCoupon,
            CustomerLevel customerLevel
    ) {
        if (customerLevel == CustomerLevel.GOLD) {
            return afterCoupon.multiply(GOLD_DISCOUNT_RATE);
        }

        if (customerLevel == CustomerLevel.PLATINUM) {
            return afterCoupon.multiply(PLATINUM_DISCOUNT_RATE);
        }

        return BigDecimal.ZERO;
    }

    private BigDecimal calculateShippingFee(
            BigDecimal beforeTax,
            int distanceKm
    ) {
        if (beforeTax.compareTo(FREE_SHIPPING_THRESHOLD) > 0) {
            return BigDecimal.ZERO;
        }

        if (distanceKm <= 10) {
            return BASE_SHIPPING_FEE;
        }

        int extraKm = distanceKm - 10;

        return BASE_SHIPPING_FEE.add(
                EXTRA_SHIPPING_FEE_PER_KM.multiply(
                        BigDecimal.valueOf(extraKm)
                )
        );
    }

    private void validateOrder(Order order) {
        if (order == null) {
            throw new IllegalArgumentException(
                    "Order must not be null"
            );
        }

        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException(
                    "Order items must not be empty"
            );
        }

        if (order.getDistanceKm() < 0) {
            throw new IllegalArgumentException(
                    "Distance must not be negative"
            );
        }
    }
}
```

---

### 5. Kết luận

`OrderCalculator` sử dụng `BigDecimal` để tránh sai số tiền tệ. Mỗi bước tính toán được tách thành một phương thức riêng, giúp code dễ đọc, dễ kiểm thử và hạn chế rủi ro sai thứ tự áp dụng khuyến mãi.
````

## 4. Kết luận

Prompt CoT trên giúp AI không viết code vội vàng mà phải phân tích thứ tự nghiệp vụ, liệt kê công thức, chạy thử bằng tay rồi mới sinh mã nguồn. Điều này đặc biệt quan trọng với các bài toán tài chính vì chỉ cần sai một bước tính toán cũng có thể dẫn đến thất thoát hoặc tính sai tiền khách hàng.
