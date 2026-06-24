# BÀI 3 – Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1) Phân tích các lỗi vi phạm Clean Code trong mã nguồn ban đầu

Đoạn mã `ReportGenerator` ban đầu hoạt động được ở mức tối thiểu, nhưng vi phạm khá nhiều nguyên tắc **Clean Code**, **defensive programming** và **thiết kế hướng đối tượng**. Cụ thể:

---

### 1.1. Vi phạm **SRP – Single Responsibility Principle**
Phương thức `gen(String f, String out)` đang làm quá nhiều việc cùng lúc:

- đọc file đầu vào
- parse từng dòng CSV
- lọc đơn hàng theo trạng thái và số tiền
- cộng tổng tiền
- lưu danh sách order ID
- ghi file báo cáo đầu ra
- in log ra console

Điều này làm method:
- khó đọc
- khó test unit
- khó tái sử dụng
- khó thay đổi từng phần riêng lẻ

Đúng chuẩn hơn thì nên tách thành các trách nhiệm độc lập như:
- `OrderFileReader` → đọc và parse dữ liệu
- `ReportCalculator` → lọc đơn hợp lệ + tính tổng
- `ReportWriter` → ghi báo cáo ra file
- `ReportGenerator` → điều phối luồng xử lý

---

### 1.2. Tên biến quá ngắn, khó hiểu, không theo tinh thần self-documenting code
Ví dụ:

- `gen` → không rõ là generate report gì
- `f` → file input
- `out` → output file
- `r` → reader
- `l` → line
- `t` → total
- `list` → danh sách gì?
- `p` → parts

Các tên này khiến người đọc phải **đoán nghĩa từ ngữ cảnh**, làm giảm khả năng maintain code.  
Theo Clean Code, nên đặt tên có ý nghĩa rõ ràng như:

- `generateReport`
- `inputFilePath`
- `outputFilePath`
- `reader`
- `line`
- `totalAmount`
- `qualifiedOrderIds`
- `columns`

---

### 1.3. Không có kiểm tra dữ liệu đầu vào / thiếu robustness
Code hiện tại giả định mọi thứ đều hợp lệ:

- `f` và `out` luôn khác null
- file luôn tồn tại
- mỗi dòng CSV luôn có đủ 3 cột
- `p[1]` luôn parse được thành `double`
- `p[2]` luôn tồn tại

Điều này rất nguy hiểm vì có thể gây ra:
- `NullPointerException`
- `ArrayIndexOutOfBoundsException`
- `NumberFormatException`
- `IOException`

Một hệ thống doanh nghiệp không nên sập toàn bộ chỉ vì **một dòng dữ liệu lỗi**.

---

### 1.4. Xử lý ngoại lệ chưa an toàn
Method hiện tại khai báo:

```java
public void gen(String f, String out) throws Exception
```

Đây là dấu hiệu chưa tốt vì:

- ném `Exception` quá chung chung
- không thể hiện rõ lỗi nào có thể xảy ra
- không có chiến lược xử lý từng loại lỗi
- dễ làm lỗi lan lên tầng trên và làm sập chương trình

Ngoài ra, trong quá trình đọc file, nếu gặp một dòng dữ liệu lỗi, code hiện tại **sẽ dừng toàn bộ** thay vì bỏ qua dòng lỗi và tiếp tục xử lý phần còn lại.

---

### 1.5. Không dùng try-with-resources → quản lý tài nguyên thủ công, dễ rò rỉ
Code hiện tại:

```java
BufferedReader r = new BufferedReader(new FileReader(f));
...
r.close();

PrintWriter w = new PrintWriter(new FileWriter(out));
...
w.close();
```

Vấn đề:
- nếu exception xảy ra giữa chừng thì `close()` có thể không được gọi
- dễ gây rò rỉ tài nguyên file handle

Nên dùng `try-with-resources` để Java tự đóng tài nguyên an toàn.

---

### 1.6. Hardcode logic xử lý trong một method, khó mở rộng
Logic:
- chỉ lấy order có status = `"COMPLETED"`
- chỉ lấy amount > `100`

đang bị gắn cứng trực tiếp trong code xử lý.  
Về lâu dài, các rule này nên được:
- gom vào logic xử lý riêng
- hoặc cấu hình hóa / truyền tham số nếu nghiệp vụ thay đổi

---

### 1.7. Không có logging chuẩn
Code hiện tại dùng:

```java
System.out.println("Done processing " + f);
```

Đây không phải cách logging phù hợp trong ứng dụng doanh nghiệp vì:
- không có level log (`INFO`, `WARN`, `ERROR`)
- khó truy vết trong production
- khó tích hợp với hệ thống monitoring / log aggregation

Nên dùng logger chuẩn, ví dụ với Lombok:
```java
@Slf4j
```

---

### 1.8. Phụ thuộc vào cấu trúc CSV nhưng không validate số cột
Code gọi trực tiếp:

```java
String[] p = l.split(",");
if (p[2].equals("COMPLETED")) {
    double amt = Double.parseDouble(p[1]);
```

Nếu dòng dữ liệu lỗi như:
```text
ORD001,150
```

thì `p[2]` sẽ gây `ArrayIndexOutOfBoundsException`.

---

### 1.9. Thiếu mô hình dữ liệu trung gian
Code đang xử lý trực tiếp mảng `String[]` từ CSV.  
Điều này khiến logic:
- khó hiểu
- dễ nhầm cột
- khó mở rộng

Nên có một model rõ ràng, ví dụ `OrderRecord`, gồm:
- `orderId`
- `amount`
- `status`

---

### 1.10. Method quá dài, làm nhiều việc, khó test
Method `gen()` vừa:
- đọc file
- parse
- lọc
- cộng tiền
- ghi file
- log

=> rất khó viết unit test độc lập cho từng phần.  
Tách nhỏ sẽ giúp:
- test parser riêng
- test calculator riêng
- test writer riêng

---

# 2) Thiết kế chuỗi Prompt Cải tiến đầu ra nâng cao (Refinement Chain) gồm 3 vòng

Mục tiêu là không yêu cầu AI “refactor một phát tất cả”, mà **dẫn dắt AI qua 3 vòng cải tiến tuần tự**. Mỗi vòng khóa chặt một nhóm mục tiêu, giúp kết quả ổn định và có kiểm soát hơn.

---

# VÒNG 1 – ROBUSTNESS

## Prompt vòng 1
```text
Hãy đóng vai trò là một Senior Java Code Reviewer chuyên tối ưu độ bền vững (robustness) của mã nguồn cũ trong hệ thống doanh nghiệp.

Tôi có đoạn mã Java sau:

```java
import java.io.*;
import java.util.*;

public class ReportGenerator {

    public void gen(String f, String out) throws Exception {
        BufferedReader r = new BufferedReader(new FileReader(f));
        String l;
        double t = 0;
        List<String> list = new ArrayList<>();

        while ((l = r.readLine()) != null) {
            String[] p = l.split(",");
            if (p[2].equals("COMPLETED")) {
                double amt = Double.parseDouble(p[1]);
                if (amt > 100) {
                    t += amt;
                    list.add(p[0]);
                }
            }
        }

        r.close();

        PrintWriter w = new PrintWriter(new FileWriter(out));
        w.println("Total: " + t);
        for (String id : list) {
            w.println("Order ID: " + id);
        }
        w.close();

        System.out.println("Done processing " + f);
    }
}
```

## Nhiệm vụ vòng 1 – Robustness
Hãy refactor đoạn code trên với mục tiêu ưu tiên số 1 là tăng độ an toàn khi chạy thực tế, nhưng CHƯA cần tách lớp quá sâu ở vòng này.

### Yêu cầu bắt buộc:
1. Bổ sung kiểm tra null / rỗng cho các tham số đầu vào.
2. Dùng try-with-resources để đóng tài nguyên an toàn.
3. Xử lý IOException an toàn.
4. Xử lý NumberFormatException khi parse amount:
   - nếu một dòng dữ liệu lỗi thì bỏ qua dòng đó
   - không làm sập toàn bộ luồng xử lý file
5. Nếu dòng CSV không đủ số cột, bỏ qua dòng lỗi.
6. Không dùng `throws Exception` chung chung nữa.
7. Giữ hành vi nghiệp vụ hiện tại:
   - chỉ lấy order có status = COMPLETED
   - chỉ cộng các order có amount > 100
8. Trả về mã Java hoàn chỉnh sau khi refactor vòng 1.
9. Sau phần code, giải thích ngắn gọn những cải tiến robustness đã thực hiện.

### Định dạng đầu ra:
## 1. Các vấn đề robustness của mã cũ
## 2. Mã nguồn Java sau refactor vòng 1
## 3. Giải thích các thay đổi chính
```

---

# VÒNG 2 – CLEAN CODE & SRP

## Prompt vòng 2
```text
Tiếp tục từ phiên bản code đã refactor ở vòng 1. Bây giờ hãy đóng vai trò là một Java Software Architect và tiếp tục refactor theo hướng Clean Code + SRP.

## Mục tiêu vòng 2
Tôi muốn bạn tái cấu trúc mã theo chuẩn doanh nghiệp, giảm method dài, tăng khả năng test và bảo trì.

### Yêu cầu bắt buộc:
1. Tách các trách nhiệm trong lớp ReportGenerator thành các thành phần/phương thức/lớp riêng biệt theo SRP:
   - phần đọc file / parse dữ liệu
   - phần xử lý tính toán báo cáo
   - phần ghi báo cáo ra file
2. Đặt tên biến, tên method, tên class rõ nghĩa theo Java CamelCase.
3. Nếu cần, hãy tạo model trung gian cho dữ liệu đơn hàng, ví dụ OrderRecord hoặc tương đương.
4. Loại bỏ các tên mơ hồ như gen, f, out, r, l, t, p, list.
5. Giữ nguyên yêu cầu robustness đã làm ở vòng 1:
   - không sập chương trình vì một dòng lỗi
   - tiếp tục bỏ qua dòng CSV lỗi
6. Trả về mã nguồn Java hoàn chỉnh sau khi refactor vòng 2.
7. Giải thích rõ:
   - lớp nào chịu trách nhiệm đọc dữ liệu
   - lớp nào chịu trách nhiệm tính toán báo cáo
   - lớp nào chịu trách nhiệm ghi file

### Định dạng đầu ra:
## 1. Vấn đề Clean Code/SRP của phiên bản trước
## 2. Thiết kế refactor đề xuất
## 3. Mã nguồn Java hoàn chỉnh sau refactor vòng 2
## 4. Giải thích vai trò từng lớp / phương thức
```

---

# VÒNG 3 – LOGGING & CONTEXT TUNING

## Prompt vòng 3
```text
Tiếp tục từ phiên bản code đã refactor ở vòng 2. Bây giờ hãy thực hiện vòng tinh chỉnh cuối cùng theo chuẩn production enterprise.

## Mục tiêu vòng 3
Tối ưu logging, khả năng cấu hình và mức độ sẵn sàng cho môi trường doanh nghiệp.

### Yêu cầu bắt buộc:
1. Tích hợp Lombok và @Slf4j để thay thế toàn bộ System.out.println().
2. Bổ sung log ở các điểm quan trọng:
   - bắt đầu xử lý file
   - bỏ qua dòng lỗi
   - ghi báo cáo thành công
   - lỗi ghi/đọc file nếu có
3. Không hardcode các giá trị có thể cấu hình:
   - ngưỡng amount > 100 phải được truyền qua constructor / tham số / config
   - đường dẫn input/output không hardcode trong code
4. Giữ nguyên thiết kế SRP của vòng 2.
5. Đảm bảo mã nguồn cuối cùng rõ ràng, production-friendly, dễ test và dễ mở rộng.
6. Trả về mã nguồn Java hoàn chỉnh cuối cùng.
7. Sau phần code, giải thích:
   - logging được thêm ở đâu và vì sao
   - tham số nào đã được cấu hình hóa
   - phiên bản cuối cùng cải thiện gì so với code gốc

### Định dạng đầu ra:
## 1. Mục tiêu tối ưu vòng 3
## 2. Mã nguồn Java hoàn chỉnh cuối cùng
## 3. Giải thích logging, cấu hình và cải tiến cuối cùng
```

---

# 3) Mã nguồn Java hoàn chỉnh sau tối ưu (phiên bản cuối sau 3 vòng refinement)

> Dưới đây là **một phiên bản mã nguồn hoàn chỉnh theo chuẩn doanh nghiệp**, phản ánh kết quả kỳ vọng sau khi đi qua đủ 3 vòng refinement: **Robustness → Clean Code/SRP → Logging & Context Tuning**.

```java
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

public class ReportApplication {

    public static void main(String[] args) {
        Path inputFile = Path.of("orders.csv");
        Path outputFile = Path.of("report.txt");
        double minimumCompletedAmount = 100.0;

        OrderFileReader orderFileReader = new OrderFileReader();
        ReportCalculator reportCalculator = new ReportCalculator(minimumCompletedAmount);
        ReportWriter reportWriter = new ReportWriter();

        ReportGenerator reportGenerator =
                new ReportGenerator(orderFileReader, reportCalculator, reportWriter);

        try {
            reportGenerator.generateReport(inputFile, outputFile);
        } catch (IOException exception) {
            System.err.println("Failed to generate report: " + exception.getMessage());
        }
    }
}

class ReportGenerator {

    private final OrderFileReader orderFileReader;
    private final ReportCalculator reportCalculator;
    private final ReportWriter reportWriter;

    public ReportGenerator(OrderFileReader orderFileReader,
                           ReportCalculator reportCalculator,
                           ReportWriter reportWriter) {
        this.orderFileReader = orderFileReader;
        this.reportCalculator = reportCalculator;
        this.reportWriter = reportWriter;
    }

    public void generateReport(Path inputFilePath, Path outputFilePath) throws IOException {
        validatePath(inputFilePath, "inputFilePath");
        validatePath(outputFilePath, "outputFilePath");

        List<OrderRecord> orders = orderFileReader.readOrders(inputFilePath);
        ReportResult reportResult = reportCalculator.calculate(orders);
        reportWriter.write(outputFilePath, reportResult);
    }

    private void validatePath(Path path, String fieldName) {
        if (path == null) {
            throw new IllegalArgumentException(fieldName + " must not be null.");
        }
    }
}

@Slf4j
class OrderFileReader {

    public List<OrderRecord> readOrders(Path inputFilePath) throws IOException {
        if (inputFilePath == null) {
            throw new IllegalArgumentException("inputFilePath must not be null.");
        }

        List<OrderRecord> orders = new ArrayList<>();

        log.info("Starting to read orders from file: {}", inputFilePath);

        try (BufferedReader reader = Files.newBufferedReader(inputFilePath)) {
            String line;
            int lineNumber = 0;

            while ((line = reader.readLine()) != null) {
                lineNumber++;

                if (line.isBlank()) {
                    log.warn("Skipping blank line at {}", lineNumber);
                    continue;
                }

                OrderRecord order = parseLineSafely(line, lineNumber);
                if (order != null) {
                    orders.add(order);
                }
            }
        }

        log.info("Finished reading file: {}. Total valid records loaded: {}", inputFilePath, orders.size());
        return orders;
    }

    private OrderRecord parseLineSafely(String line, int lineNumber) {
        String[] columns = line.split(",");

        if (columns.length < 3) {
            log.warn("Skipping invalid CSV line {} because it has fewer than 3 columns: {}", lineNumber, line);
            return null;
        }

        String orderId = columns[0].trim();
        String amountText = columns[1].trim();
        String status = columns[2].trim();

        if (orderId.isEmpty()) {
            log.warn("Skipping line {} because orderId is blank: {}", lineNumber, line);
            return null;
        }

        try {
            double amount = Double.parseDouble(amountText);
            return new OrderRecord(orderId, amount, status);
        } catch (NumberFormatException exception) {
            log.warn("Skipping line {} because amount is invalid: {}", lineNumber, line);
            return null;
        }
    }
}

class ReportCalculator {

    private static final String COMPLETED_STATUS = "COMPLETED";

    private final double minimumCompletedAmount;

    public ReportCalculator(double minimumCompletedAmount) {
        this.minimumCompletedAmount = minimumCompletedAmount;
    }

    public ReportResult calculate(List<OrderRecord> orders) {
        if (orders == null) {
            throw new IllegalArgumentException("orders must not be null.");
        }

        double totalCompletedAmount = 0.0;
        List<String> qualifiedOrderIds = new ArrayList<>();

        for (OrderRecord order : orders) {
            if (order == null) {
                continue;
            }

            if (COMPLETED_STATUS.equals(order.status()) && order.amount() > minimumCompletedAmount) {
                totalCompletedAmount += order.amount();
                qualifiedOrderIds.add(order.orderId());
            }
        }

        return new ReportResult(totalCompletedAmount, qualifiedOrderIds);
    }
}

@Slf4j
class ReportWriter {

    public void write(Path outputFilePath, ReportResult reportResult) throws IOException {
        if (outputFilePath == null) {
            throw new IllegalArgumentException("outputFilePath must not be null.");
        }
        if (reportResult == null) {
            throw new IllegalArgumentException("reportResult must not be null.");
        }

        try (BufferedWriter writer = Files.newBufferedWriter(outputFilePath)) {
            writer.write("Total: " + reportResult.totalAmount());
            writer.newLine();

            for (String orderId : reportResult.orderIds()) {
                writer.write("Order ID: " + orderId);
                writer.newLine();
            }
        }

        log.info("Report written successfully to {}", outputFilePath);
    }
}

record OrderRecord(String orderId, double amount, String status) {
}

record ReportResult(double totalAmount, List<String> orderIds) {
}
```

---

# 4) Giải thích kiến trúc sau tối ưu

## 4.1. `ReportGenerator`
Vai trò:
- điều phối luồng xử lý tổng thể
- không tự đọc file, không tự parse, không tự tính toán, không tự ghi file

Nó chỉ:
1. gọi `OrderFileReader.readOrders(...)`
2. gọi `ReportCalculator.calculate(...)`
3. gọi `ReportWriter.write(...)`

=> đúng tinh thần orchestration layer.

---

## 4.2. `OrderFileReader`
Vai trò:
- đọc file đầu vào
- parse từng dòng CSV
- bỏ qua dòng lỗi
- log các lỗi dữ liệu

Đây là nơi xử lý:
- dòng trống
- thiếu cột
- amount sai định dạng

---

## 4.3. `ReportCalculator`
Vai trò:
- xử lý nghiệp vụ tính báo cáo
- lọc order có status = `COMPLETED`
- kiểm tra amount > ngưỡng cấu hình
- cộng tổng tiền
- thu thập order ID đủ điều kiện

Không đụng đến file, không log I/O, không ghi file.  
=> SRP rõ ràng.

---

## 4.4. `ReportWriter`
Vai trò:
- ghi kết quả báo cáo ra file
- không quan tâm file đầu vào được đọc thế nào
- không quan tâm logic tính toán ra sao

---

## 4.5. `OrderRecord` và `ReportResult`
Đây là các model trung gian giúp code:
- dễ đọc hơn
- tránh xử lý bằng `String[]`
- rõ nghĩa hơn rất nhiều so với việc nhớ `p[0]`, `p[1]`, `p[2]`

---

# 5) Những cải tiến nổi bật so với mã gốc

## 5.1. Tăng độ bền vững (Robustness)
- kiểm tra null
- dùng `try-with-resources`
- bỏ qua dòng CSV lỗi thay vì làm sập cả chương trình
- xử lý `NumberFormatException` an toàn
- validate số cột CSV

## 5.2. Tách trách nhiệm theo SRP
- đọc file riêng
- tính toán riêng
- ghi file riêng
- điều phối riêng

## 5.3. Clean Code tốt hơn rõ rệt
- tên biến rõ nghĩa
- method ngắn hơn
- code self-documenting hơn
- bỏ các tên mơ hồ kiểu `f`, `l`, `p`, `t`

## 5.4. Logging chuẩn hơn
- dùng `@Slf4j`
- log lúc bắt đầu đọc file
- log khi bỏ qua dòng lỗi
- log khi ghi báo cáo thành công

## 5.5. Giảm hardcode, tăng khả năng cấu hình
- ngưỡng `amount > 100` được đưa vào constructor:
  ```java
  new ReportCalculator(minimumCompletedAmount)
  ```
- input/output đi qua `Path` truyền từ ngoài

---

# 6) Kết luận ngắn gọn để nộp bài
Bài toán này phù hợp với kỹ thuật **Refinement Chain 3 vòng** vì mã nguồn gốc có nhiều vấn đề ở các tầng khác nhau:

- **Vòng 1** xử lý **độ bền vững khi chạy thật** (null, file lỗi, dòng CSV lỗi, parse số lỗi)
- **Vòng 2** xử lý **thiết kế và Clean Code** (SRP, naming, model hóa dữ liệu)
- **Vòng 3** xử lý **production-readiness** (logging, cấu hình hóa tham số, bỏ `System.out.println`)

Nhờ chia prompt thành 3 vòng cải tiến, AI sẽ:
- không bỏ sót yêu cầu
- tối ưu theo từng lớp vấn đề
- tạo ra mã nguồn cuối cùng gần với chuẩn doanh nghiệp hơn so với việc ra lệnh refactor một lần duy nhất.

---
# Đáp án tóm tắt
## Phân tích lỗi Clean Code
Mã gốc vi phạm SRP, đặt tên biến khó hiểu, không kiểm tra null/rỗng, xử lý ngoại lệ kém an toàn, không dùng try-with-resources, không logging chuẩn, hardcode logic và xử lý trực tiếp `String[]` thay vì mô hình hóa dữ liệu.

## Chuỗi Prompt 3 vòng
- **Vòng 1 – Robustness:** thêm null check, try-with-resources, bắt IOException/NumberFormatException, bỏ qua dòng lỗi.
- **Vòng 2 – Clean Code & SRP:** tách lớp/ phương thức theo trách nhiệm, đổi tên biến rõ nghĩa, thêm model dữ liệu.
- **Vòng 3 – Logging & Context Tuning:** dùng Lombok `@Slf4j`, thêm logging, cấu hình hóa ngưỡng amount và đường dẫn file.

## Kết quả cuối
Mã nguồn được refactor thành nhiều thành phần riêng (`ReportGenerator`, `OrderFileReader`, `ReportCalculator`, `ReportWriter`, `OrderRecord`, `ReportResult`) với logging, kiểm tra lỗi và khả năng mở rộng tốt hơn đáng kể.