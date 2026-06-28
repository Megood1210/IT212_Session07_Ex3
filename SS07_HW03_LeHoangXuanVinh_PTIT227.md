*Các lỗi vi phạm Clean Code của mã nguồn trên
-Vi phạm Robustness
+Không kiểm tra dữ liệu đầu vào
+Ném Exception tổng quát. Đây là bad practice vì che giấu nguyên nhân thực sự, khó debug, khó xử lý theo từng loại lỗi.
+Không xử lý NumberFormatException
+Không xử lý dữ liệu CSV lỗi
-Vi phạm SRP
+Phương thức gen(...) đang làm quá nhiều việc
-Vi phạm Naming Convention
+Tên biến quá ngắn
-Vi phạm Resource Management
r.close();
w.close();
+Nếu exception xảy ra giữa chừngclose() không được gọi.
-Hardcode Logic: if (amt > 100)
+Giá trị 100 bị hardcode.
-Logging Kém
+System.out.println(...) không phù hợp môi trường production.
*Nội dung Prompt tương ứng với vòng 1
"Role:Bạn là Senior Java Developer.

Goal:Tăng độ ổn định (Robustness) của đoạn code ReportGenerator.

Context:
Đây là chương trình đọc file CSV đơn hàng, tính tổng giá trị các đơn COMPLETED có amount > 100 và xuất báo cáo.

Yêu cầu:
1. Kiểm tra tham số inputFile và outputFile không được null hoặc rỗng.
2. Xử lý IOException an toàn.
3. Xử lý NumberFormatException.
4. Nếu một dòng dữ liệu lỗi:
   - Không làm sập chương trình.
   - Bỏ qua dòng đó.
5. Nếu số cột CSV không đủ thì bỏ qua.
6. Sử dụng try-with-resources.
7. Không sử dụng throws Exception tổng quát.

Format:
Trả về mã nguồn Java hoàn chỉnh và giải thích các điểm cải tiến."
*Nội dung Prompt tương ứng với vòng 2
"Role:Bạn là Java Tech Lead chuyên về Clean Code.

Goal:Refactor mã nguồn theo nguyên tắc Single Responsibility Principle (SRP).

Context:
Sử dụng kết quả của vòng 1.

Yêu cầu:
1. Tách trách nhiệm:
   - Đọc file
   - Xử lý dữ liệu
   - Ghi báo cáo
2. Đổi tên biến theo CamelCase rõ nghĩa.
3. Tạo các lớp hoặc phương thức chuyên biệt.
4. Loại bỏ các biến tên ngắn như:
   - r
   - w
   - l
   - p
   - t
5. Tăng khả năng bảo trì và kiểm thử.

Format:
Trả về mã nguồn Java hoàn chỉnh sau refactor."
*Nội dung Prompt tương ứng với vòng 3
"Role:Bạn là Enterprise Java Architect.
Goal:Đưa mã nguồn lên chuẩn Production.

Context:
Sử dụng kết quả của vòng 2.

Yêu cầu:
1. Tích hợp Lombok.
2. Sử dụng @Slf4j thay cho System.out.println.
3. Trích xuất giá trị hardcode:
   amount > 100
   thành tham số cấu hình.
4. Log:
   - Bắt đầu xử lý file
   - Dòng dữ liệu lỗi
   - Kết thúc xử lý
5. Thiết kế để dễ tích hợp Spring Boot sau này.

Format:
Trả về mã nguồn Java hoàn chỉnh có chú thích."
*Mã nguồn Java hoàn chỉnh sau tối ưu do AI sinh ra
-OrderRecord
public record OrderRecord(
        String orderId,
        double amount,
        String status
) {
}
-ReportData
import java.util.List;

public record ReportData(
        double totalAmount,
        List<String> completedOrderIds
) {
}
-CsvOrderReader
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class CsvOrderReader {

    public List<OrderRecord> readOrders(String inputFile)
            throws IOException {

        List<OrderRecord> orders = new ArrayList<>();

        try (BufferedReader reader =
                     Files.newBufferedReader(Path.of(inputFile))) {

            String line;

            while ((line = reader.readLine()) != null) {

                try {

                    String[] columns = line.split(",");

                    if (columns.length < 3) {

                        log.warn(
                                "Bỏ qua dòng thiếu dữ liệu: {}",
                                line);

                        continue;
                    }

                    String orderId = columns[0].trim();

                    double amount =
                            Double.parseDouble(
                                    columns[1].trim());

                    String status =
                            columns[2].trim();

                    orders.add(
                            new OrderRecord(
                                    orderId,
                                    amount,
                                    status));

                } catch (NumberFormatException ex) {

                    log.warn(
                            "Amount không hợp lệ: {}",
                            line);
                }
            }
        }

        return orders;
    }
}
-ReportCalculator
import java.util.ArrayList;
import java.util.List;

public class ReportCalculator {

    public ReportData calculate(
            List<OrderRecord> orders,
            double minimumAmount) {

        double totalAmount = 0;

        List<String> completedOrderIds =
                new ArrayList<>();

        for (OrderRecord order : orders) {

            if ("COMPLETED".equals(order.status())
                    && order.amount() > minimumAmount) {

                totalAmount += order.amount();

                completedOrderIds.add(
                        order.orderId());
            }
        }

        return new ReportData(
                totalAmount,
                completedOrderIds);
    }
}
-ReportWriter
import java.io.IOException;
import java.io.PrintWriter;
import java.nio.file.Files;
import java.nio.file.Path;

public class ReportWriter {

    public void writeReport(
            String outputFile,
            ReportData reportData)
            throws IOException {

        try (PrintWriter writer =
                     new PrintWriter(
                             Files.newBufferedWriter(
                                     Path.of(outputFile)))) {

            writer.println(
                    "Total: "
                            + reportData.totalAmount());

            for (String orderId :
                    reportData.completedOrderIds()) {

                writer.println(
                        "Order ID: "
                                + orderId);
            }
        }
    }
}
-ReportGenerator
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.util.List;
import java.util.Objects;

@Slf4j
@RequiredArgsConstructor
public class ReportGenerator {

    private final CsvOrderReader orderReader;
    private final ReportCalculator reportCalculator;
    private final ReportWriter reportWriter;

    private final double minimumAmount;

    public void generateReport(
            String inputFile,
            String outputFile) {

        Objects.requireNonNull(
                inputFile,
                "inputFile không được null");

        Objects.requireNonNull(
                outputFile,
                "outputFile không được null");

        try {

            log.info(
                    "Bắt đầu xử lý file {}",
                    inputFile);

            List<OrderRecord> orders =
                    orderReader.readOrders(
                            inputFile);

            ReportData reportData =
                    reportCalculator.calculate(
                            orders,
                            minimumAmount);

            reportWriter.writeReport(
                    outputFile,
                    reportData);

            log.info(
                    "Hoàn thành xử lý file {}",
                    inputFile);

        } catch (IOException ex) {

            log.error(
                    "Lỗi xử lý báo cáo",
                    ex);
        }
    }
}