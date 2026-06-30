**1\. Thiết kế luồng xử lý nghiệp vụ (Business Flow Design)** 

**Input (Dữ liệu đầu vào):**

* **`orderAmount` (double/long): Tổng giá trị của đơn hàng (VNĐ).**  
* **`isWeekend` (boolean): Trạng thái ngày mua hàng (`true` nếu là Thứ 7 hoặc Chủ Nhật, `false` nếu là ngày thường).**  
* **`isVip` (boolean): Trạng thái phân hạng khách hàng (`true` nếu là thành viên hạng VIP, `false` nếu ngược lại).**

**Output (Kết quả đầu ra):**

* **`loyaltyPoints` (long): Tổng số điểm thưởng tích lũy hợp lệ (Điểm thưởng được làm tròn xuống dưới dạng số nguyên theo quy chuẩn hệ thống để tránh điểm lẻ).**

**2\. Thiết kế Mega-Prompt tích hợp** 

**Đóng vai một AI Solution Architect kiêm Senior Java Core Engineer.** 

**Tôi cần triển khai tính năng "Tính điểm thưởng (Loyalty Points)" cho dự án TechShop dựa trên các yêu cầu nghiệp vụ thô dưới đây. Hãy chuyển hóa toàn bộ các quy tắc này thành một module mã nguồn hoàn chỉnh, đạt chuẩn Production để tích hợp trực tiếp vào hệ thống.**

**Quy tắc nghiệp vụ (Business Rules):**

**1\. Cứ mỗi 100.000 VNĐ chi tiêu trong đơn hàng (\`orderAmount\`), khách hàng sẽ nhận được 1 điểm thưởng cơ sở. (Ví dụ: Đơn hàng 250.000 VNĐ nhận 2 điểm cơ sở).**

**2\. Nếu ngày mua hàng là cuối tuần (\`isWeekend\` \= true), tổng số điểm thưởng sẽ được nhân đôi.**

**3\. Nếu khách hàng thuộc hạng VIP (\`isVip\` \= true), khách hàng được cộng thêm 20% vào số điểm cuối cùng sau khi đã áp dụng tất cả các ưu đãi khác (bao gồm cả ưu đãi cuối tuần).**

**4\. Điểm thưởng cuối cùng trả về phải được làm tròn xuống dưới dạng số nguyên kiểu \`long\`.**

**Ràng buộc kỹ thuật & Xử lý ngoại lệ (Edge Cases):**

**\- Nếu giá trị đơn hàng đầu vào nhỏ hơn 0 (\`orderAmount \< 0\`), hệ thống lập tức ném ra ngoại lệ \`IllegalArgumentException\` kèm thông báo: "Gia tri don hang khong the am".**

**\- Sử dụng Java 17, viết mã nguồn sạch (Clean Code), không dùng thêm dependency bên ngoài.**

**Hãy thực hiện trọn gói 2 tác vụ sau trong một phản hồi duy nhất:**

**TÁC VỤ 1: Sinh mã nguồn Class xử lý (LoyaltyPointsCalculator)**

**\- Tạo class \`LoyaltyPointsCalculator\` chứa phương thức \`calculatePoints(double orderAmount, boolean isWeekend, boolean isVip)\`.**

**\- Viết Javadoc chuẩn chỉnh bằng tiếng Việt giải thích rõ ràng nghiệp vụ, tham số \`@param\` và giá trị trả về \`@return\`.**

**\- Thêm comment inline tại các dòng xử lý nhân đôi hoặc cộng 20% để làm rõ thứ tự ưu tiên tính toán.**

**TÁC VỤ 2: Sinh mã nguồn Unit Test (LoyaltyPointsCalculatorTest)**

**\- Viết class kiểm thử bằng JUnit 5 bao phủ toàn bộ các kịch bản:**

  **1\. Ngày thường \+ Khách thường (Đơn 250k \-\> 2 điểm).**

  **2\. Cuối tuần \+ Khách thường (Đơn 200k \-\> 2 điểm gốc \* 2 \= 4 điểm).**

  **3\. Ngày thường \+ Khách VIP (Đơn 100k \-\> 1 điểm gốc \* 1.2 \= 1.2 \-\> làm tròn xuống 1 điểm).**

  **4\. Cuối tuần \+ Khách VIP (Đơn 500k \-\> 5 điểm gốc \* 2 cuối tuần \= 10 điểm \-\> 10 \* 1.2 VIP \= 12 điểm).**

  **5\. Trường hợp biên đặc biệt: Đơn hàng nhỏ hơn 100k (Ví dụ: 50k \-\> 0 điểm).**

  **6\. Trường hợp ngoại lệ dữ liệu dị biệt: Đơn hàng âm (orderAmount \< 0\) \-\> Kiểm tra xem có ném ra \`IllegalArgumentException\` chính xác hay không bằng \`assertThrows\`.**

**Yêu cầu định dạng đầu ra:**

**\- Phân tách rõ ràng thành 2 khối code block độc lập: Khối code Java cho class nghiệp vụ và Khối code Java cho class JUnit 5\.**

**\- Không giải thích dông dài ngoài các code block.**

**3\. Kiểm chứng thực tế** 

**Khối mã nguồn xử lý nghiệp vụ:** 

**/\*\***

 **\* Hệ thống quản lý điểm thưởng tích lũy (Loyalty Points) cho dự án TechShop.**

 **\* \<p\>**

 **\* Module này chịu trách nhiệm tính toán số điểm thưởng cuối cùng của khách hàng**

 **\* dựa trên tổng giá trị đơn hàng, thời gian giao dịch và thứ hạng thành viên.**

 **\* Quy trình tính toán tuân thủ nghiêm ngặt thứ tự ưu tiên của các quy tắc nghiệp vụ.**

 **\* \</p\>**

 **\***

 **\* @author AI Solution Architect**

 **\* @version 1.0**

 **\*/**

**public class LoyaltyPointsCalculator {**

    **private static final double BASE\_POINT\_UNIT\_AMOUNT \= 100000.0;**

    **private static final double VIP\_BONUS\_MULTIPLIER \= 1.2;**

    **/\*\***

     **\* Tính toán số điểm thưởng tích lũy cuối cùng cho đơn hàng.**

     **\* \* @param orderAmount              Tổng giá trị của đơn hàng cần tính điểm (đơn vị: VNĐ).**

     **\* @param isWeekend                Trạng thái ngày giao dịch (true nếu là thứ Bảy/Chủ Nhật, false nếu là ngày thường).**

     **\* @param isVip                    Trạng thái phân hạng khách hàng (true nếu là thành viên VIP, false nếu là khách hàng thường).**

     **\* @return Số điểm thưởng tích lũy cuối cùng được làm tròn xuống (kiểu long).**

     **\* @throws IllegalArgumentException Nếu tổng giá trị đơn hàng đầu vào nhỏ hơn 0\.**

     **\*/**

    **public long calculatePoints(double orderAmount, boolean isWeekend, boolean isVip) {**

        **// Kiểm tra điều kiện biên và xử lý dữ liệu dị biệt**

        **if (orderAmount \< 0\) {**

            **throw new IllegalArgumentException("Gia tri don hang khong the am");**

        **}**

        **// Quy tắc 1: Tính điểm thưởng cơ sở (Cứ mỗi 100.000 VNĐ chi tiêu nhận 1 điểm)**

        **double currentPoints \= Math.floor(orderAmount / BASE\_POINT\_UNIT\_AMOUNT);**

        **// Quy tắc 2: Ưu đãi ngày giao dịch (Nhân đôi số điểm nếu là ngày cuối tuần)**

        **if (isWeekend) {**

            **currentPoints \*= 2;**

        **}**

        **// Quy tắc 3: Ưu đãi hạng thành viên (Cộng thêm 20% vào số điểm sau khi đã áp dụng các ưu đãi khác)**

        **if (isVip) {**

            **currentPoints \*= VIP\_BONUS\_MULTIPLIER;**

        **}**

        **// Quy tắc 4: Ép kiểu và làm tròn xuống dưới dạng số nguyên kiểu long**

        **return (long) Math.floor(currentPoints);**

    **}**

**}**

**Khối mã nguồn Unit Test bao phủ lỗi dị biệt (JUnit 5):** 

**import org.junit.jupiter.api.BeforeEach;**

**import org.junit.jupiter.api.DisplayName;**

**import org.junit.jupiter.api.Test;**

**import org.junit.jupiter.params.ParameterizedTest;**

**import org.junit.jupiter.params.provider.CsvSource;**

**import static org.junit.jupiter.api.Assertions.assertEquals;**

**import static org.junit.jupiter.api.Assertions.assertThrows;**

**@DisplayName("LoyaltyPointsCalculator Test Suite \- JUnit 5")**

**class LoyaltyPointsCalculatorTest {**

    **private LoyaltyPointsCalculator calculator;**

    **@BeforeEach**

    **void setUp() {**

        **calculator \= new LoyaltyPointsCalculator();**

    **}**

    **@Test**

    **@DisplayName("Kịch bản 1: Đơn hàng ngày thường của khách hàng thường")**

    **void testStandardDayStandardCustomer() {**

        **// Đơn 250k \-\> Số điểm gốc: 2 điểm**

        **long actualPoints \= calculator.calculatePoints(250000.0, false, false);**

        **assertEquals(2, actualPoints, "Ngày thường \+ Khách thường đơn 250k phải nhận 2 điểm");**

    **}**

    **@Test**

    **@DisplayName("Kịch bản 2: Đơn hàng cuối tuần của khách hàng thường")**

    **void testWeekendStandardCustomer() {**

        **// Đơn 200k \-\> 2 điểm gốc \* 2 cuối tuần \= 4 điểm**

        **long actualPoints \= calculator.calculatePoints(200000.0, true, false);**

        **assertEquals(4, actualPoints, "Cuối tuần \+ Khách thường đơn 200k phải nhận 4 điểm");**

    **}**

    **@Test**

    **@DisplayName("Kịch bản 3: Đơn hàng ngày thường của khách hàng VIP")**

    **void testStandardDayVipCustomer() {**

        **// Đơn 100k \-\> 1 điểm gốc \* 1.2 VIP \= 1.2 \-\> Làm tròn xuống thành 1 điểm**

        **long actualPoints \= calculator.calculatePoints(100000.0, false, true);**

        **assertEquals(1, actualPoints, "Ngày thường \+ Khách VIP đơn 100k phải nhận 1 điểm");**

    **}**

    **@Test**

    **@DisplayName("Kịch bản 4: Đơn hàng cuối tuần của khách hàng VIP")**

    **void testWeekendVipCustomer() {**

        **// Đơn 500k \-\> 5 điểm gốc \* 2 cuối tuần \= 10 điểm \-\> 10 \* 1.2 VIP \= 12 điểm**

        **long actualPoints \= calculator.calculatePoints(500000.0, true, true);**

        **assertEquals(12, actualPoints, "Cuối tuần \+ Khách VIP đơn 500k phải nhận 12 điểm");**

    **}**

    **@ParameterizedTest(name \= "Đơn hàng trị giá {0} VNĐ phải nhận 0 điểm")**

    **@CsvSource({**

            **"0.0",**

            **"50000.0",**

            **"99999.9"**

    **})**

    **@DisplayName("Kịch bản 5: Trường hợp biên đặc biệt đơn hàng nhỏ hơn 100k")**

    **void testEdgeCasesBelowBaseUnitAmount(double orderAmount) {**

        **long actualPoints \= calculator.calculatePoints(orderAmount, true, true);**

        **assertEquals(0, actualPoints, "Đơn hàng dưới 100k luôn luôn nhận được 0 điểm");**

    **}**

    **@Test**

    **@DisplayName("Kịch bản 6: Trường hợp ngoại lệ dữ liệu dị biệt đơn hàng âm")**

    **void testExceptionWhenOrderAmountIsNegative() {**

        **IllegalArgumentException exception \= assertThrows(IllegalArgumentException.class, () \-\> {**

            **calculator.calculatePoints(-150000.0, false, false);**

        **});**

        

        **assertEquals("Gia tri don hang khong the am", exception.getMessage(),** 

                **"Thông điệp ngoại lệ không khớp với luật nghiệp vụ");**

    **}**

**}**

