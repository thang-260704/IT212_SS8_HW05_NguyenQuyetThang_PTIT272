# IT212_SS8_HW05 - Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch

// Mô tả ý đồ thiết kế quy trình đối soát giao dịch

Trong bài này, em thiết kế quy trình 3 bước để dùng AI hỗ trợ xây dựng hệ thống đối soát giao dịch cho SecureBank. Vì dữ liệu giao dịch đến từ hai nguồn khác nhau là Core Banking và đối tác Visa/Mastercard, hệ thống cần kiểm tra các lỗi lệch số tiền, lệch trạng thái và lệch thời gian.

Bước 1 tập trung so sánh hai phương án kiến trúc đối soát: xử lý trực tiếp trong bộ nhớ bằng Java Collection hoặc xử lý ở tầng database bằng SQL Join. Mục tiêu là đánh giá hiệu năng, RAM và khả năng mở rộng khi số lượng giao dịch lên tới 5 triệu giao dịch/ngày.

Bước 2 tập trung vào kịch bản lỗi thực tế về múi giờ. Core Banking dùng GMT+7 trong khi đối tác dùng GMT+0. Nếu không chuẩn hóa thời gian về UTC trước khi so sánh, hệ thống có thể báo lệch sai.

Bước 3 yêu cầu AI sinh mã nguồn Java Spring Boot cho `ReconciliationService`, có chuẩn hóa thời gian bằng `ZonedDateTime`, so sánh theo transaction ID, phát hiện lệch số tiền hoặc trạng thái, đồng thời ghi log chi tiết bằng `@Slf4j`.

// Prompt bước 1 - Options & Trade-offs

```text
Bạn là một System Designer có kinh nghiệm thiết kế hệ thống đối soát giao dịch cho ngân hàng.

Bối cảnh:
SecureBank mỗi ngày nhận 2 nguồn dữ liệu:
1. Danh sách giao dịch từ Core Banking.
2. Danh sách giao dịch đối soát từ đối tác Visa/Mastercard.

Mục tiêu:
Thiết kế giải pháp Reconciliation System để phát hiện giao dịch bị lệch số tiền, lệch trạng thái hoặc lệch thời gian giữa hai hệ thống.

Nhiệm vụ:
Hãy đề xuất và so sánh 2 phương án đối soát:
1. Phương án 1: Đối soát trực tiếp trong bộ nhớ bằng cách nạp toàn bộ 2 danh sách vào Java Collection.
2. Phương án 2: Đối soát ở tầng database bằng SQL Join.

Yêu cầu so sánh theo các tiêu chí:
- Hiệu năng xử lý.
- Mức tiêu thụ RAM.
- Khả năng mở rộng khi số lượng giao dịch lên tới 5 triệu giao dịch/ngày.
- Độ phức tạp triển khai.
- Khả năng audit và truy vết lỗi.
- Mức độ phù hợp với hệ thống ngân hàng.

Định dạng đầu ra:
- Bảng so sánh.
- Phân tích trade-offs.
- Kết luận phương án phù hợp cho SecureBank.
```

// Prompt bước 2 - What-if Scenario về lệch múi giờ

```text
Tiếp tục với bài toán đối soát giao dịch của SecureBank.

What-if Scenario:
Core Banking lưu thời gian giao dịch theo múi giờ GMT+7, còn đối tác Visa/Mastercard gửi thời gian theo GMT+0. Nếu hệ thống so sánh ngày giờ trực tiếp bằng LocalDateTime, giao dịch có thể bị báo lệch thời gian sai dù thực chất là cùng một thời điểm.

Nhiệm vụ:
1. Phân tích vì sao lệch múi giờ GMT+7 và GMT+0 có thể làm sai kết quả đối soát.
2. Giải thích vì sao không nên dùng LocalDateTime đơn thuần cho dữ liệu giao dịch quốc tế.
3. Đề xuất cách chuẩn hóa thời gian bằng Java 8 Date Time API:
   - ZonedDateTime
   - ZoneId
   - withZoneSameInstant(ZoneOffset.UTC)
4. Mô tả flow xử lý:
   - Nhận transaction time từ Core Banking.
   - Gắn ZoneId Asia/Ho_Chi_Minh.
   - Nhận transaction time từ Visa/Mastercard.
   - Gắn ZoneOffset.UTC.
   - Chuyển cả hai về UTC trước khi so sánh.
5. Đưa ví dụ minh họa:
   - Core Banking: 2026-06-25T14:00:00 GMT+7
   - Visa: 2026-06-25T07:00:00 GMT+0
   - Kết luận hai thời điểm này thực chất bằng nhau sau khi chuẩn hóa UTC.

Định dạng đầu ra:
- Phân tích lỗi.
- Giải pháp chuẩn hóa.
- Flow xử lý.
- Ví dụ minh họa.
```

// Prompt bước 3 - Code Generation with CoT

```text
Bạn là một Senior Java Developer chuyên xây dựng hệ thống đối soát giao dịch trong Spring Boot.

Hãy viết mã nguồn Java Spring Boot cho ReconciliationService với method:

public List<ReconciliationResult> reconcile(
    List<Transaction> coreTxns,
    List<Transaction> partnerTxns
)

Bối cảnh:
- coreTxns là danh sách giao dịch từ Core Banking.
- partnerTxns là danh sách giao dịch từ Visa/Mastercard.
- Cần so sánh giao dịch theo transactionId.
- Nếu cùng ID nhưng lệch amount, status hoặc thời gian sau khi chuẩn hóa UTC thì tạo bản ghi lỗi ReconciliationResult.
- Nếu giao dịch có ở Core nhưng không có ở Partner cũng tạo bản ghi lỗi.
- Nếu giao dịch có ở Partner nhưng không có ở Core cũng tạo bản ghi lỗi.

Yêu cầu CoT:
Trước khi viết code, hãy trình bày:
1. Cách tạo Map theo transactionId để tra cứu nhanh.
2. Cách chuẩn hóa thời gian về UTC bằng ZonedDateTime.
3. Cách so sánh amount, status và thời gian.
4. Cách tạo ReconciliationResult cho từng loại lỗi.
5. Sau đó mới sinh mã nguồn Java hoàn chỉnh.

Ràng buộc kỹ thuật:
- Sử dụng Java 17.
- Sử dụng Spring Boot.
- Dùng Lombok @Slf4j để log chi tiết.
- Dùng BigDecimal để so sánh số tiền.
- Dùng ZonedDateTime để chuẩn hóa thời gian.
- Không làm sập toàn bộ tiến trình nếu gặp một transaction lỗi, mà ghi log và tạo kết quả lỗi.
- Code cần có các class:
  - Transaction
  - ReconciliationResult
  - ReconciliationIssueType enum
  - ReconciliationService
```

// Log chat lượt 1 - So sánh 2 phương án đối soát

```text
USER:

Bạn là một System Designer có kinh nghiệm thiết kế hệ thống đối soát giao dịch cho ngân hàng.

Bối cảnh:
SecureBank mỗi ngày nhận 2 nguồn dữ liệu:
1. Danh sách giao dịch từ Core Banking.
2. Danh sách giao dịch đối soát từ đối tác Visa/Mastercard.

Mục tiêu:
Thiết kế giải pháp Reconciliation System để phát hiện giao dịch bị lệch số tiền, lệch trạng thái hoặc lệch thời gian giữa hai hệ thống.

Nhiệm vụ:
Hãy đề xuất và so sánh 2 phương án đối soát:
1. Phương án 1: Đối soát trực tiếp trong bộ nhớ bằng cách nạp toàn bộ 2 danh sách vào Java Collection.
2. Phương án 2: Đối soát ở tầng database bằng SQL Join.

Yêu cầu so sánh theo các tiêu chí:
- Hiệu năng xử lý.
- Mức tiêu thụ RAM.
- Khả năng mở rộng khi số lượng giao dịch lên tới 5 triệu giao dịch/ngày.
- Độ phức tạp triển khai.
- Khả năng audit và truy vết lỗi.
- Mức độ phù hợp với hệ thống ngân hàng.
```

```text
AI RESPONSE:

BẢNG SO SÁNH PHƯƠNG ÁN ĐỐI SOÁT

| Tiêu chí | Java Collection trong bộ nhớ | SQL Join ở tầng Database |
|---|---|---|
| Hiệu năng xử lý | Nhanh với dữ liệu nhỏ đến trung bình, nhưng giảm mạnh khi dữ liệu quá lớn | Tốt hơn với dữ liệu lớn nếu có index đúng |
| RAM | Tiêu thụ RAM rất cao vì phải nạp toàn bộ 2 danh sách vào JVM | Tiêu thụ RAM JVM thấp hơn, database chịu trách nhiệm xử lý |
| Khả năng mở rộng 5 triệu giao dịch/ngày | Kém nếu không chia batch, dễ OutOfMemoryError | Tốt hơn, có thể tối ưu bằng index, partition, batch query |
| Độ phức tạp triển khai | Dễ triển khai ban đầu | Cần thiết kế bảng staging, index, query join, batch job |
| Audit và truy vết | Khó audit nếu chỉ xử lý trong memory | Dễ audit hơn vì dữ liệu đối soát và lỗi có thể lưu trong DB |
| Phù hợp ngân hàng | Phù hợp prototype hoặc file nhỏ | Phù hợp production hơn |

PHÂN TÍCH TRADE-OFFS

Phương án Java Collection dễ viết code, dễ test và phù hợp khi dữ liệu ít. Tuy nhiên, với 5 triệu giao dịch/ngày, việc nạp toàn bộ dữ liệu vào RAM có thể gây áp lực lớn cho JVM. Nếu mỗi giao dịch chứa nhiều trường dữ liệu, hệ thống có thể gặp OutOfMemoryError hoặc GC pause lớn.

Phương án SQL Join phù hợp hơn với dữ liệu lớn. Ta có thể import dữ liệu từ Core Banking và Visa vào bảng staging, tạo index theo transaction_id, sau đó dùng LEFT JOIN, RIGHT JOIN hoặc FULL OUTER JOIN để tìm giao dịch thiếu hoặc lệch. Cách này cũng dễ lưu lại kết quả lỗi phục vụ audit.

KẾT LUẬN

Với SecureBank và khối lượng 5 triệu giao dịch/ngày, phương án phù hợp hơn là đối soát ở tầng database bằng SQL Join hoặc batch processing theo từng phần. Java Collection có thể dùng cho dữ liệu nhỏ hoặc bước kiểm thử, nhưng không nên là phương án chính trong production.
```

// Log chat lượt 2 - Xử lý lệch múi giờ bằng ZonedDateTime

```text
USER:

Tiếp tục với bài toán đối soát giao dịch của SecureBank.

What-if Scenario:
Core Banking lưu thời gian giao dịch theo múi giờ GMT+7, còn đối tác Visa/Mastercard gửi thời gian theo GMT+0. Nếu hệ thống so sánh ngày giờ trực tiếp bằng LocalDateTime, giao dịch có thể bị báo lệch thời gian sai dù thực chất là cùng một thời điểm.

Nhiệm vụ:
1. Phân tích vì sao lệch múi giờ GMT+7 và GMT+0 có thể làm sai kết quả đối soát.
2. Giải thích vì sao không nên dùng LocalDateTime đơn thuần cho dữ liệu giao dịch quốc tế.
3. Đề xuất cách chuẩn hóa thời gian bằng Java 8 Date Time API:
   - ZonedDateTime
   - ZoneId
   - withZoneSameInstant(ZoneOffset.UTC)
4. Mô tả flow xử lý:
   - Nhận transaction time từ Core Banking.
   - Gắn ZoneId Asia/Ho_Chi_Minh.
   - Nhận transaction time từ Visa/Mastercard.
   - Gắn ZoneOffset.UTC.
   - Chuyển cả hai về UTC trước khi so sánh.
5. Đưa ví dụ minh họa:
   - Core Banking: 2026-06-25T14:00:00 GMT+7
   - Visa: 2026-06-25T07:00:00 GMT+0
   - Kết luận hai thời điểm này thực chất bằng nhau sau khi chuẩn hóa UTC.
```

```text
AI RESPONSE:

PHÂN TÍCH LỖI LỆCH MÚI GIỜ

Nếu Core Banking lưu thời gian theo GMT+7 còn Visa gửi thời gian theo GMT+0, hai hệ thống có thể biểu diễn cùng một thời điểm bằng hai giá trị giờ khác nhau.

Ví dụ:
- Core Banking: 2026-06-25T14:00:00 GMT+7
- Visa: 2026-06-25T07:00:00 GMT+0

Nếu so sánh trực tiếp bằng LocalDateTime:
2026-06-25T14:00:00 khác 2026-06-25T07:00:00

Hệ thống sẽ kết luận sai là lệch thời gian, mặc dù thực tế hai giá trị này cùng đại diện cho một thời điểm.

VÌ SAO KHÔNG NÊN DÙNG LOCALDATETIME ĐƠN THUẦN

LocalDateTime chỉ chứa ngày và giờ, không chứa thông tin múi giờ. Vì vậy, nó không đủ để biểu diễn thời điểm tuyệt đối trong các hệ thống quốc tế.

Với dữ liệu ngân hàng và đối tác quốc tế, cần dùng ZonedDateTime hoặc Instant để đảm bảo so sánh đúng thời điểm thực tế.

GIẢI PHÁP CHUẨN HÓA BẰNG ZONEDDATETIME

Flow xử lý:

1. Nhận thời gian từ Core Banking:
   LocalDateTime coreLocalTime = 2026-06-25T14:00:00
   Gắn ZoneId Asia/Ho_Chi_Minh.

2. Nhận thời gian từ Visa:
   LocalDateTime partnerLocalTime = 2026-06-25T07:00:00
   Gắn ZoneOffset.UTC.

3. Chuyển cả hai về UTC:
   coreUtc = coreZonedTime.withZoneSameInstant(ZoneOffset.UTC)
   partnerUtc = partnerZonedTime.withZoneSameInstant(ZoneOffset.UTC)

4. So sánh coreUtc và partnerUtc.

VÍ DỤ MINH HỌA

Core Banking:
2026-06-25T14:00:00 Asia/Ho_Chi_Minh

Chuyển về UTC:
2026-06-25T07:00:00Z

Visa:
2026-06-25T07:00:00 UTC

Chuyển về UTC:
2026-06-25T07:00:00Z

Kết luận:
Hai thời điểm bằng nhau sau khi chuẩn hóa UTC, nên không được đánh dấu là lệch thời gian.
```

// Log chat lượt 3 - Sinh mã nguồn Java ReconciliationService

```text
USER:

Bạn là một Senior Java Developer chuyên xây dựng hệ thống đối soát giao dịch trong Spring Boot.

Hãy viết mã nguồn Java Spring Boot cho ReconciliationService với method:

public List<ReconciliationResult> reconcile(
    List<Transaction> coreTxns,
    List<Transaction> partnerTxns
)

Bối cảnh:
- coreTxns là danh sách giao dịch từ Core Banking.
- partnerTxns là danh sách giao dịch từ Visa/Mastercard.
- Cần so sánh giao dịch theo transactionId.
- Nếu cùng ID nhưng lệch amount, status hoặc thời gian sau khi chuẩn hóa UTC thì tạo bản ghi lỗi ReconciliationResult.
- Nếu giao dịch có ở Core nhưng không có ở Partner cũng tạo bản ghi lỗi.
- Nếu giao dịch có ở Partner nhưng không có ở Core cũng tạo bản ghi lỗi.

Yêu cầu CoT:
Trước khi viết code, hãy trình bày:
1. Cách tạo Map theo transactionId để tra cứu nhanh.
2. Cách chuẩn hóa thời gian về UTC bằng ZonedDateTime.
3. Cách so sánh amount, status và thời gian.
4. Cách tạo ReconciliationResult cho từng loại lỗi.
5. Sau đó mới sinh mã nguồn Java hoàn chỉnh.

Ràng buộc kỹ thuật:
- Sử dụng Java 17.
- Sử dụng Spring Boot.
- Dùng Lombok @Slf4j để log chi tiết.
- Dùng BigDecimal để so sánh số tiền.
- Dùng ZonedDateTime để chuẩn hóa thời gian.
- Không làm sập toàn bộ tiến trình nếu gặp một transaction lỗi, mà ghi log và tạo kết quả lỗi.
- Code cần có các class:
  - Transaction
  - ReconciliationResult
  - ReconciliationIssueType enum
  - ReconciliationService
```

```text
AI RESPONSE:

PHÂN TÍCH TRƯỚC KHI VIẾT CODE

1. Tạo Map theo transactionId

Để tránh so sánh lồng nhau O(N^2), ta chuyển danh sách partnerTxns thành Map<String, Transaction>. Khi duyệt coreTxns, có thể tìm giao dịch partner tương ứng theo ID trong O(1).

Tương tự, sau khi duyệt coreTxns, ta kiểm tra các giao dịch partner không tồn tại trong core map để phát hiện giao dịch chỉ có ở partner.

2. Chuẩn hóa thời gian về UTC

Core Banking dùng Asia/Ho_Chi_Minh, còn partner dùng UTC.
Mỗi transaction sẽ có LocalDateTime và ZoneId.
Ta chuyển về UTC bằng:

zonedDateTime.withZoneSameInstant(ZoneOffset.UTC)

Sau đó so sánh thời điểm UTC.

3. So sánh amount, status và thời gian

- Amount dùng BigDecimal.compareTo() để tránh sai lệch do scale.
- Status dùng equalsIgnoreCase hoặc chuẩn hóa uppercase.
- Time dùng ZonedDateTime sau khi chuyển UTC.

4. Tạo ReconciliationResult

Các loại lỗi:
- MISSING_IN_PARTNER
- MISSING_IN_CORE
- AMOUNT_MISMATCH
- STATUS_MISMATCH
- TIME_MISMATCH
- INVALID_TRANSACTION

Mỗi lỗi tạo một ReconciliationResult gồm transactionId, issueType và message.
```

```java
import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Getter
@AllArgsConstructor
class Transaction {

    private String transactionId;
    private BigDecimal amount;
    private String status;
    private ZonedDateTime transactionTime;
}

enum ReconciliationIssueType {
    MISSING_IN_PARTNER,
    MISSING_IN_CORE,
    AMOUNT_MISMATCH,
    STATUS_MISMATCH,
    TIME_MISMATCH,
    INVALID_TRANSACTION
}

@Getter
@AllArgsConstructor
class ReconciliationResult {

    private String transactionId;
    private ReconciliationIssueType issueType;
    private String message;
}

@Service
@Slf4j
public class ReconciliationService {

    public List<ReconciliationResult> reconcile(
            List<Transaction> coreTxns,
            List<Transaction> partnerTxns
    ) {

        List<ReconciliationResult> results = new ArrayList<>();

        log.info(
                "Start reconciliation. coreSize={}, partnerSize={}",
                coreTxns == null ? 0 : coreTxns.size(),
                partnerTxns == null ? 0 : partnerTxns.size()
        );

        Map<String, Transaction> coreMap =
                buildTransactionMap(coreTxns, "CORE", results);

        Map<String, Transaction> partnerMap =
                buildTransactionMap(partnerTxns, "PARTNER", results);

        for (Map.Entry<String, Transaction> coreEntry : coreMap.entrySet()) {

            String transactionId = coreEntry.getKey();
            Transaction coreTransaction = coreEntry.getValue();

            Transaction partnerTransaction = partnerMap.get(transactionId);

            if (partnerTransaction == null) {

                results.add(
                        new ReconciliationResult(
                                transactionId,
                                ReconciliationIssueType.MISSING_IN_PARTNER,
                                "Transaction exists in Core Banking but missing in Partner file"
                        )
                );

                continue;
            }

            compareTransactions(
                    coreTransaction,
                    partnerTransaction,
                    results
            );
        }

        for (Map.Entry<String, Transaction> partnerEntry : partnerMap.entrySet()) {

            String transactionId = partnerEntry.getKey();

            if (!coreMap.containsKey(transactionId)) {

                results.add(
                        new ReconciliationResult(
                                transactionId,
                                ReconciliationIssueType.MISSING_IN_CORE,
                                "Transaction exists in Partner file but missing in Core Banking"
                        )
                );
            }
        }

        log.info(
                "Finished reconciliation. totalIssues={}",
                results.size()
        );

        return results;
    }

    private Map<String, Transaction> buildTransactionMap(
            List<Transaction> transactions,
            String sourceName,
            List<ReconciliationResult> results
    ) {

        Map<String, Transaction> map = new HashMap<>();

        if (transactions == null || transactions.isEmpty()) {
            return map;
        }

        for (Transaction transaction : transactions) {

            if (!isValidTransaction(transaction)) {

                String transactionId = transaction == null
                        ? null
                        : transaction.getTransactionId();

                log.warn(
                        "Invalid transaction found. source={}, transactionId={}",
                        sourceName,
                        transactionId
                );

                results.add(
                        new ReconciliationResult(
                                transactionId,
                                ReconciliationIssueType.INVALID_TRANSACTION,
                                "Invalid transaction in source: " + sourceName
                        )
                );

                continue;
            }

            map.put(transaction.getTransactionId(), transaction);
        }

        return map;
    }

    private boolean isValidTransaction(Transaction transaction) {

        return transaction != null
                && transaction.getTransactionId() != null
                && !transaction.getTransactionId().trim().isEmpty()
                && transaction.getAmount() != null
                && transaction.getStatus() != null
                && transaction.getTransactionTime() != null;
    }

    private void compareTransactions(
            Transaction coreTransaction,
            Transaction partnerTransaction,
            List<ReconciliationResult> results
    ) {

        String transactionId = coreTransaction.getTransactionId();

        if (coreTransaction.getAmount()
                .compareTo(partnerTransaction.getAmount()) != 0) {

            results.add(
                    new ReconciliationResult(
                            transactionId,
                            ReconciliationIssueType.AMOUNT_MISMATCH,
                            "Amount mismatch between Core Banking and Partner"
                    )
            );
        }

        if (!coreTransaction.getStatus()
                .equalsIgnoreCase(partnerTransaction.getStatus())) {

            results.add(
                    new ReconciliationResult(
                            transactionId,
                            ReconciliationIssueType.STATUS_MISMATCH,
                            "Status mismatch between Core Banking and Partner"
                    )
            );
        }

        ZonedDateTime coreUtc =
                normalizeToUtc(coreTransaction.getTransactionTime());

        ZonedDateTime partnerUtc =
                normalizeToUtc(partnerTransaction.getTransactionTime());

        if (!coreUtc.toInstant().equals(partnerUtc.toInstant())) {

            results.add(
                    new ReconciliationResult(
                            transactionId,
                            ReconciliationIssueType.TIME_MISMATCH,
                            "Transaction time mismatch after UTC normalization"
                    )
            );
        }
    }

    private ZonedDateTime normalizeToUtc(ZonedDateTime transactionTime) {

        return transactionTime.withZoneSameInstant(ZoneOffset.UTC);
    }
}
```

// Nhận xét cá nhân

Qua bài này, em thấy đối soát giao dịch không chỉ là so sánh hai danh sách đơn giản. Với dữ liệu ngân hàng, cần quan tâm đến hiệu năng khi số lượng giao dịch lớn, khả năng audit, vấn đề múi giờ và cách ghi nhận lỗi không làm sập toàn bộ tiến trình.

Quy trình 3 bước giúp AI phân tích từ kiến trúc đến tình huống lỗi thực tế rồi mới sinh code. Đặc biệt, việc chuẩn hóa thời gian về UTC bằng `ZonedDateTime` giúp tránh báo lỗi sai khi Core Banking và đối tác quốc tế dùng múi giờ khác nhau.