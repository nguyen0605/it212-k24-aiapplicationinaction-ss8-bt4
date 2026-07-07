# BÀI 4: Thực hành Viết Unit Test

## 1. Phác thảo các kịch bản kiểm thử biên (Edge Cases)

### A. Đối với TransactionParser
1. **JSON rỗng:** Truyền một chuỗi JSON trống `""` hoặc `null` -> Đảm bảo trả về danh sách rỗng không lỗi.
2. **JSON hỏng cú pháp:** Chuỗi JSON bị thiếu ngoặc, phẩy -> Đảm bảo bắt lỗi qua try-catch, log lại và trả về danh sách rỗng.
3. **Chứa số tiền âm hoặc không phải số:** Thuộc tính amount có giá trị `-100` hoặc là chuỗi chữ `"abc"` -> Đảm bảo bỏ qua dòng giao dịch lỗi đó, in log và tiếp tục xử lý các phần tử khác.
4. **Thiếu trường ID giao dịch:** Dòng giao dịch không có ID -> Đảm bảo bỏ qua dòng.
5. **Sai định dạng ngày giờ hoặc trạng thái:** Trường status có giá trị `"PENDING"` hoặc ngày tháng sai chuẩn ISO -> Đảm bảo bỏ qua dòng lỗi.
6. **JSON đúng hoàn toàn:** Đảm bảo parse chính xác ra đầy đủ danh sách đối tượng record `TransactionDTO`.

### B. Đối với LedgerBalanceCalculator
1. **Danh sách tài khoản null/rỗng:** Truyền `null` hoặc danh sách rỗng -> Đảm bảo trả về tổng số dư là `0.0`.
2. **Lọc theo chi nhánh:** Kiểm tra xem hệ thống có lọc đúng các tài khoản thuộc chi nhánh yêu cầu hay không.
3. **Lọc theo chế độ activeOnly:**
   - Khi `activeOnly = true`: Chỉ tính tổng số dư của các tài khoản có status là `"ACTIVE"`.
   - Khi `activeOnly = false`: Tính tổng số dư của tất cả các tài khoản thuộc chi nhánh, bất kể trạng thái.
4. **Tài khoản null hoặc số dư âm:** Danh sách chứa một phần tử `null` hoặc tài khoản có số dư âm -> Đảm bảo bỏ qua phần tử `null` và không cộng dồn số dư âm, đồng thời ghi log warning.

---

## 2. Nội dung Prompt kiểm thử logic do bạn thiết kế

```text
Hãy đóng vai trò là một chuyên gia kiểm thử phần mềm (Senior QA Engineer). Hãy viết một bộ JUnit 5 unit test class sử dụng thư viện Mockito để kiểm thử toàn diện 2 lớp:
1. Lớp TransactionParser (Bài 1): parse danh sách giao dịch từ JSON.
2. Lớp LedgerBalanceCalculator (Bài 3): tính tổng số dư tài khoản của chi nhánh.

[Yêu cầu kiểm thử]
- Viết các test case bao phủ toàn bộ các kịch bản biên đã liệt kê ở phần bối cảnh (JSON null, hỏng cú pháp, số tiền âm, thiếu ID; danh sách accounts null/rỗng, tài khoản null, lọc activeOnly).
- Sử dụng Assertions của JUnit 5 để xác minh kết quả đầu ra.
- Trình bày mã nguồn Java JUnit 5 hoàn chỉnh, sạch đẹp và có chú thích chi tiết bằng tiếng Việt.
```

---

## 3. Minh chứng chạy thực tế (Phản hồi của AI)

```markdown
### Phản hồi từ AI (Senior QA Engineer):

Chào bạn! Dưới đây là mã nguồn JUnit 5 hoàn chỉnh kiểm thử toàn diện cho cả 2 lớp `TransactionParser` và `LedgerBalanceCalculator`:

#### 1. Lớp kiểm thử TransactionParserTest
```java
import static org.junit.jupiter.api.Assertions.*;

import java.time.LocalDateTime;
import java.util.List;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

public class TransactionParserTest {

    private TransactionParser parser;

    @BeforeEach
    public void setUp() {
        parser = new TransactionParser();
    }

    // Test 1: JSON đầu vào bị null
    @Test
    public void testParse_NullInput() {
        List<TransactionDTO> result = parser.parseTransactions(null);
        assertTrue(result.isEmpty(), "Kết quả phải là danh sách rỗng khi input bị null");
    }

    // Test 2: JSON đầu vào bị hỏng cú pháp
    @Test
    public void testParse_MalformedJson() {
        String malformedJson = "[{id: 'TXN1', amount: 500.0"; // Thiếu ngoặc đóng
        List<TransactionDTO> result = parser.parseTransactions(malformedJson);
        assertTrue(result.isEmpty(), "Phải trả về danh sách rỗng và không bị sập hệ thống khi JSON lỗi cú pháp");
    }

    // Test 3: Chứa các phần tử lỗi biên hỗn hợp
    @Test
    public void testParse_MixedEdgeCases() {
        String rawJson = "["
                + "{\"id\":\"TXN1\",\"amount\":150.0,\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-07T08:00:00\"}," // Hợp lệ
                + "{\"id\":\"\",\"amount\":500.0,\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-07T08:00:00\"},"    // Lỗi: ID trống
                + "{\"id\":\"TXN2\",\"amount\":\"abc\",\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-07T08:00:00\"}," // Lỗi: amount là chữ
                + "{\"id\":\"TXN3\",\"amount\":-100.0,\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-07T08:00:00\"}," // Lỗi: amount âm
                + "{\"id\":\"TXN4\",\"amount\":200.0,\"status\":\"PENDING\",\"transactionDate\":\"2026-07-07T08:00:00\"},"   // Lỗi: status không hợp lệ
                + "{\"id\":\"TXN5\",\"amount\":300.0,\"status\":\"FAILED\",\"transactionDate\":\"2026-07-07-wrong-date\"}"   // Lỗi: ngày sai định dạng
                + "]";

        List<TransactionDTO> result = parser.parseTransactions(rawJson);

        // Xác minh chỉ có đúng 1 giao dịch hợp lệ (TXN1) được đưa vào kết quả
        assertEquals(1, result.size());
        TransactionDTO validTxn = result.get(0);
        assertEquals("TXN1", validTxn.id());
        assertEquals(150.0, validTxn.amount());
        assertEquals("SUCCESS", validTxn.status());
        assertEquals(LocalDateTime.of(2026, 7, 7, 8, 0, 0), validTxn.transactionDate());
    }
}
```

#### 2. Lớp kiểm thử LedgerBalanceCalculatorTest
```java
import static org.junit.jupiter.api.Assertions.*;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

public class LedgerBalanceCalculatorTest {

    private LedgerBalanceCalculator calculator;

    @BeforeEach
    public void setUp() {
        calculator = new LedgerBalanceCalculator();
    }

    // Test 1: Danh sách tài khoản bị null
    @Test
    public void testCalculate_NullList() {
        double total = calculator.calculateTotalBalance(null, "HANOI", true);
        assertEquals(0.0, total, 0.001, "Tổng số dư phải bằng 0 khi danh sách null");
    }

    // Test 2: Kiểm thử bộ lọc chi nhánh và activeOnly = true
    @Test
    public void testCalculate_ActiveOnlyTrue() {
        List<Account> accounts = Arrays.asList(
                new Account("ACC1", "HANOI", "ACTIVE", 1000.0),    // Thỏa mãn
                new Account("ACC2", "HANOI", "INACTIVE", 5000.0),  // Bỏ qua do INACTIVE
                new Account("ACC3", "SAIGON", "ACTIVE", 2000.0),   // Bỏ qua do khác chi nhánh
                new Account("ACC4", "HANOI", "ACTIVE", -500.0),    // Bỏ qua do số dư âm
                null                                               // Bỏ qua do null
        );

        double total = calculator.calculateTotalBalance(accounts, "HANOI", true);

        // Chỉ tính ACC1 có số dư 1000.0
        assertEquals(1000.0, total, 0.001);
    }

    // Test 3: Kiểm thử bộ lọc chi nhánh và activeOnly = false
    @Test
    public void testCalculate_ActiveOnlyFalse() {
        List<Account> accounts = Arrays.asList(
                new Account("ACC1", "HANOI", "ACTIVE", 1000.0),    // Thỏa mãn
                new Account("ACC2", "HANOI", "INACTIVE", 5000.0),  // Thỏa mãn vì activeOnly=false
                new Account("ACC3", "SAIGON", "ACTIVE", 2000.0)    // Bỏ qua do khác chi nhánh
        );

        double total = calculator.calculateTotalBalance(accounts, "HANOI", false);

        // Tính cả ACC1 và ACC2: 1000 + 5000 = 6000.0
        assertEquals(6000.0, total, 0.001);
    }
}
```
*(Ghi chú: Lớp kiểm thử giả định lớp `Account` có đầy đủ constructor và getter tương thích).*
```
