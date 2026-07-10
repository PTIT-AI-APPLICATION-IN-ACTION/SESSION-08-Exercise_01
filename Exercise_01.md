# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên có thể xảy ra

Khi tích hợp dữ liệu từ hệ thống Core Banking cũ, dữ liệu JSON thường không đảm bảo tính nhất quán. Một số trường hợp biên cần được xử lý:

### Lỗi định dạng JSON

- JSON bị thiếu dấu ngoặc `{}` hoặc `[]`.
- Thiếu dấu phẩy giữa các trường.
- JSON bị cắt giữa chừng do lỗi truyền dữ liệu.

Ví dụ:

```json
[
  {
    "id":"TX001",
    "amount":1000
```

---

### ID giao dịch không hợp lệ

- Thiếu trường `id`.
- `id = null`.
- `id = ""`.
- `id` chỉ chứa khoảng trắng.

Ví dụ:

```json
{
  "id":"",
  "amount":100
}
```

---

### Số tiền không hợp lệ

- amount âm.

```json
{
  "amount":-500
}
```

- amount bằng 0.

```json
{
  "amount":0
}
```

- amount là chuỗi ký tự.

```json
{
  "amount":"abc"
}
```

- amount chứa ký tự đặc biệt.

```json
{
  "amount":"1,000$"
}
```

---

### Status không hợp lệ

Theo yêu cầu:

```text
SUCCESS
FAILED
```

là hai giá trị hợp lệ duy nhất.

Các giá trị sai:

```text
PENDING
DONE
OK
NULL
```

phải bị loại bỏ.

---

### Ngày giao dịch không hợp lệ

Ví dụ:

```json
{
  "transactionDate":"2026-13-01"
}
```

hoặc

```json
{
  "transactionDate":"abc"
}
```

sẽ gây lỗi parse `LocalDateTime`.

---

### Thiếu trường dữ liệu

Ví dụ:

```json
{
  "id":"TX001"
}
```

Thiếu:

- amount
- status
- transactionDate

---

### Dữ liệu hỗn hợp

Một số bản ghi hợp lệ, một số bản ghi lỗi.

Hệ thống phải:

- Bỏ qua dòng lỗi.
- Tiếp tục xử lý các dòng còn lại.
- Không làm sập toàn bộ luồng import.

---

# 2. Prompt tối ưu

## Prompt

Bạn hãy đóng vai trò là một Senior Java Developer chuyên xử lý tích hợp dữ liệu ngân hàng và hệ thống Core Banking.

---

### Bối cảnh

Tôi đang xây dựng module nhập dữ liệu giao dịch từ hệ thống Core Banking cũ. Dữ liệu đầu vào là một chuỗi JSON thô (Raw JSON String) chứa danh sách giao dịch.

Trong dữ liệu có thể tồn tại nhiều bản ghi lỗi hoặc dữ liệu không hợp lệ.

---

## Input

Một chuỗi JSON đại diện cho danh sách giao dịch.

Mỗi giao dịch có cấu trúc:

```json
{
  "id": "TX001",
  "amount": 1000,
  "status": "SUCCESS",
  "transactionDate": "2026-07-10T08:30:00"
}
```

---

## Output

Trả về:

```java
List<TransactionDTO>
```

Trong đó:

```java
public record TransactionDTO(
    String id,
    double amount,
    String status,
    LocalDateTime transactionDate
) {}
```

---

## Ràng buộc kỹ thuật

- Sử dụng Java 17.
- Sử dụng Jackson ObjectMapper.
- Tương thích Spring Boot.
- Sử dụng Lombok @Slf4j.

---

## Quy tắc kiểm duyệt dữ liệu

### id

Không được:

```java
null
""
"   "
```

---

### amount

Phải:

```java
amount > 0
```

Nếu:

```java
amount <= 0
```

hoặc không parse được số:

```java
"abc"
```

thì bỏ qua bản ghi.

---

### status

Chỉ chấp nhận:

```text
SUCCESS
FAILED
```

Các giá trị khác phải bị loại bỏ.

---

### transactionDate

Phải parse được sang:

```java
LocalDateTime
```

Nếu sai định dạng thì bỏ qua bản ghi.

---

## Logging

Sử dụng:

```java
@Slf4j
```

Khi gặp dữ liệu lỗi:

- Ghi log WARN.
- Không làm sập chương trình.
- Tiếp tục xử lý các bản ghi còn lại.

---

## Dry-run CoT

Trước khi sinh code:

### Bước 1

Phân tích bài toán.

### Bước 2

Liệt kê các lỗi dữ liệu có thể xảy ra.

### Bước 3

Viết pseudocode.

### Bước 4

Dry-run bằng dữ liệu sau:

```json
[
  {
    "id":"TX001",
    "amount":1000,
    "status":"SUCCESS",
    "transactionDate":"2026-07-10T08:30:00"
  },
  {
    "id":"",
    "amount":500,
    "status":"SUCCESS",
    "transactionDate":"2026-07-10T08:30:00"
  },
  {
    "id":"TX003",
    "amount":"abc",
    "status":"FAILED",
    "transactionDate":"2026-07-10T08:30:00"
  }
]
```

Giải thích bản ghi nào được giữ lại, bản ghi nào bị loại bỏ.

### Bước 5

Sinh mã nguồn Java hoàn chỉnh.

---

# 3. Minh chứng chạy thực tế

## Phản hồi của AI

### Phân tích bài toán

Hệ thống cần đọc danh sách giao dịch từ JSON và chuyển đổi thành `TransactionDTO`.

Mục tiêu:

- Không làm sập hệ thống khi gặp dữ liệu lỗi.
- Loại bỏ các giao dịch không hợp lệ.
- Ghi log phục vụ điều tra dữ liệu.

---

### Các lỗi dữ liệu có thể xảy ra

- ID rỗng.
- amount âm.
- amount không phải số.
- status không hợp lệ.
- transactionDate sai định dạng.
- JSON lỗi cú pháp.

---

### Pseudocode

```text
Đọc JSON bằng ObjectMapper

For mỗi transaction:

    Nếu id null hoặc rỗng
        log warn
        continue

    Nếu amount <= 0
        log warn
        continue

    Nếu status khác SUCCESS hoặc FAILED
        log warn
        continue

    Nếu transactionDate parse lỗi
        log warn
        continue

    Thêm TransactionDTO vào danh sách kết quả

Trả về danh sách
```

---

### Dry-run

Bản ghi 1

```json
{
  "id":"TX001",
  "amount":1000,
  "status":"SUCCESS"
}
```

Kết quả:

```text
Hợp lệ
Được thêm vào danh sách
```

---

Bản ghi 2

```json
{
  "id":""
}
```

Kết quả:

```text
ID rỗng
Bị loại bỏ
```

---

Bản ghi 3

```json
{
  "amount":"abc"
}
```

Kết quả:

```text
Không parse được amount
Bị loại bỏ
```

---

## TransactionDTO.java

```java
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        double amount,
        String status,
        LocalDateTime transactionDate
) {
}
```

---

## TransactionParser.java

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

@Slf4j
public class TransactionParser {

    private static final Set<String> VALID_STATUS =
            Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper =
            new ObjectMapper();

    public List<TransactionDTO> parse(
            String rawJson
    ) {

        List<TransactionDTO> transactions =
                new ArrayList<>();

        try {

            JsonNode root =
                    objectMapper.readTree(rawJson);

            for (JsonNode node : root) {

                try {

                    String id =
                            node.path("id")
                                    .asText();

                    if (id == null ||
                        id.isBlank()) {

                        log.warn(
                                "Invalid id detected."
                        );

                        continue;
                    }

                    JsonNode amountNode =
                            node.get("amount");

                    if (amountNode == null ||
                        !amountNode.isNumber()) {

                        log.warn(
                                "Invalid amount for transaction {}",
                                id
                        );

                        continue;
                    }

                    double amount =
                            amountNode.asDouble();

                    if (amount <= 0) {

                        log.warn(
                                "Amount must be > 0. Transaction {}",
                                id
                        );

                        continue;
                    }

                    String status =
                            node.path("status")
                                    .asText();

                    if (!VALID_STATUS.contains(
                            status)) {

                        log.warn(
                                "Invalid status for transaction {}",
                                id
                        );

                        continue;
                    }

                    LocalDateTime transactionDate =
                            LocalDateTime.parse(
                                    node.path("transactionDate")
                                            .asText()
                            );

                    transactions.add(
                            new TransactionDTO(
                                    id,
                                    amount,
                                    status,
                                    transactionDate
                            )
                    );

                } catch (Exception ex) {

                    log.warn(
                            "Invalid transaction row skipped.",
                            ex
                    );
                }
            }

        } catch (Exception ex) {

            log.error(
                    "Cannot parse JSON input.",
                    ex
            );
        }

        return transactions;
    }
}
```

---

## Kết luận

Prompt trên đã đáp ứng đầy đủ:

- Input
- Processing
- Output
- Technology/Language

đồng thời áp dụng kỹ thuật Dry-run CoT để giúp AI phân tích nghiệp vụ, kiểm tra dữ liệu biên và sinh mã nguồn Java 17 có khả năng xử lý lỗi an toàn trong môi trường ngân hàng thực tế.