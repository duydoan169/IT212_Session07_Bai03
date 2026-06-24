Phân Tích Lỗi Vi Phạm Clean Code
Đoạn code vi phạm 6 nguyên tắc Clean Code cơ bản:

Tên biến vô nghĩa: f, out, r, l, t, p, w không truyền đạt ý nghĩa gì -

sau 2 tuần người viết cũng không nhớ t là tổng tiền hay tổng đơn hàng,

p là price hay parsed array.
Vi phạm SRP (Single Responsibility Principle): Hàm gen() làm 4 việc cùng lúc:

đọc file CSV, lọc dữ liệu, tính tổng tiền, ghi file báo cáo -

mỗi khi logic tính tiền thay đổi phải sửa cùng chỗ với logic đọc/ghi file,

rủi ro phá vỡ các chức năng không liên quan rất cao.
Hardcode ngưỡng nghiệp vụ: Giá trị 100 (ngưỡng lọc amount) và chuỗi "COMPLETED"

nằm thẳng trong code - khi nghiệp vụ thay đổi ngưỡng thành 200,

phải tìm trong code thay vì cập nhật config.
Không xử lý ngoại lệ: Dùng throws Exception chung chung thay vì bắt cụ thể -

nếu một dòng CSV có amount không phải số, NumberFormatException sẽ làm sập

toàn bộ quá trình thay vì bỏ qua dòng lỗi đó.
Không đóng resource an toàn: r.close() và w.close() được gọi trực tiếp -

nếu exception xảy ra trước khi close() chạy, file sẽ bị giữ lock,

gây memory leak và lỗi khó debug. Cần dùng try-with-resources.
Không có Logging: System.out.println("Done processing") không đủ thông tin -

không ghi lại số dòng đã xử lý, số dòng lỗi, tổng tiền cuối cùng,

không có timestamp hay log level để tích hợp với hệ thống monitoring.


Vòng 1 - Prompt Robustness
Hãy đóng vai một Java Senior Developer chuyên hệ thống xử lý file dữ liệu lớn.

Đây là đoạn code cần được cải thiện:

---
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
---

Nhiệm vụ vòng 1: Chỉ tập trung bổ sung Robustness và xử lý lỗi an toàn.
Chưa cần tách class hay thêm Logging ở vòng này.

Hãy bổ sung đầy đủ các cải tiến sau:
- Kiểm tra đường dẫn file đầu vào và đầu ra không được null hoặc rỗng
- Chuyển toàn bộ thao tác đọc/ghi file sang try-with-resources
  để đảm bảo file được đóng đúng cách kể cả khi exception xảy ra
- Với mỗi dòng CSV: bắt NumberFormatException khi parse amount,
  bắt ArrayIndexOutOfBoundsException khi dòng thiếu cột,
  in cảnh báo ra stderr và BỎ QUA dòng lỗi đó (không làm sập luồng)
- Bắt IOException ở tầng ngoài cùng và ném lại với message rõ ràng
- Sử dụng Java 17
- Giữ nguyên tên class và tên method gen() ở vòng này
- Chú thích từng thay đổi bằng tiếng Việt

Vòng 2 - Prompt Clean Code & SRP
Tiếp tục cải tiến class ReportGenerator vừa hoàn thành ở vòng 1.
Giữ nguyên toàn bộ logic xử lý lỗi và try-with-resources đã có.

Nhiệm vụ vòng 2: Tập trung vào Clean Code và tách trách nhiệm theo SRP.

Cải tiến 1 - Đổi tên biến và method:
Đổi toàn bộ tên biến viết tắt sang tên rõ nghĩa theo chuẩn camelCase:
- f → inputFilePath, out → outputFilePath
- r → fileReader, l → currentLine, t → totalAmount
- p → csvColumns, w → reportWriter, list → qualifiedOrderIds
- gen() → generateReport()

Cải tiến 2 - Tách trách nhiệm theo SRP:
Tách hàm generateReport() thành 3 method private riêng biệt,
mỗi method chỉ làm đúng một việc:
- readOrdersFromCsv(String inputFilePath): đọc file CSV và trả về List<String[]>
- filterAndCalculate(List<String[]> rawOrders): lọc đơn COMPLETED có amount > 100,
  trả về một object ReportData chứa totalAmount và qualifiedOrderIds
- writeReport(ReportData reportData, String outputFilePath): ghi file báo cáo

Cải tiến 3 - Tạo inner record ReportData:
Tạo Java record ReportData(double totalAmount, List<String> qualifiedOrderIds)
để truyền dữ liệu giữa các method thay vì dùng biến tạm.

Ràng buộc:
- Không thay đổi logic nghiệp vụ (ngưỡng 100, trạng thái COMPLETED)
- Chú thích bằng tiếng Việt tại các điểm tách method mới

Vòng 3 - Prompt Logging & Context Tuning
Tiếp tục cải tiến class ReportGenerator đã hoàn thành ở vòng 2.
Giữ nguyên toàn bộ cấu trúc SRP và tên biến đã cải thiện.

Nhiệm vụ vòng 3: Bổ sung Logging chuyên nghiệp và loại bỏ hardcode.

Cải tiến 1 - Tích hợp Lombok @Slf4j:
Thay thế hoàn toàn System.out.println() và System.err.println()
bằng @Slf4j của Lombok theo đúng 3 mức log:
- log.info() khi: bắt đầu đọc file, hoàn thành đọc file (kèm số dòng đọc được),
  bắt đầu ghi báo cáo, ghi báo cáo thành công (kèm tổng tiền và số đơn hàng)
- log.warn() khi: bỏ qua một dòng CSV lỗi (kèm nội dung dòng đó và lý do)
- log.error() khi: IOException xảy ra (kèm đường dẫn file và stack trace)

Cải tiến 2 - Trích xuất hardcode ra hằng số hoặc tham số:
- Ngưỡng lọc amount (100) → hằng số private static final MINIMUM_AMOUNT_THRESHOLD
- Trạng thái lọc ("COMPLETED") → hằng số private static final COMPLETED_STATUS
- Chỉ số cột CSV (0, 1, 2) → hằng số INDEX_ORDER_ID, INDEX_AMOUNT, INDEX_STATUS
- Prefix dòng output ("Total:", "Order ID:") → hằng số tương ứng

Cải tiến 3 - Dùng BigDecimal thay double:
Thay kiểu double bằng BigDecimal cho totalAmount để tránh sai số
làm tròn tiền tệ, dùng RoundingMode.HALF_UP khi cần.

Ràng buộc:
- Spring Boot 3.x, Java 17, Lombok
- Không thay đổi public interface của class (tên class, tên method, tham số)
- Chú thích từng thay đổi bằng tiếng Việt

Mã Nguồn Java Hoàn Chỉnh Sau 3 Vòng Cải Tiến
javaimport lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.List;

/**
* Class tạo báo cáo đơn hàng từ file CSV đầu vào.
* Mỗi method chỉ đảm nhận một trách nhiệm duy nhất theo nguyên tắc SRP.
  */
  @Slf4j
  public class ReportGenerator {

  // Ngưỡng lọc số tiền tối thiểu - tách ra hằng số để dễ thay đổi theo nghiệp vụ
  private static final BigDecimal MINIMUM_AMOUNT_THRESHOLD = new BigDecimal("100");

  // Trạng thái đơn hàng được tính vào báo cáo
  private static final String COMPLETED_STATUS = "COMPLETED";

  // Chỉ số các cột trong file CSV
  private static final int INDEX_ORDER_ID = 0;
  private static final int INDEX_AMOUNT   = 1;
  private static final int INDEX_STATUS   = 2;

  // Số cột tối thiểu mỗi dòng CSV phải có
  private static final int REQUIRED_COLUMN_COUNT = 3;

  // Prefix các dòng trong file báo cáo đầu ra
  private static final String OUTPUT_PREFIX_TOTAL    = "Total: ";
  private static final String OUTPUT_PREFIX_ORDER_ID = "Order ID: ";

  /**
    * Chứa kết quả sau khi lọc và tính toán từ dữ liệu thô.
    * Dùng Java record để đảm bảo immutability cho dữ liệu tài chính.
      */
      record ReportData(BigDecimal totalAmount, List<String> qualifiedOrderIds) {}

  /**
    * Điểm vào chính: điều phối toàn bộ quy trình tạo báo cáo.
    * Method này chỉ điều phối các bước, không tự thực hiện bất kỳ bước nào.
    *
    * @param inputFilePath  Đường dẫn file CSV đầu vào
    * @param outputFilePath Đường dẫn file báo cáo đầu ra
    * @throws IOException nếu không đọc được file đầu vào hoặc không ghi được file đầu ra
      */
      public void generateReport(String inputFilePath, String outputFilePath) throws IOException {

      // Kiểm tra tham số đầu vào không được null hoặc rỗng
      if (inputFilePath == null || inputFilePath.isBlank()) {
      throw new IllegalArgumentException("Đường dẫn file đầu vào không được để trống.");
      }
      if (outputFilePath == null || outputFilePath.isBlank()) {
      throw new IllegalArgumentException("Đường dẫn file đầu ra không được để trống.");
      }

      log.info("Bắt đầu tạo báo cáo - file đầu vào: {}, file đầu ra: {}",
      inputFilePath, outputFilePath);

      try {
      // Bước 1: Đọc dữ liệu thô từ file CSV
      List<String[]> rawOrders = readOrdersFromCsv(inputFilePath);

           // Bước 2: Lọc và tính toán theo điều kiện nghiệp vụ
           ReportData reportData = filterAndCalculate(rawOrders);

           // Bước 3: Ghi kết quả ra file báo cáo
           writeReport(reportData, outputFilePath);

           log.info("Hoàn thành tạo báo cáo - tổng tiền: {}, số đơn hàng hợp lệ: {}",
               reportData.totalAmount(), reportData.qualifiedOrderIds().size());

      } catch (IOException e) {
      log.error("Lỗi I/O khi tạo báo cáo - file đầu vào: {}, lỗi: {}",
      inputFilePath, e.getMessage(), e);
      throw new IOException(
      "Không thể tạo báo cáo từ file: " + inputFilePath, e);
      }
      }

  /**
    * Trách nhiệm 1: Đọc file CSV và trả về danh sách các dòng đã tách cột.
    * Dòng nào lỗi định dạng sẽ bị bỏ qua kèm log cảnh báo, không làm sập luồng.
    *
    * @param inputFilePath Đường dẫn file CSV cần đọc
    * @return Danh sách mảng String, mỗi phần tử là một dòng CSV đã tách cột
      */
      private List<String[]> readOrdersFromCsv(String inputFilePath) throws IOException {
      List<String[]> rawOrders = new ArrayList<>();
      int lineNumber = 0;

      log.info("Bắt đầu đọc file CSV: {}", inputFilePath);

      // try-with-resources đảm bảo fileReader được đóng kể cả khi exception xảy ra
      try (BufferedReader fileReader = new BufferedReader(new FileReader(inputFilePath))) {
      String currentLine;

           while ((currentLine = fileReader.readLine()) != null) {
               lineNumber++;

               // Bỏ qua dòng rỗng hoặc chỉ có khoảng trắng
               if (currentLine.isBlank()) {
                   log.warn("Bỏ qua dòng {} vì rỗng - file: {}", lineNumber, inputFilePath);
                   continue;
               }

               String[] csvColumns = currentLine.split(",");

               // Kiểm tra số cột tối thiểu để tránh ArrayIndexOutOfBoundsException
               if (csvColumns.length < REQUIRED_COLUMN_COUNT) {
                   log.warn("Bỏ qua dòng {} vì thiếu cột (cần {}, có {}) - nội dung: '{}'",
                       lineNumber, REQUIRED_COLUMN_COUNT, csvColumns.length, currentLine);
                   continue;
               }

               rawOrders.add(csvColumns);
           }
      }

      log.info("Đọc file CSV hoàn thành - tổng số dòng hợp lệ: {}, file: {}",
      rawOrders.size(), inputFilePath);

      return rawOrders;
      }

  /**
    * Trách nhiệm 2: Lọc đơn hàng theo điều kiện nghiệp vụ và tính tổng tiền.
    * Chỉ lấy đơn có trạng thái COMPLETED và amount > MINIMUM_AMOUNT_THRESHOLD.
    * Dùng BigDecimal để tránh sai số làm tròn tiền tệ.
    *
    * @param rawOrders Danh sách dòng CSV thô từ bước đọc file
    * @return ReportData chứa tổng tiền và danh sách mã đơn hàng đủ điều kiện
      */
      private ReportData filterAndCalculate(List<String[]> rawOrders) {
      BigDecimal totalAmount = BigDecimal.ZERO;
      List<String> qualifiedOrderIds = new ArrayList<>();

      for (String[] csvColumns : rawOrders) {
      String orderId = csvColumns[INDEX_ORDER_ID].trim();
      String status  = csvColumns[INDEX_STATUS].trim();
      String amountRaw = csvColumns[INDEX_AMOUNT].trim();

           // Lọc theo trạng thái đơn hàng
           if (!COMPLETED_STATUS.equals(status)) {
               continue;
           }

           // Parse amount - bỏ qua dòng nếu không phải số hợp lệ
           BigDecimal amount;
           try {
               amount = new BigDecimal(amountRaw).setScale(2, RoundingMode.HALF_UP);
           } catch (NumberFormatException e) {
               log.warn("Bỏ qua đơn hàng '{}' vì amount không hợp lệ: '{}'", orderId, amountRaw);
               continue;
           }

           // Lọc theo ngưỡng số tiền tối thiểu
           if (amount.compareTo(MINIMUM_AMOUNT_THRESHOLD) <= 0) {
               continue;
           }

           // Cộng dồn tổng tiền và ghi nhận mã đơn hàng đủ điều kiện
           totalAmount = totalAmount.add(amount);
           qualifiedOrderIds.add(orderId);
      }

      return new ReportData(totalAmount, qualifiedOrderIds);
      }

  /**
    * Trách nhiệm 3: Ghi dữ liệu báo cáo ra file đầu ra.
    * Không thực hiện bất kỳ tính toán nào, chỉ ghi dữ liệu đã được chuẩn bị sẵn.
    *
    * @param reportData     Dữ liệu báo cáo đã được tính toán
    * @param outputFilePath Đường dẫn file đầu ra
      */
      private void writeReport(ReportData reportData, String outputFilePath) throws IOException {
      log.info("Bắt đầu ghi báo cáo ra file: {}", outputFilePath);

      // try-with-resources đảm bảo reportWriter được flush và đóng đúng cách
      try (PrintWriter reportWriter = new PrintWriter(new FileWriter(outputFilePath))) {

           // Ghi dòng tổng tiền
           reportWriter.println(OUTPUT_PREFIX_TOTAL + reportData.totalAmount());

           // Ghi từng mã đơn hàng đủ điều kiện
           for (String orderId : reportData.qualifiedOrderIds()) {
               reportWriter.println(OUTPUT_PREFIX_ORDER_ID + orderId);
           }
      }

      log.info("Ghi báo cáo thành công - file: {}, tổng tiền: {}, số đơn hàng: {}",
      outputFilePath,
      reportData.totalAmount(),
      reportData.qualifiedOrderIds().size());
      }
      }