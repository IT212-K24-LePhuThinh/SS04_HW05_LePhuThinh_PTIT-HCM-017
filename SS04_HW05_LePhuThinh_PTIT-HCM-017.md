# SS04_HW01_LePhuThinh_PTIT-HCM-017_BT05

# BÀI 5: Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ

## 1. Mô tả ngắn gọn ý đồ thiết kế quy trình 2 bước

Quy trình được thiết kế theo hướng chia nhỏ nhiệm vụ để kiểm soát chất lượng mã nguồn tốt hơn.

- **Bước 1** tập trung vào sinh mã nguồn đúng nghiệp vụ: tạo lớp `FraudDetector`, nhận danh sách giao dịch, phát hiện giao dịch đáng ngờ theo hai quy tắc bảo mật đã cho và xử lý dữ liệu lỗi biên.
- **Bước 2** tập trung vào kiểm toán chéo hiệu năng: yêu cầu AI đóng vai trò chuyên gia tối ưu thuật toán, phát hiện điểm nghẽn nếu code dùng hai vòng lặp O(N^2), sau đó tối ưu bằng cách gom nhóm theo `cardId`, sắp xếp theo thời gian và chỉ so sánh các giao dịch lân cận để đạt độ phức tạp tốt hơn, khoảng **O(N log N)**.

Cách làm này giúp tách riêng hai mục tiêu: **đúng nghiệp vụ trước, tối ưu hiệu năng sau**.

---

## 2. Nội dung Prompt sinh mã nguồn - Bước 1

```markdown
Bạn hãy đóng vai trò là một Java Backend Developer đang xây dựng chức năng cảnh báo bảo mật cho ứng dụng FinTech tên là SmartCheck.

Nhiệm vụ của bạn là tạo mã nguồn Java cho lớp FraudDetector với phương thức:

```java
public List<Transaction> detectFraud(List<Transaction> transactions)
```

Ngữ cảnh nghiệp vụ:
SmartCheck cần phát hiện các giao dịch đáng ngờ từ lịch sử giao dịch của khách hàng.

Quy tắc phát hiện giao dịch đáng ngờ:
1. Một giao dịch có giá trị đơn lẻ vượt quá 100,000,000 VND sẽ bị gắn cờ đáng ngờ ngay lập tức.
2. Nếu có hai giao dịch liên tiếp trên cùng một thẻ `cardId`, được thực hiện tại hai vị trí địa lý khác nhau, trong khoảng thời gian dưới 10 phút, thì cả hai giao dịch đều bị gắn cờ đáng ngờ.

Yêu cầu kỹ thuật:
1. Sử dụng Java 8.
2. Sử dụng Java 8 Date Time API, cụ thể là `LocalDateTime` và `Duration`, để tính chênh lệch thời gian.
3. Tạo class `Transaction` có các thuộc tính cơ bản: `transactionId`, `cardId`, `amount`, `location`, `transactionTime`.
4. Tạo class `FraudDetector` có phương thức `detectFraud(List<Transaction> transactions)` trả về danh sách các giao dịch đáng ngờ.
5. Xử lý các trường hợp dữ liệu biên:
   - Danh sách `transactions` là `null`.
   - Danh sách rỗng.
   - Giao dịch null.
   - Thiếu `cardId`.
   - Thiếu `location`.
   - Thiếu `transactionTime`.
6. Không làm thay đổi danh sách đầu vào.
7. Trả về mã nguồn Java hoàn chỉnh trong khối code markdown.
8. Giải thích ngắn logic xử lý bằng tiếng Việt.
```

---

## 3. Nội dung Prompt kiểm chứng chéo hiệu năng - Bước 2

```markdown
Bạn hãy đóng vai trò là một Java Performance Auditor và chuyên gia tối ưu thuật toán.

Tôi đã có mã nguồn Java cho chức năng FraudDetector của ứng dụng FinTech SmartCheck. Code hiện tại phát hiện giao dịch đáng ngờ theo hai quy tắc:
1. Giao dịch có amount > 100,000,000 VND bị gắn cờ.
2. Hai giao dịch trên cùng `cardId`, khác `location`, xảy ra trong dưới 10 phút thì cả hai bị gắn cờ.

Tuy nhiên, code hiện tại có nguy cơ dùng hai vòng lặp lồng nhau để so sánh từng cặp giao dịch, dẫn đến độ phức tạp O(N^2). Khi danh sách có khoảng 10,000 giao dịch, cách này có thể làm chậm hệ thống.

Yêu cầu:
1. Phân tích điểm nghẽn hiệu năng của thuật toán O(N^2).
2. Tối ưu thuật toán bằng cách:
   - Lọc bỏ giao dịch không hợp lệ.
   - Gắn cờ ngay các giao dịch có amount > 100,000,000 VND.
   - Gom nhóm giao dịch hợp lệ theo `cardId`.
   - Sắp xếp từng nhóm theo `transactionTime`.
   - Chỉ so sánh các giao dịch lân cận trong cùng nhóm để phát hiện giao dịch khác địa điểm trong dưới 10 phút.
3. Mục tiêu độ phức tạp thời gian là O(N log N), chủ yếu do bước sắp xếp.
4. Không làm thay đổi danh sách đầu vào.
5. Tránh trùng lặp giao dịch trong kết quả trả về.
6. Viết lại mã nguồn Java hoàn chỉnh, rõ ràng, dễ bảo trì.
7. Đặt mã nguồn trong khối code markdown và giải thích ngắn bằng tiếng Việt.
```

---

# 4. Minh chứng thực tế: Log chat dạng text/markdown

## 4.1. Lượt chat 1 - Sinh mã nguồn lần đầu

### User

```markdown
Bạn hãy đóng vai trò là một Java Backend Developer đang xây dựng chức năng cảnh báo bảo mật cho ứng dụng FinTech tên là SmartCheck.

Nhiệm vụ của bạn là tạo mã nguồn Java cho lớp FraudDetector với phương thức:

public List<Transaction> detectFraud(List<Transaction> transactions)

Ngữ cảnh nghiệp vụ:
SmartCheck cần phát hiện các giao dịch đáng ngờ từ lịch sử giao dịch của khách hàng.

Quy tắc phát hiện giao dịch đáng ngờ:
1. Một giao dịch có giá trị đơn lẻ vượt quá 100,000,000 VND sẽ bị gắn cờ đáng ngờ ngay lập tức.
2. Nếu có hai giao dịch liên tiếp trên cùng một thẻ cardId, được thực hiện tại hai vị trí địa lý khác nhau, trong khoảng thời gian dưới 10 phút, thì cả hai giao dịch đều bị gắn cờ đáng ngờ.

Yêu cầu kỹ thuật:
1. Sử dụng Java 8.
2. Sử dụng Java 8 Date Time API, cụ thể là LocalDateTime và Duration, để tính chênh lệch thời gian.
3. Tạo class Transaction có các thuộc tính cơ bản: transactionId, cardId, amount, location, transactionTime.
4. Tạo class FraudDetector có phương thức detectFraud(List<Transaction> transactions) trả về danh sách các giao dịch đáng ngờ.
5. Xử lý các trường hợp dữ liệu biên: danh sách null, danh sách rỗng, giao dịch null, thiếu cardId, thiếu location, thiếu transactionTime.
6. Không làm thay đổi danh sách đầu vào.
7. Trả về mã nguồn Java hoàn chỉnh trong khối code markdown.
8. Giải thích ngắn logic xử lý bằng tiếng Việt.
```

### Assistant

Dưới đây là mã nguồn Java cho lớp `Transaction` và `FraudDetector`. Phiên bản đầu tiên này ưu tiên tính rõ ràng của nghiệp vụ, sử dụng cách so sánh từng cặp giao dịch trong cùng thẻ nên có thể có độ phức tạp O(N^2) trong trường hợp dữ liệu lớn.

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Transaction {
    private String transactionId;
    private String cardId;
    private double amount;
    private String location;
    private LocalDateTime transactionTime;

    public Transaction(String transactionId, String cardId, double amount,
                       String location, LocalDateTime transactionTime) {
        this.transactionId = transactionId;
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.transactionTime = transactionTime;
    }

    public String getTransactionId() {
        return transactionId;
    }

    public String getCardId() {
        return cardId;
    }

    public double getAmount() {
        return amount;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTransactionTime() {
        return transactionTime;
    }
}

public class FraudDetector {
    private static final double HIGH_AMOUNT_THRESHOLD = 100_000_000D;
    private static final long LOCATION_TIME_LIMIT_MINUTES = 10;

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        List<Transaction> suspiciousTransactions = new ArrayList<>();
        Set<String> flaggedTransactionIds = new HashSet<>();

        if (transactions == null || transactions.isEmpty()) {
            return suspiciousTransactions;
        }

        for (Transaction transaction : transactions) {
            if (!isValid(transaction)) {
                continue;
            }

            if (transaction.getAmount() > HIGH_AMOUNT_THRESHOLD) {
                addIfNotExists(transaction, suspiciousTransactions, flaggedTransactionIds);
            }
        }

        for (int i = 0; i < transactions.size(); i++) {
            Transaction first = transactions.get(i);

            if (!isValid(first)) {
                continue;
            }

            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction second = transactions.get(j);

                if (!isValid(second)) {
                    continue;
                }

                if (!first.getCardId().equals(second.getCardId())) {
                    continue;
                }

                if (first.getLocation().equals(second.getLocation())) {
                    continue;
                }

                long minutes = Math.abs(Duration.between(
                        first.getTransactionTime(),
                        second.getTransactionTime()
                ).toMinutes());

                if (minutes < LOCATION_TIME_LIMIT_MINUTES) {
                    addIfNotExists(first, suspiciousTransactions, flaggedTransactionIds);
                    addIfNotExists(second, suspiciousTransactions, flaggedTransactionIds);
                }
            }
        }

        return suspiciousTransactions;
    }

    private boolean isValid(Transaction transaction) {
        return transaction != null
                && transaction.getCardId() != null
                && !transaction.getCardId().trim().isEmpty()
                && transaction.getLocation() != null
                && !transaction.getLocation().trim().isEmpty()
                && transaction.getTransactionTime() != null;
    }

    private void addIfNotExists(Transaction transaction,
                                List<Transaction> suspiciousTransactions,
                                Set<String> flaggedTransactionIds) {
        String transactionId = transaction.getTransactionId();

        if (transactionId == null || transactionId.trim().isEmpty()) {
            suspiciousTransactions.add(transaction);
            return;
        }

        if (flaggedTransactionIds.add(transactionId)) {
            suspiciousTransactions.add(transaction);
        }
    }
}
```

Giải thích ngắn:

- Nếu danh sách đầu vào null hoặc rỗng, phương thức trả về danh sách rỗng.
- Các giao dịch thiếu `cardId`, `location` hoặc `transactionTime` bị bỏ qua khi kiểm tra fraud.
- Giao dịch có `amount > 100,000,000` được gắn cờ ngay.
- Sau đó chương trình so sánh từng cặp giao dịch cùng `cardId`. Nếu khác địa điểm và thời gian lệch dưới 10 phút, cả hai giao dịch được đưa vào danh sách đáng ngờ.
- `HashSet` được dùng để hạn chế thêm trùng giao dịch vào kết quả.

---

## 4.2. Lượt chat 2 - Kiểm chứng chéo hiệu năng và tối ưu thuật toán

### User

```markdown
Bạn hãy đóng vai trò là một Java Performance Auditor và chuyên gia tối ưu thuật toán.

Tôi đã có mã nguồn Java cho chức năng FraudDetector của ứng dụng FinTech SmartCheck. Code hiện tại phát hiện giao dịch đáng ngờ theo hai quy tắc:
1. Giao dịch có amount > 100,000,000 VND bị gắn cờ.
2. Hai giao dịch trên cùng cardId, khác location, xảy ra trong dưới 10 phút thì cả hai bị gắn cờ.

Tuy nhiên, code hiện tại có nguy cơ dùng hai vòng lặp lồng nhau để so sánh từng cặp giao dịch, dẫn đến độ phức tạp O(N^2). Khi danh sách có khoảng 10,000 giao dịch, cách này có thể làm chậm hệ thống.

Yêu cầu:
1. Phân tích điểm nghẽn hiệu năng của thuật toán O(N^2).
2. Tối ưu thuật toán bằng cách:
   - Lọc bỏ giao dịch không hợp lệ.
   - Gắn cờ ngay các giao dịch có amount > 100,000,000 VND.
   - Gom nhóm giao dịch hợp lệ theo cardId.
   - Sắp xếp từng nhóm theo transactionTime.
   - Chỉ so sánh các giao dịch lân cận trong cùng nhóm để phát hiện giao dịch khác địa điểm trong dưới 10 phút.
3. Mục tiêu độ phức tạp thời gian là O(N log N), chủ yếu do bước sắp xếp.
4. Không làm thay đổi danh sách đầu vào.
5. Tránh trùng lặp giao dịch trong kết quả trả về.
6. Viết lại mã nguồn Java hoàn chỉnh, rõ ràng, dễ bảo trì.
7. Đặt mã nguồn trong khối code markdown và giải thích ngắn bằng tiếng Việt.
```

### Assistant

Điểm nghẽn của phiên bản đầu tiên nằm ở hai vòng lặp lồng nhau. Với N giao dịch, chương trình có thể phải thực hiện xấp xỉ N * N phép so sánh. Khi N = 10,000, số lần so sánh có thể lên tới hàng chục triệu lần, gây chậm hệ thống.

Cách tối ưu là không so sánh mọi cặp giao dịch trong toàn bộ danh sách. Thay vào đó, ta gom nhóm theo `cardId`, sắp xếp giao dịch trong từng nhóm theo thời gian, rồi chỉ so sánh các giao dịch lân cận. Vì giao dịch đã được sắp xếp theo thời gian, các giao dịch cách nhau xa hơn sẽ không cần kiểm tra nếu khoảng cách thời gian đã từ 10 phút trở lên.

Mã nguồn tối ưu:

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.stream.Collectors;

class Transaction {
    private String transactionId;
    private String cardId;
    private double amount;
    private String location;
    private LocalDateTime transactionTime;

    public Transaction(String transactionId, String cardId, double amount,
                       String location, LocalDateTime transactionTime) {
        this.transactionId = transactionId;
        this.cardId = cardId;
        this.amount = amount;
        this.location = location;
        this.transactionTime = transactionTime;
    }

    public String getTransactionId() {
        return transactionId;
    }

    public String getCardId() {
        return cardId;
    }

    public double getAmount() {
        return amount;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTransactionTime() {
        return transactionTime;
    }
}

public class FraudDetector {
    private static final double HIGH_AMOUNT_THRESHOLD = 100_000_000D;
    private static final long LOCATION_TIME_LIMIT_MINUTES = 10;

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        List<Transaction> validTransactions = transactions.stream()
                .filter(this::isValid)
                .collect(Collectors.toList());

        Set<Transaction> suspiciousSet = new LinkedHashSet<>();
        Set<String> suspiciousIds = new HashSet<>();

        for (Transaction transaction : validTransactions) {
            if (transaction.getAmount() > HIGH_AMOUNT_THRESHOLD) {
                addSuspicious(transaction, suspiciousSet, suspiciousIds);
            }
        }

        Map<String, List<Transaction>> transactionsByCard = validTransactions.stream()
                .collect(Collectors.groupingBy(Transaction::getCardId));

        for (List<Transaction> sameCardTransactions : transactionsByCard.values()) {
            sameCardTransactions.sort(Comparator.comparing(Transaction::getTransactionTime));

            for (int i = 0; i < sameCardTransactions.size(); i++) {
                Transaction current = sameCardTransactions.get(i);

                for (int j = i + 1; j < sameCardTransactions.size(); j++) {
                    Transaction next = sameCardTransactions.get(j);

                    long minutes = Duration.between(
                            current.getTransactionTime(),
                            next.getTransactionTime()
                    ).toMinutes();

                    if (minutes >= LOCATION_TIME_LIMIT_MINUTES) {
                        break;
                    }

                    if (!current.getLocation().equals(next.getLocation())) {
                        addSuspicious(current, suspiciousSet, suspiciousIds);
                        addSuspicious(next, suspiciousSet, suspiciousIds);
                    }
                }
            }
        }

        return new ArrayList<>(suspiciousSet);
    }

    private boolean isValid(Transaction transaction) {
        return transaction != null
                && transaction.getCardId() != null
                && !transaction.getCardId().trim().isEmpty()
                && transaction.getLocation() != null
                && !transaction.getLocation().trim().isEmpty()
                && transaction.getTransactionTime() != null;
    }

    private void addSuspicious(Transaction transaction,
                               Set<Transaction> suspiciousSet,
                               Set<String> suspiciousIds) {
        String transactionId = transaction.getTransactionId();

        if (transactionId == null || transactionId.trim().isEmpty()) {
            suspiciousSet.add(transaction);
            return;
        }

        if (suspiciousIds.add(transactionId)) {
            suspiciousSet.add(transaction);
        }
    }
}
```

Phân tích hiệu năng:

- Lọc dữ liệu hợp lệ: O(N).
- Gắn cờ giao dịch vượt ngưỡng tiền: O(N).
- Gom nhóm theo `cardId`: O(N).
- Sắp xếp từng nhóm theo thời gian: tổng quát O(N log N).
- So sánh các giao dịch gần nhau trong từng nhóm: tốt hơn nhiều so với so sánh toàn bộ cặp giao dịch. Khi dữ liệu phân bố đều theo thời gian, số lượng so sánh giảm đáng kể.

Kết quả là thuật toán tối ưu hơn so với cách duyệt hai vòng lặp trên toàn bộ danh sách. Độ phức tạp chính đến từ bước sắp xếp, xấp xỉ **O(N log N)**.
