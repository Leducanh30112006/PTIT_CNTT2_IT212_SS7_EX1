# BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

---

### 1. Đáp án lựa chọn
**Đáp án: Phương án B**

---

### 2. Phân tích chi tiết lý do Phương án B tối ưu nhất

Phương án B là một prompt hoàn hảo vì nó áp dụng cấu trúc đặc tả kỹ thuật 4 cấu phần lập trình cốt lõi phối hợp chặt chẽ với quy trình suy luận **Chain-of-Thought (CoT) Dry-run**, định hướng AI viết code không lỗi logic ngay từ lượt phản hồi đầu tiên:

* **Đặc tả 4 cấu phần kỹ thuật rõ ràng:**
    * **Language (Ngôn ngữ/Nền tảng):** Chỉ định rõ ràng nền tảng **Java 17**, cho phép AI áp dụng các tính năng hiện đại.
    * **Input (Đầu vào):** Định nghĩa cấu trúc chuỗi XML thô với các thẻ cụ thể (`<id>`, `<amount>`, `<status>`), loại bỏ hoàn toàn việc AI phải tự đoán cấu trúc thẻ.
    * **Output (Đầu ra):** Xác định cấu trúc trả về là một `List<TransactionDTO>` và ép buộc sử dụng tính năng **Java Record** (`String id`, `double amount`, `String status`) – một tính năng tối ưu cho DTO (Data Transfer Object) từ Java 14+, giúp mã nguồn cực kỳ ngắn gọn, bất biến (Immutable) và sạch sẽ.
    * **Processing (Logic xử lý & Ràng buộc):** Đưa ra các điều kiện biên nghiệp vụ cứng (số tiền $> 0$, ID không rỗng, ném `InvalidTransactionException`) và ép xử lý an toàn các ngoại lệ hệ thống về XML (`ParserConfigurationException`, `SAXException`).
* **Kỹ thuật Dry-run CoT:** Yêu cầu *"Đừng viết code ngay lập tức. Hãy thực hiện theo các bước..."* và bắt AI giả lập chạy bằng tay với ca kiểm thử **XML bị lỗi thiếu thẻ đóng `</id>`**. Bước "nháp" này buộc mô hình ngôn ngữ phải kích hoạt vùng tri thức về cơ chế bắt lỗi cú pháp của parser trước khi đổ code, đảm bảo khối `try-catch` cuối cùng sinh ra bao bọc trọn vẹn thảm họa XML Malformed dữ liệu thô.

---

### 3. Phân tích lý do loại trừ các phương án còn lại

#### Nhược điểm của Phương án A:
* **Lỗi thiết kế Prompt:** Sử dụng cách tiếp cận Zero-shot quá ngắn và mơ hồ (*"Hãy bắt các lỗi dữ liệu"*).
* **Nguy cơ thực tế:** AI không biết cấu trúc XML gồm các thẻ nào, không biết điều kiện biên của `amount` hay `id` ra sao nên sẽ tự chế quy tắc bừa bãi. Hàm sinh ra có thể dùng Java phiên bản cũ, cấu trúc class POJO dài dòng thay vì Record và bỏ qua các lỗi sập luồng (Runtime Exception) khi ép kiểu chuỗi sang số thực `double`.

#### Nhược điểm của Phương án C:
* **Lỗi thiết kế Prompt:** Lạm dụng và kết hợp sai lệch công nghệ (*"Sử dụng Java Stream API song song và Spring XML Reader với hiệu năng cực cao, bỏ qua các dòng lỗi"*).
* **Nguy cơ thực tế:** XML là một định dạng dữ liệu có tính chất **tuần tự mang tính cấu trúc cây (Tree structure)**. Việc ép dùng Stream API song song (`parallelStream()`) để phân tích cú pháp một chuỗi XML thô là bất khả thi và phá vỡ cơ chế của DOM/SAX Parser, dễ gây ra lỗi bất đồng bộ. Hơn nữa, yêu cầu *"bỏ qua các dòng lỗi và lưu thẳng vào database"* vi phạm nghiêm trọng bối cảnh nghiệp vụ QuickPay (yêu cầu phải ném ngoại lệ chặn giao dịch lỗi), có thể dẫn đến việc lọt dữ liệu rác, lỗi hoặc giao dịch gian lận trực tiếp vào cơ sở dữ liệu.

---

### 4. Kết quả phản hồi của AI theo tiến trình Chain-of-Thought (Phương án B)

Chào bạn, dưới đây là tiến trình phác thảo thuật toán, chạy thử nghiệm bằng tay với dữ liệu lỗi và mã nguồn Java 17 hoàn chỉnh:

#### Bước 1: Mã giả phác thảo thuật toán (Pseudocode)
```text
Khởi tạo hàm parseXmlToTransactions(xmlString):
    Nếu xmlString null hoặc trống:
        Ném ra IllegalArgumentException
    Thử (Try):
        Khởi tạo DocumentBuilderFactory và DocumentBuilder
        Chuyển xmlString thành InputSource (StringReader)
        Phân tích cú pháp thành đối tượng Document (DOM Tree)
        Lấy danh sách các nút "transaction"
        Tạo danh sách rỗng List<TransactionDTO> list

        Vòng lặp qua từng nút "transaction":
            Đọc thẻ <id>, <amount>, <status>
            Nếu (id null hoặc rỗng) HOẶC (amount <= 0):
                Ném ra InvalidTransactionException
            Khởi tạo Record TransactionDTO(id, amount, status)
            Thêm vào list

        Trả về list
    Bắt lỗi (Catch ParserConfigurationException, SAXException, IOException):
        Log lỗi XML Malformed
        Ném ra RuntimeException hoặc xử lý lỗi định dạng an toàn
```
### Bước 2: Dry-run bằng tay với ca dữ liệu thiếu thẻ đóng </id>
Dữ liệu mẫu đầu vào lỗi: <transaction><id>TX1001<amount>500.0</amount><status>SUCCESS</status></transaction>

Tiến trình chạy của Code: Khi chuỗi này được nạp vào DocumentBuilder.parse(), bộ phân tích cú pháp DOM của Java sẽ quét tuần tự. Khi đi qua thẻ mở <id>, nó mong đợi một giá trị văn bản và một thẻ đóng </id>. Tuy nhiên, nó lại gặp ngay thẻ mở tiếp theo là <amount>.

Cách bắt lỗi: Bộ parser của hệ điều hành/Java sẽ lập tức nhận diện đây là lỗi cấu trúc XML không hợp chuẩn (Malformed XML) và ném ra một ngoại lệ org.xml.sax.SAXParseException: The element type "id" must be terminated by the matching end-tag "</id>". Luồng xử lý của hàm sẽ lập tức nhảy vào khối catch (SAXException e), chặn đứng việc dữ liệu rác được map vào DTO, đảm bảo hệ thống QuickPay an toàn tuyệt đối.


### Bước 3: Mã nguồn Java 17 hoàn chỉnh sử dụng Record và DOM Parser
```Java
package com.quickpay.sync.util;

import com.quickpay.sync.dto.TransactionDTO;
import com.quickpay.sync.exception.InvalidTransactionException;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

/**
 * 🛡️ Khai báo TransactionDTO dưới dạng Java Record (Tính năng Java 14+)
 * Đảm bảo dữ liệu bất biến (Immutable), tự sinh các hàm getters, equals, hashCode và toString sạch sẽ.
 */
record TransactionDTO(String id, double amount, String status) {}

public class TransactionXmlParser {

    /**
     * Phân tích chuỗi XML giao dịch thô thành danh sách TransactionDTO.
     * @param xmlData Chuỗi dữ liệu XML nhận từ đối tác
     * @return Danh sách TransactionDTO hợp lệ
     * @throws InvalidTransactionException nếu dữ liệu vi phạm quy tắc nghiệp vụ biên
     */
    public static List<TransactionDTO> parseTransactions(String xmlData) throws InvalidTransactionException {
        // 🛡️ Kiểm duyệt điều kiện biên đầu vào cấp 1
        if (xmlData == null || xmlData.trim().isEmpty()) {
            throw new IllegalArgumentException("Dữ liệu chuỗi XML đầu vào không được để trống hoặc mang giá trị null.");
        }

        List<TransactionDTO> transactions = new ArrayList<>();

        try {
            // 🛡️ Khởi tạo cấu hình DOM Parser an toàn tích hợp sẵn của Java
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            
            // Tính năng bảo mật bổ sung: Vô hiệu hóa external DTDs để chống tấn công XXE Injection
            factory.setFeature("[http://apache.org/xml/features/disallow-doctype-decl](http://apache.org/xml/features/disallow-doctype-decl)", true);
            
            DocumentBuilder builder = factory.newDocumentBuilder();
            
            // Đọc chuỗi XML thông qua StringReader an toàn
            InputSource is = new InputSource(new StringReader(xmlData));
            Document document = builder.parse(is);
            document.getDocumentElement().normalize();

            // Lấy toàn bộ danh sách các thẻ giao dịch (giả định thẻ bao bọc là <transaction>)
            NodeList nodeList = document.getElementsByTagName("transaction");

            for (int i = 0; i < nodeList.getLength(); i++) {
                Node node = nodeList.item(i);

                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element element = (Element) node;

                    // Trích xuất an toàn dữ liệu từ các thẻ con
                    String id = getTagValue("id", element);
                    String amountStr = getTagValue("amount", element);
                    String status = getTagValue("status", element);

                    // 🛡️ Kiểm duyệt dữ liệu biên theo Quy tắc nghiệp vụ phân hệ QuickPay
                    if (id == null || id.trim().isEmpty()) {
                        throw new InvalidTransactionException("Lỗi dữ liệu biên: Mã giao dịch (id) không được rỗng.");
                    }

                    double amount;
                    try {
                        amount = Double.parseDouble(amountStr);
                    } catch (NumberFormatException | NullPointerException e) {
                        throw new InvalidTransactionException("Lỗi dữ liệu biên: Định dạng số tiền (amount) không hợp lệ.");
                    }

                    if (amount <= 0) {
                        throw new InvalidTransactionException("Lỗi dữ liệu biên: Số tiền giao dịch (amount) phải lớn hơn 0. Ghi nhận: " + amount);
                    }

                    // Ánh xạ thành công vào Record sau khi vượt qua tất cả các lớp phòng vệ dữ liệu
                    transactions.add(new TransactionDTO(id, amount, status));
                }
            }

        } catch (ParserConfigurationException | SAXException | IOException e) {
            // Bắt trọn vẹn thảm họa XML Malformed (ví dụ thiếu thẻ đóng </id>)
            throw new RuntimeException("Lỗi nghiêm trọng: Chuỗi XML không đúng cấu trúc định dạng hoặc bị Malformed.", e);
        }

        return transactions;
    }

    /**
     * Hàm phụ trợ lấy giá trị text bên trong thẻ XML an toàn.
     */
    private static String getTagValue(String tag, Element element) {
        NodeList nodeList = element.getElementsByTagName(tag);
        if (nodeList != null && nodeList.getLength() > 0) {
            Node node = nodeList.item(0);
            if (node != null) {
                return node.getTextContent();
            }
        }
        return null;
    }
}
```