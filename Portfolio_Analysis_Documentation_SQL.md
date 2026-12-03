# PHÂN TÍCH DANH MỤC TÍN DỤNG (PORTFOLIO ANALYSIS)

> **Dự án:** A-Score Model – Phân tích danh mục tín dụng  
> **Trọng tâm:** Phân tích rủi ro tín dụng, giám sát danh mục, khai thác dữ liệu bằng SQL  
> **Công cụ:** Python, Pandas, NumPy, SQLite, SQL  
> **Dữ liệu:** German Credit Dataset (1.000 quan sát)  
> **Mục tiêu:** Chuyển kết quả chấm điểm rủi ro ở cấp độ khách hàng thành thông tin ở cấp độ danh mục, hỗ trợ ngân hàng theo dõi và quản lý rủi ro tín dụng.

---

## 1. Tổng quan dự án

Dự án này mô phỏng quy trình phân tích danh mục tín dụng dựa trên kết quả của một mô hình chấm điểm tín dụng (credit scorecard).

Mô hình chấm điểm tín dụng ước tính xác suất vỡ nợ (Probability of Default – PD) cho từng khách hàng. Tuy nhiên, chỉ biết PD của từng khách hàng là chưa đủ để ngân hàng quản lý toàn bộ danh mục cho vay. Ngân hàng còn cần trả lời những câu hỏi ở cấp độ danh mục, chẳng hạn:

- Dư nợ đang tập trung nhiều nhất ở nhóm xếp hạng rủi ro nào?
- Nhóm khách hàng nào có tỷ lệ nợ xấu cao hơn mức mô hình dự báo?
- Chất lượng tín dụng của các nhóm khoản vay được giả định là giải ngân ở những quý khác nhau có thay đổi không?
- Danh mục cho vay có đang tập trung quá lớn vào một số mục đích vay nhất định không?
- Những phân khúc khách hàng nào đóng góp nhiều nhất vào tổn thất kỳ vọng?
- Mô hình chấm điểm có phân biệt và sắp xếp khách hàng theo mức độ rủi ro một cách hợp lý không?

Để trả lời các câu hỏi trên, dự án thực hiện các công việc chính:

1. Sử dụng dữ liệu German Credit để xây dựng bộ dữ liệu khoản vay ở cấp độ từng khách hàng.
2. Sử dụng mô hình Logistic Regression kết hợp WOE để ước tính PD và chuyển đổi PD thành điểm tín dụng.
3. Bổ sung một số trường thông tin mô phỏng như mã khoản vay và quý giải ngân để minh họa các kỹ thuật phân tích danh mục.
4. Đưa dữ liệu vào SQLite và sử dụng SQL để thực hiện sáu nội dung phân tích.
5. Diễn giải kết quả dưới góc độ quản trị rủi ro và hoạt động kinh doanh của ngân hàng.

Điểm trọng tâm của dự án không chỉ là viết truy vấn SQL để tính toán chỉ số, mà còn là hiểu **vì sao cần tính chỉ số đó, kết quả phản ánh điều gì và ngân hàng có thể sử dụng kết quả như thế nào**.

### Các nội dung phân tích

| STT | Nội dung | Câu hỏi nghiệp vụ chính | Kỹ thuật SQL tiêu biểu |
|---|---|---|---|
| 1 | Tổng hợp danh mục theo nhóm điểm tín dụng | Dư nợ, PD và tổn thất kỳ vọng phân bổ như thế nào giữa các nhóm rủi ro? | `CASE`, `GROUP BY`, hàm tổng hợp |
| 2 | Phân tích theo nhóm thời điểm giải ngân (Vintage Analysis) | Tỷ lệ nợ xấu thực tế có khác biệt giữa các nhóm giải ngân không? | CTE, `GROUP BY` |
| 3 | Theo dõi biến động điểm tín dụng theo quý | Điểm tín dụng bình quân thay đổi như thế nào giữa các nhóm? | `LAG()`, hàm cửa sổ |
| 4 | Phân tích rủi ro tập trung | Những mục đích vay nào chiếm tỷ trọng dư nợ lớn nhất? | CTE, hàm cửa sổ, tỷ trọng lũy kế |
| 5 | Phân tích tổn thất kỳ vọng theo phân khúc | Nhóm khách hàng nào đóng góp nhiều nhất vào tổn thất kỳ vọng? | CTE, `HAVING`, `RANK()` |
| 6 | Đánh giá khả năng phân hạng rủi ro của mô hình | Nhóm điểm thấp có thực sự có tỷ lệ nợ xấu cao hơn nhóm điểm cao không? | `NTILE()`, hàm tổng hợp cửa sổ |

---

## 2. Bối cảnh nghiệp vụ và mục tiêu phân tích

### 2.1. Vì sao ngân hàng cần phân tích danh mục tín dụng?

Chấm điểm tín dụng thường được thực hiện ở cấp độ khách hàng hoặc khoản vay. Mô hình dự báo xác suất một khách hàng có thể vỡ nợ dựa trên những đặc điểm của khách hàng đó.

Tuy nhiên, ngân hàng không quản lý từng khoản vay một cách độc lập. Ngân hàng phải quản lý tổng thể danh mục tín dụng, trong đó rủi ro của từng khoản vay có thể kết hợp và tạo ra những vấn đề ở cấp độ danh mục.

Ví dụ:

- Một danh mục có thể có PD bình quân ở mức chấp nhận được nhưng lại tập trung phần lớn dư nợ vào một nhóm sản phẩm.
- Một nhóm khoản vay được giải ngân trong cùng giai đoạn có thể có chất lượng tín dụng kém hơn những nhóm khác.
- Một số phân khúc khách hàng có thể đóng góp phần lớn tổn thất kỳ vọng.
- Mô hình có thể dự báo PD cho từng khách hàng nhưng chưa chắc đã phân loại khách hàng theo thứ tự rủi ro một cách chính xác.

Phân tích danh mục giúp chuyển các kết quả dự báo ở cấp độ từng khách hàng thành thông tin phục vụ giám sát, đánh giá và ra quyết định quản trị rủi ro.

### 2.2. Mục tiêu của dự án

Dự án hướng đến năm mục tiêu:

1. Xây dựng bộ dữ liệu khoản vay ở cấp độ từng khách hàng, bao gồm đặc điểm khách hàng, dư nợ đại diện, PD, điểm tín dụng và trạng thái nợ xấu.
2. Sử dụng SQL để tổng hợp và phân tích danh mục thay vì chỉ thao tác dữ liệu bằng Python.
3. Phân tích cơ cấu rủi ro, sự khác biệt giữa các nhóm khoản vay, mức độ tập trung và tổn thất kỳ vọng.
4. Đánh giá khả năng sắp xếp khách hàng theo mức độ rủi ro của mô hình chấm điểm.
5. Diễn giải kết quả thành những thông tin có thể hỗ trợ hoạt động quản trị danh mục tín dụng.

---

## 3. Dữ liệu và quá trình xây dựng danh mục

### 3.1. Nguồn dữ liệu

Dự án sử dụng German Credit Dataset, gồm 1.000 quan sát với các thông tin về khách hàng và khoản vay, chẳng hạn:

- Thời hạn vay (`duration`)
- Số tiền vay (`amount`)
- Độ tuổi (`age`)
- Lịch sử tín dụng (`credit_history`)
- Mức tiết kiệm (`savings`)
- Mục đích vay (`purpose`)
- Các đặc điểm khác của khách hàng
- Biến mục tiêu thể hiện nhóm khách hàng có rủi ro tín dụng tốt hoặc xấu

Đây là bộ dữ liệu công khai phục vụ học tập và nghiên cứu. Dữ liệu không phải hồ sơ khoản vay thực tế của một ngân hàng và không cung cấp đầy đủ lịch sử giải ngân, thanh toán, quá hạn, thu hồi nợ hoặc xử lý tài sản bảo đảm.

### 3.2. Xác định biến nợ xấu

Trong dự án, biến `credit_risk` được chuyển đổi thành biến nhị phân `default`:

\[
Default = 1 - CreditRisk
\]

Cách chuyển đổi này dựa trên giả định rằng dữ liệu gốc được mã hóa như sau:

- `credit_risk = 1`: Khách hàng có mức độ rủi ro tốt.
- `credit_risk = 0`: Khách hàng có mức độ rủi ro xấu.

Sau khi chuyển đổi:

- `default = 1`: Khách hàng thuộc nhóm rủi ro xấu.
- `default = 0`: Khách hàng thuộc nhóm rủi ro tốt.

**Lưu ý:** Nhãn rủi ro xấu trong bộ dữ liệu được sử dụng như biến đại diện cho tình trạng vỡ nợ trong dự án học tập. Không nên mặc định rằng nhãn này tương đương với định nghĩa vỡ nợ chính thức theo quy định của cơ quan quản lý hoặc quy định nội bộ của một ngân hàng.

### 3.3. Xây dựng bộ dữ liệu khoản vay

Notebook bổ sung hoặc xây dựng một số trường dữ liệu để hình thành bảng danh mục khoản vay:

| Trường dữ liệu | Cách xây dựng | Mục đích |
|---|---|---|
| `loan_id` | Tạo mã định danh tuần tự | Phân biệt từng bản ghi khoản vay |
| `origination_quarter` | Gán ngẫu nhiên một quý từ 2023Q1 đến 2024Q2 | Minh họa phân tích theo nhóm thời điểm giải ngân |
| `exposure_eur` | Sử dụng trường `amount` của dữ liệu gốc làm đại diện cho mức dư nợ | Tính tỷ trọng dư nợ và tổn thất kỳ vọng |
| `pd_estimate` | Xác suất dự báo từ mô hình Logistic Regression | Đo lường rủi ro dự báo ở cấp độ khách hàng |
| `credit_score` | Chuyển đổi từ PD dự báo | Phân nhóm và xếp hạng khách hàng |
| `default` / `is_default` | Đảo mã từ biến mục tiêu gốc | Xác định trạng thái rủi ro xấu |

### 3.4. Các giả định và dữ liệu mô phỏng

Đây là phần cần được công khai rõ ràng để người đọc không nhầm lẫn giữa dữ liệu gốc và dữ liệu mô phỏng.

| Nội dung | Cách xử lý trong dự án | Lý do | Hạn chế |
|---|---|---|---|
| Mã khoản vay | Tạo mã tuần tự | Dữ liệu gốc không có mã khoản vay theo cấu trúc hệ thống ngân hàng | Không phải mã tài khoản thực tế |
| Quý giải ngân | Gán ngẫu nhiên trong sáu quý, sử dụng `random_state` cố định | Dữ liệu gốc không có ngày giải ngân, trong khi phân tích Vintage cần biến thời gian hình thành khoản vay | Không phản ánh lịch sử giải ngân thực tế |
| Dư nợ | Dùng `amount` làm đại diện cho mức dư nợ | Cần một đại lượng phơi nhiễm để minh họa tính toán ở cấp độ danh mục | Không phải dư nợ gốc còn lại hoặc EAD đã được xác minh |
| Đơn vị tiền tệ | Tên trường hiển thị là `exposure_eur` | Thống nhất cách trình bày trong ví dụ | Chưa có bước xác minh hoặc quy đổi đơn vị tiền tệ của dữ liệu gốc; không nên khẳng định số liệu thực sự là EUR |
| LGD | Giả định cố định 45% | Cho phép tính tổn thất kỳ vọng khi không có dữ liệu thu hồi nợ | Không được ước lượng từ dữ liệu thu hồi thực tế |
| Ngưỡng xếp hạng | Chia điểm thành các khoảng A–E do người phân tích quy định | Giúp trình bày danh mục theo nhóm rủi ro | Chưa được tối ưu hoặc phê duyệt như ngưỡng chính sách của ngân hàng |

**Ý nghĩa của các giả định:** Những trường bổ sung giúp minh họa quy trình phân tích danh mục, nhưng không biến bộ dữ liệu học tập thành dữ liệu lịch sử thực tế của ngân hàng.

Đặc biệt, `exposure_eur` chỉ nên được hiểu là đại diện cho mức phơi nhiễm trong mô phỏng. Trong hoạt động ngân hàng, cần phân biệt rõ số tiền vay ban đầu, dư nợ hiện tại và dư nợ tại thời điểm vỡ nợ (Exposure at Default – EAD).

---

## 4. Phương pháp thực hiện

Quy trình phân tích được triển khai theo thứ tự:

1. Đọc và kiểm tra dữ liệu khách hàng.
2. Chuẩn hóa biến mục tiêu về dạng nhị phân.
3. Chia dữ liệu thành tập huấn luyện và tập kiểm tra.
4. Chia các biến số thành các khoảng dựa trên phân vị của tập huấn luyện.
5. Tính WOE trên tập huấn luyện.
6. Lựa chọn biến dựa trên Information Value (IV).
7. Huấn luyện Logistic Regression trên các biến đã chuyển đổi WOE.
8. Dự báo PD và chuyển PD thành điểm tín dụng.
9. Xây dựng bảng dữ liệu khoản vay.
10. Đưa bảng khoản vay vào SQLite.
11. Sử dụng sáu truy vấn SQL để phân tích danh mục.

### 4.1. Chuyển đổi WOE và mô hình Logistic Regression

Dự án sử dụng phương pháp Weight of Evidence (WOE) trước khi huấn luyện Logistic Regression.

Với một nhóm giá trị (bin) \(i\):

\[
WOE_i = \ln\left(\frac{Distribution\ of\ Good_i}{Distribution\ of\ Bad_i}\right)
\]

Trong đó:

- `Distribution of Good`: Tỷ trọng quan sát tốt thuộc bin \(i\) trên tổng số quan sát tốt.
- `Distribution of Bad`: Tỷ trọng quan sát xấu thuộc bin \(i\) trên tổng số quan sát xấu.

WOE dương cho thấy bin có tỷ trọng khách hàng tốt tương đối cao hơn; WOE âm cho thấy bin có tỷ trọng khách hàng xấu tương đối cao hơn. Cách diễn giải này phụ thuộc vào quy ước mã hóa biến mục tiêu.

Dự án cộng thêm 0,5 vào số lượng Good và Bad khi tính WOE nhằm hạn chế vấn đề chia cho 0 khi một bin không có quan sát thuộc một trong hai nhóm.

Information Value được tính theo công thức:

\[
IV = \sum_i (Distribution\ of\ Good_i - Distribution\ of\ Bad_i)\times WOE_i
\]

Dự án giữ lại các biến có IV lớn hơn hoặc bằng 0,02.

**Lựa chọn phương pháp:** Ranh giới các khoảng của biến số được xác định từ tập huấn luyện, sau đó áp dụng lại cho dữ liệu còn lại. Cách làm này hạn chế việc sử dụng thông tin từ tập kiểm tra để quyết định ranh giới phân nhóm.

Phần triển khai hiện tại sử dụng chia khoảng theo phân vị (quantile binning), chưa phải quy trình fine classing/coarse classing được tối ưu đầy đủ. Vì vậy, không nên khẳng định các khoảng đã là tối ưu hoặc bảo đảm tính đơn điệu của WOE.

### 4.2. Ước tính xác suất vỡ nợ (PD)

Logistic Regression ước tính xác suất thuộc lớp mục tiêu `default = 1`:

\[
PD_i = P(Default_i=1\mid X_i)
\]

Mỗi khách hàng nhận được một giá trị PD dự báo.

Cần phân biệt hai đại lượng:

- **PD dự báo:** Xác suất vỡ nợ do mô hình ước tính.
- **Tỷ lệ nợ xấu quan sát:** Tỷ lệ bản ghi có nhãn `default = 1` trong dữ liệu.

Hai đại lượng này không nhất thiết bằng nhau. Việc so sánh chúng giúp đánh giá mức độ phù hợp giữa dự báo của mô hình và kết quả quan sát.

### 4.3. Chuyển đổi PD thành điểm tín dụng

Dự án chuyển PD thành điểm tín dụng bằng công thức log-odds:

\[
Score = Offset + Factor \times \ln\left(\frac{1-PD}{PD}\right)
\]

Trong đó:

\[
Factor = \frac{PDO}{\ln(2)}
\]

Với các tham số được sử dụng:

- Điểm cơ sở (Base Score): 600
- Tỷ lệ odds cơ sở (Base Odds): 50:1
- Số điểm để odds tăng gấp đôi (Points to Double the Odds – PDO): 20

\[
Factor = \frac{20}{\ln(2)}
\]

\[
Offset = 600 - Factor\times\ln(50)
\]

Theo cách thiết lập này, điểm càng cao thì odds Good-to-Bad càng lớn và PD ước tính càng thấp.

Việc chuyển PD thành điểm giúp kết quả mô hình dễ trình bày, phân nhóm và sử dụng trong báo cáo quản trị hơn.

### 4.4. Giới hạn trong đánh giá mô hình

Notebook huấn luyện mô hình trên tập huấn luyện, nhưng sau đó tạo `pd_estimate` cho toàn bộ dữ liệu và thực hiện thống kê danh mục cũng như phân tích decile trên cả 1.000 quan sát.

Vì vậy, kết quả Q1 và Q6 là kết quả minh họa trên toàn bộ mẫu, có bao gồm các quan sát đã tham gia huấn luyện. Đây **chưa phải kết quả đánh giá độc lập trên tập dữ liệu ngoài mẫu**.

Khi đánh giá mô hình trong môi trường thực tế, cần sử dụng tập kiểm tra độc lập hoặc tập dữ liệu theo thời gian (out-of-time validation), đồng thời kiểm tra khả năng phân biệt, hiệu chỉnh PD và độ ổn định của mô hình.

---

## 5. Thiết kế cơ sở dữ liệu và triển khai SQL

### 5.1. Vì sao sử dụng SQLite?

Sau khi xây dựng dữ liệu khoản vay bằng Python, notebook lưu dữ liệu vào cơ sở dữ liệu SQLite có tên `loan_portfolio.db`.

Cách tổ chức này tách quy trình thành hai phần:

- **Python:** Làm sạch dữ liệu, biến đổi đặc trưng, ước tính PD và tạo điểm tín dụng.
- **SQL:** Tổng hợp danh mục, phân khúc khách hàng, phân tích theo thời gian, xếp hạng và lập báo cáo.

Đây là cách phân chia công việc có tính thực tiễn. Trong môi trường ngân hàng, chuyên viên phân tích rủi ro thường phải kết hợp kết quả mô hình với dữ liệu vận hành và sử dụng SQL để truy xuất, tổng hợp thông tin quản trị.

### 5.2. Bảng dữ liệu khoản vay

Notebook tạo bảng `loan_book` với các trường tiêu biểu:

| Trường | Ý nghĩa |
|---|---|
| `loan_id` | Mã khoản vay mô phỏng |
| `origination_quarter` | Nhóm quý giải ngân mô phỏng |
| `exposure_eur` | Đại diện mức phơi nhiễm dựa trên trường `amount` |
| `credit_score` | Điểm tín dụng do mô hình tạo ra |
| `pd_estimate` | Xác suất vỡ nợ dự báo |
| `is_default` | Trạng thái rủi ro xấu quan sát |
| `purpose` | Mục đích vay |
| `credit_history` | Lịch sử tín dụng |
| `savings_band` | Nhóm tiền tiết kiệm |

Notebook cũng tạo chỉ mục (index) cho `credit_score` và `origination_quarter`.

**Vì sao tạo index?** Chỉ mục có thể cải thiện tốc độ truy vấn khi bảng thường xuyên được lọc hoặc truy cập theo các trường tương ứng. Với bộ dữ liệu chỉ có 1.000 dòng, lợi ích tốc độ có thể không đáng kể; tuy nhiên, thao tác này thể hiện nhận thức cơ bản về tối ưu hóa truy vấn cơ sở dữ liệu.

---

## 6. Phân tích danh mục và diễn giải kết quả

## 6.1. Phân tích danh mục theo nhóm điểm tín dụng

### Câu hỏi nghiệp vụ

Dư nợ được phân bổ như thế nào giữa các nhóm điểm tín dụng và mỗi nhóm có mức tổn thất kỳ vọng ra sao?

### Vì sao cần phân tích?

Ngân hàng cần biết không chỉ số lượng khách hàng thuộc từng nhóm rủi ro mà còn phải biết tổng mức phơi nhiễm và tổn thất kỳ vọng của từng nhóm.

Hai nhóm rủi ro có thể có số lượng khách hàng tương đương nhưng quy mô dư nợ rất khác nhau. Do đó, chỉ sử dụng số lượng tài khoản để đánh giá rủi ro danh mục là chưa đủ.

### Phương pháp

Notebook chia khách hàng thành năm nhóm điểm:

| Nhóm | Khoảng điểm |
|---|---:|
| A | Từ 560 trở lên |
| B | 530–559 |
| C | 505–529 |
| D | 480–504 |
| E | Dưới 480 |

Với mỗi nhóm, SQL tính:

- Số lượng khoản vay.
- Tổng mức phơi nhiễm.
- Điểm tín dụng bình quân.
- PD dự báo bình quân.
- Tỷ lệ nợ xấu quan sát.
- Tổn thất kỳ vọng.

Tổn thất kỳ vọng (Expected Loss – EL) được tính theo công thức:

\[
EL = EAD\times PD\times LGD
\]

Ở cấp độ khoản vay:

\[
EL_i = Exposure_i\times PD_i\times45\%
\]

Ở cấp độ toàn danh mục:

\[
EL_{Portfolio}=\sum_i Exposure_i\times PD_i\times45\%
\]

LGD 45% là giả định cố định phục vụ minh họa, không phải kết quả ước lượng từ dữ liệu thu hồi nợ.

### Kết quả

| Nhóm | Số khoản vay | Dư nợ đại diện | PD bình quân | Tỷ lệ nợ xấu quan sát | Tổn thất kỳ vọng |
|---|---:|---:|---:|---:|---:|
| A | 187 | 468.329 | 4,31% | 4,81% | 9.189 |
| B | 233 | 717.735 | 12,30% | 8,15% | 40.067 |
| C | 211 | 638.630 | 26,28% | 29,38% | 76.398 |
| D | 208 | 738.507 | 45,43% | 46,63% | 152.209 |
| E | 161 | 708.057 | 70,04% | 70,19% | 227.821 |

### Diễn giải

Kết quả cho thấy PD dự báo và tỷ lệ nợ xấu quan sát nhìn chung tăng khi điểm tín dụng giảm.

Nhóm E có 161 khoản vay với tỷ lệ nợ xấu quan sát 70,19%, trong khi nhóm A chỉ có 4,81%.

Nhóm E cũng có tổn thất kỳ vọng lớn nhất, khoảng 227.821 đơn vị báo cáo.

Điều này cho thấy việc phân nhóm theo điểm tín dụng giúp nhận diện sự khác biệt về mức độ rủi ro trong danh mục.

Một điểm cần chú ý là nhóm B có PD dự báo 12,30%, nhưng tỷ lệ nợ xấu quan sát là 8,15%. Chênh lệch này có thể đến từ biến động mẫu, vấn đề hiệu chỉnh PD hoặc việc các thống kê được tính trên dữ liệu có cả những quan sát dùng để huấn luyện mô hình.

### Ngân hàng có thể sử dụng kết quả như thế nào?

- Theo dõi dư nợ và tổn thất kỳ vọng theo từng nhóm rủi ro.
- Xây dựng chính sách phê duyệt hoặc định giá khác nhau theo mức độ rủi ro, trên cơ sở hiệu quả kinh doanh và khẩu vị rủi ro.
- Xác định nhóm khách hàng cần thẩm định chặt chẽ hơn.
- Theo dõi việc nhóm rủi ro cao có đang đóng góp tỷ trọng tổn thất lớn bất thường hay không.
- Hỗ trợ báo cáo quản trị và thảo luận về giới hạn danh mục.

**Lưu ý phương pháp:** Các ngưỡng điểm A–E được lựa chọn thủ công trong dự án. Trong thực tế, ngưỡng xếp hạng cần được xây dựng dựa trên lịch sử nợ xấu, khẩu vị rủi ro, chiến lược kinh doanh và kết quả thẩm định mô hình.

---

## 6.2. Phân tích theo nhóm thời điểm giải ngân (Vintage Analysis)

### Câu hỏi nghiệp vụ

Các nhóm khoản vay được gán vào những quý giải ngân khác nhau có tỷ lệ nợ xấu khác nhau không? Tỷ lệ nợ xấu quan sát có chênh lệch so với PD dự báo không?

### Vì sao cần phân tích?

Vintage Analysis là phương pháp theo dõi hiệu quả tín dụng của các nhóm khoản vay được hình thành trong cùng một giai đoạn giải ngân.

Phân tích này có thể giúp ngân hàng nhận diện liệu những khoản vay mới có đang thể hiện chất lượng tín dụng kém hơn các nhóm trước đó hay không.

Một số nguyên nhân có thể khiến chất lượng của các nhóm giải ngân khác nhau:

- Tiêu chuẩn thẩm định thay đổi.
- Cơ cấu khách hàng thay đổi.
- Điều kiện kinh tế thay đổi.
- Chính sách cho vay thay đổi.
- Kênh tiếp cận hoặc thu hút khách hàng thay đổi.

### Phương pháp

SQL nhóm dữ liệu theo `origination_quarter` và tính tỷ lệ nợ xấu:

\[
Default\ Rate=\frac{Number\ of\ Defaults}{Number\ of\ Accounts}
\]

Đồng thời, truy vấn tính PD dự báo bình quân và chênh lệch giữa tỷ lệ nợ xấu quan sát với PD dự báo:

\[
Variance_{pp}=Observed\ Default\ Rate-Average\ Predicted\ PD
\]

Chênh lệch được biểu diễn bằng **điểm phần trăm (percentage points – pp)**, không phải phần trăm thay đổi tương đối.

### Kết quả

| Nhóm quý | Số khoản vay | Tỷ lệ nợ xấu quan sát | PD dự báo | Chênh lệch (điểm %) |
|---|---:|---:|---:|---:|
| 2023Q1 | 182 | 29,67% | 30,50% | -0,83 |
| 2023Q2 | 152 | 28,95% | 30,30% | -1,35 |
| 2023Q3 | 157 | 26,11% | 27,54% | -1,43 |
| 2023Q4 | 173 | 29,48% | 30,35% | -0,87 |
| 2024Q1 | 177 | 29,94% | 29,67% | +0,27 |
| 2024Q2 | 159 | 35,85% | 31,18% | +4,67 |

### Diễn giải

Nhóm 2024Q2 có tỷ lệ nợ xấu quan sát 35,85%, cao hơn PD dự báo bình quân 31,18%.

Chênh lệch là +4,67 điểm phần trăm. Điều này có nghĩa tỷ lệ nợ xấu quan sát của nhóm cao hơn mức PD mà mô hình dự báo bình quân.

Nếu xuất hiện trong danh mục thực tế, đây có thể là tín hiệu để bộ phận quản trị rủi ro điều tra sâu hơn về cơ cấu khách hàng, chất lượng thẩm định, kênh giải ngân hoặc mức độ phù hợp của mô hình.

### Ngân hàng có thể sử dụng kết quả như thế nào?

- Theo dõi chất lượng các nhóm khoản vay mới giải ngân.
- So sánh kết quả thực tế với mức rủi ro mô hình dự báo.
- Nhận diện nhóm giải ngân có dấu hiệu suy giảm chất lượng.
- Điều tra nguyên nhân từ chính sách thẩm định hoặc kênh phân phối.
- Hỗ trợ hoạt động giám sát mô hình và rà soát danh mục.

### Giả định và hạn chế quan trọng

German Credit Dataset không có ngày giải ngân thực tế. Vì vậy, notebook gán ngẫu nhiên các quý từ 2023Q1 đến 2024Q2 bằng một giá trị `random_state` cố định.

Do đó, đây là **phân tích nhóm thời gian giải ngân mô phỏng**, không phải Vintage Analysis thực sự trên dữ liệu lịch sử.

Ngoài ra, Vintage Analysis trong thực tế thường theo dõi thời gian kể từ khi giải ngân (months-on-book – MOB). Tỷ lệ nợ xấu của các nhóm cần được so sánh tại cùng thời gian trưởng thành, chẳng hạn sau 3, 6, 9 hoặc 12 tháng kể từ ngày giải ngân.

Truy vấn hiện tại chỉ so sánh tỷ lệ nợ xấu tổng hợp giữa các nhóm, chưa kiểm soát thời gian khoản vay đã tồn tại. Vì vậy, không thể kết luận một quý giải ngân thực tế có chất lượng kém hơn quý khác từ kết quả mô phỏng này.

---

## 6.3. Theo dõi biến động điểm tín dụng bình quân theo quý

### Câu hỏi nghiệp vụ

Điểm tín dụng bình quân thay đổi như thế nào giữa các nhóm quý?

### Vì sao cần phân tích?

Biến động điểm tín dụng bình quân có thể phản ánh sự thay đổi trong hồ sơ rủi ro của nhóm khách hàng mới.

Ví dụ, điểm bình quân giảm có thể là dấu hiệu ngân hàng đang thu hút hoặc phê duyệt những khách hàng có hồ sơ tín dụng yếu hơn.

Tuy nhiên, không nên sử dụng riêng điểm bình quân để kết luận chất lượng danh mục đã thay đổi. Cần xem xét thêm cơ cấu khách hàng, dư nợ, PD và kết quả trả nợ.

### Phương pháp

Notebook tính điểm tín dụng bình quân theo từng quý, sau đó sử dụng hàm cửa sổ:

```sql
LAG(avg_score) OVER (ORDER BY origination_quarter)
```

`LAG()` lấy giá trị của dòng đứng trước trong thứ tự thời gian đã sắp xếp.

Mức thay đổi giữa hai quý liên tiếp được tính như sau:

\[
QoQ\ Change_t=AverageScore_t-AverageScore_{t-1}
\]

Nếu kết quả dương, điểm bình quân tăng; nếu kết quả âm, điểm bình quân giảm.

### Kết quả

| Nhóm quý | Điểm bình quân | Điểm quý trước | Mức thay đổi |
|---|---:|---:|---:|
| 2023Q1 | 519,8 | – | – |
| 2023Q2 | 521,9 | 519,8 | +2,1 |
| 2023Q3 | 525,6 | 521,9 | +3,8 |
| 2023Q4 | 519,4 | 525,6 | -6,3 |
| 2024Q1 | 523,1 | 519,4 | +3,8 |
| 2024Q2 | 517,5 | 523,1 | -5,6 |

### Diễn giải

Điểm tín dụng bình quân tăng từ 2023Q1 đến 2023Q3, sau đó giảm trong 2023Q4.

Điểm bình quân tăng trở lại ở 2024Q1 rồi giảm 5,6 điểm trong 2024Q2 so với quý trước.

Trong danh mục thực tế, biến động này có thể là cơ sở để kiểm tra sự thay đổi về chất lượng khách hàng hoặc chính sách thu hút khách hàng.

### Ngân hàng có thể sử dụng kết quả như thế nào?

- Theo dõi sự thay đổi về chất lượng tín dụng của khách hàng mới.
- So sánh hồ sơ khách hàng giữa các kênh, sản phẩm hoặc chi nhánh.
- Kiểm tra tác động của thay đổi chính sách cho vay đến cơ cấu khách hàng.
- Kết hợp với tỷ lệ nợ xấu và PD để theo dõi rủi ro danh mục.

### Vì sao sử dụng `LAG()`?

Có thể sử dụng phép tự kết nối bảng (self-join) để so sánh từng quý với quý trước. Tuy nhiên, `LAG()` ngắn gọn hơn và thể hiện trực tiếp yêu cầu lấy giá trị ở dòng liền trước trong một chuỗi đã sắp xếp.

Đây là ứng dụng thực tế của hàm cửa sổ trong SQL khi xây dựng báo cáo theo thời gian.

### Hạn chế

Do quý giải ngân được gán ngẫu nhiên, chuỗi quý không phản ánh lịch sử cho vay thực tế. Mức tăng giảm điểm bình quân chỉ thể hiện sự khác biệt giữa các nhóm mô phỏng, không phải bằng chứng về sự cải thiện hay suy giảm thực sự trong chất lượng thẩm định của ngân hàng.

---

## 6.4. Phân tích rủi ro tập trung theo mục đích vay

### Câu hỏi nghiệp vụ

Danh mục có đang tập trung quá nhiều dư nợ vào một số mục đích vay nhất định không?

### Vì sao cần phân tích?

Một danh mục có thể có PD của từng khách hàng ở mức chấp nhận được nhưng vẫn đối mặt với rủi ro tập trung.

Nếu phần lớn dư nợ tập trung vào một sản phẩm, ngành nghề hoặc nhóm khách hàng, những biến động bất lợi ảnh hưởng đến phân khúc đó có thể tác động đáng kể đến toàn bộ danh mục.

Phân tích tập trung giúp ngân hàng xác định những phân khúc đang chiếm tỷ trọng lớn trong tổng mức phơi nhiễm.

### Phương pháp

Notebook nhóm các khoản vay theo `purpose` và tính:

- Số lượng khoản vay.
- Tổng mức phơi nhiễm.
- Tỷ trọng phơi nhiễm trên toàn danh mục.
- Tỷ trọng lũy kế.
- PD dự báo bình quân.
- Trạng thái vượt ngưỡng tập trung.

Tỷ trọng phơi nhiễm của phân khúc \(j\):

\[
Exposure\ Share_j=
\frac{Exposure_j}{Total\ Portfolio\ Exposure}\times100
\]

Tỷ trọng lũy kế được tính bằng hàm cửa sổ, sắp xếp các mục đích vay theo mức phơi nhiễm giảm dần.

Notebook sử dụng ngưỡng tập trung minh họa là 20%.

### Kết quả

| Mục đích vay | Số khoản vay | Tỷ trọng dư nợ | Tỷ trọng lũy kế | PD bình quân |
|---|---:|---:|---:|---:|
| New car | 234 | 21,91% | 21,91% | 30,60% |
| Domestic appliances | 280 | 21,29% | 43,20% | 21,48% |
| Radio/television | 181 | 16,97% | 60,17% | 35,18% |
| Used car | 103 | 16,91% | 77,08% | 22,18% |
| Others | 97 | 12,33% | 89,41% | 38,11% |
| Retraining | 50 | 4,86% | 94,27% | 46,54% |
| Furniture/equipment | 12 | 3,01% | 97,28% | 59,71% |
| Education | 22 | 1,83% | 99,12% | 36,05% |
| Repairs | 12 | 0,55% | 99,67% | 33,06% |
| Business | 9 | 0,33% | 100,00% | 20,23% |

### Diễn giải

Có hai mục đích vay vượt ngưỡng tập trung minh họa 20%:

- New car: 21,91%.
- Domestic appliances: 21,29%.

Hai nhóm này chiếm tổng cộng 43,20% mức phơi nhiễm của danh mục.

Điều này cho thấy một phần đáng kể danh mục mô phỏng đang tập trung vào hai mục đích vay trên.

Cần phân biệt giữa **mức độ tập trung dư nợ** và **mức độ rủi ro tín dụng**. Ví dụ, nhóm Furniture/equipment có PD bình quân tương đối cao, 59,71%, nhưng chỉ chiếm 3,01% tổng phơi nhiễm.

Một phân khúc có rủi ro bình quân cao chưa chắc là phân khúc đóng góp nhiều nhất vào tổng rủi ro danh mục.

### Ngân hàng có thể sử dụng kết quả như thế nào?

- Theo dõi mức độ tập trung dư nợ theo sản phẩm hoặc mục đích vay.
- Kiểm tra các giới hạn tập trung nội bộ.
- Xác định phân khúc cần đánh giá rủi ro sâu hơn.
- Hỗ trợ quyết định đa dạng hóa danh mục.
- Kết hợp tỷ trọng dư nợ với PD và EL để ưu tiên các phân khúc cần giám sát.

### Vì sao sử dụng ngưỡng 20%?

Ngưỡng 20% là giả định minh họa của dự án, không phải giới hạn bắt buộc theo Basel hay một tiêu chuẩn chung áp dụng cho mọi ngân hàng.

Trong thực tế, giới hạn tập trung phụ thuộc vào khẩu vị rủi ro, cơ cấu danh mục, chiến lược sản phẩm, năng lực vốn và chính sách quản trị nội bộ.

Có thể mở rộng phân tích sang các chiều khác như ngành nghề, địa lý, chi nhánh, sản phẩm hoặc nhóm khách hàng nếu có dữ liệu phù hợp.

---

## 6.5. Phân tích tổn thất kỳ vọng theo phân khúc khách hàng

### Câu hỏi nghiệp vụ

Những tổ hợp đặc điểm về lịch sử tín dụng và mức tiết kiệm đóng góp nhiều nhất vào tổn thất kỳ vọng của danh mục?

### Vì sao cần phân tích?

Nếu chỉ phân tích từng biến riêng lẻ, người phân tích có thể bỏ qua sự khác biệt giữa các nhóm khách hàng có nhiều đặc điểm kết hợp.

Ví dụ, khách hàng có cùng loại lịch sử tín dụng nhưng mức tiết kiệm khác nhau có thể có hồ sơ rủi ro khác nhau.

Phân tích theo tổ hợp đặc điểm giúp nhận diện các phân khúc đóng góp đáng kể vào tổn thất kỳ vọng, từ đó ưu tiên điều tra và giám sát.

### Phương pháp

Notebook nhóm dữ liệu theo hai trường:

- `credit_history`: Lịch sử tín dụng.
- `savings_band`: Nhóm tiền tiết kiệm.

Với mỗi tổ hợp, SQL tính:

- Số lượng khoản vay.
- Tổng mức phơi nhiễm.
- PD bình quân.
- Tổn thất kỳ vọng.
- Tỷ lệ tổn thất kỳ vọng trên mức phơi nhiễm.
- Thứ hạng tổn thất kỳ vọng.

Tổn thất kỳ vọng của phân khúc:

\[
EL_{segment}=
\sum_{i=1}^{n}Exposure_i\times PD_i\times LGD
\]

Tỷ lệ tổn thất kỳ vọng:

\[
EL\ Rate=
\frac{Expected\ Loss}{Total\ Exposure}\times100
\]

Truy vấn sử dụng:

- CTE để tạo bảng kết quả tổng hợp theo phân khúc.
- `GROUP BY` để xác định từng tổ hợp đặc điểm.
- `HAVING COUNT(*) >= 20` để loại các nhóm có quá ít quan sát.
- `RANK()` để xếp hạng phân khúc theo tổn thất kỳ vọng.
- `LIMIT 10` để hiển thị mười phân khúc có tổn thất kỳ vọng lớn nhất.

### Vì sao sử dụng `HAVING COUNT(*) >= 20`?

Những nhóm có số lượng quan sát quá nhỏ có thể tạo ra tỷ lệ rủi ro thiếu ổn định.

Ví dụ, một phân khúc chỉ có hai khách hàng và một khách hàng thuộc nhóm xấu sẽ có tỷ lệ nợ xấu 50%. Tỷ lệ này có thể gây hiểu nhầm nếu được đặt cạnh những phân khúc có hàng trăm khách hàng.

Ngưỡng tối thiểu 20 quan sát được sử dụng như một bộ lọc báo cáo minh họa. Đây không phải cỡ mẫu tối thiểu được xác định bằng phương pháp thống kê và cũng không bảo đảm mọi phân khúc còn lại đều có kết quả đáng tin cậy.

### Kết quả

Phân khúc đứng đầu bảng xếp hạng có đặc điểm:

- Lịch sử tín dụng: Existing credits paid back duly till now.
- Tiền tiết kiệm: Below 100 DM.
- Số khoản vay: 318.
- Mức phơi nhiễm: 950.351.
- PD bình quân: 38,49%.
- Tổn thất kỳ vọng: 188.614.
- Tỷ lệ tổn thất kỳ vọng: 19,85%.

Phân khúc đứng thứ hai có đặc điểm:

- Lịch sử tín dụng: Critical account / other credits existing.
- Tiền tiết kiệm: Below 100 DM.
- Số khoản vay: 180.
- Mức phơi nhiễm: 551.747.
- PD bình quân: 24,34%.
- Tổn thất kỳ vọng: 71.261.
- Tỷ lệ tổn thất kỳ vọng: 12,92%.

### Diễn giải

Phân khúc đứng đầu đóng góp mức tổn thất kỳ vọng lớn nhất trong các tổ hợp được hiển thị.

Tuy nhiên, điều đó không đồng nghĩa phân khúc này có tỷ lệ tổn thất trên mỗi đơn vị dư nợ cao nhất.

Tổng tổn thất kỳ vọng phụ thuộc đồng thời vào quy mô phơi nhiễm và PD. Một phân khúc có quy mô lớn có thể tạo ra tổn thất kỳ vọng lớn ngay cả khi tỷ lệ tổn thất của nó không cao nhất.

Vì vậy, cần xem xét đồng thời:

- **Giá trị tổn thất kỳ vọng:** Giúp xác định phân khúc đóng góp nhiều nhất vào tổng tổn thất.
- **Tỷ lệ tổn thất kỳ vọng:** Giúp so sánh cường độ rủi ro tương đối giữa các phân khúc.

Đây là điểm quan trọng khi lựa chọn phân khúc cần ưu tiên quản lý.

### Ngân hàng có thể sử dụng kết quả như thế nào?

- Xác định phân khúc khách hàng đóng góp nhiều nhất vào tổn thất kỳ vọng.
- Ưu tiên rà soát các phân khúc có mức tổn thất đáng kể.
- Xây dựng chính sách thẩm định hoặc giám sát phù hợp hơn với từng nhóm.
- So sánh quy mô tổn thất với tỷ lệ tổn thất.
- Hỗ trợ phân khúc khách hàng và thảo luận về định giá theo rủi ro.

### Lưu ý phương pháp

Lịch sử tín dụng và mức tiết kiệm trong phân tích là các đặc điểm có liên hệ với rủi ro trong bộ dữ liệu. Kết quả không chứng minh quan hệ nhân quả.

Không thể kết luận rằng việc thay đổi mức tiết kiệm hoặc lịch sử tín dụng của khách hàng sẽ trực tiếp làm thay đổi PD theo một mức xác định.

---

## 6.6. Đánh giá khả năng phân hạng rủi ro bằng phương pháp chia nhóm điểm (Decile Analysis)

### Câu hỏi nghiệp vụ

Mô hình chấm điểm có sắp xếp khách hàng theo thứ tự rủi ro hợp lý không?

### Vì sao cần phân tích?

Một mô hình chấm điểm tín dụng cần có khả năng phân biệt và xếp hạng khách hàng theo mức độ rủi ro.

Nếu mô hình hoạt động hợp lý, những khách hàng có điểm thấp thường có tỷ lệ nợ xấu cao hơn, trong khi những khách hàng có điểm cao thường có tỷ lệ nợ xấu thấp hơn.

Đây là một biểu hiện của khả năng phân biệt rủi ro (discriminatory power) của mô hình.

### Phương pháp

Notebook sử dụng:

```sql
NTILE(10) OVER (ORDER BY credit_score)
```

`NTILE(10)` chia các quan sát thành mười nhóm có số lượng tương đối bằng nhau dựa trên điểm tín dụng tăng dần.

Do sắp xếp điểm theo chiều tăng dần:

- Decile 1 chứa nhóm điểm thấp nhất, được kỳ vọng có rủi ro cao nhất.
- Decile 10 chứa nhóm điểm cao nhất, được kỳ vọng có rủi ro thấp nhất.

Với mỗi nhóm, truy vấn tính:

- Số lượng khoản vay.
- Điểm thấp nhất và cao nhất.
- Số lượng khách hàng xấu.
- Tỷ lệ nợ xấu.
- Tỷ lệ lũy kế số khách hàng xấu được bao phủ.

Tỷ lệ nợ xấu của nhóm \(d\):

\[
Default\ Rate_d=
\frac{Defaults_d}{Accounts_d}\times100
\]

Tỷ lệ lũy kế khách hàng xấu:

\[
Cumulative\ Bad\ Capture_d=
\frac{\sum_{j=1}^{d}Defaults_j}{Total\ Defaults}\times100
\]

Chỉ số lũy kế cho biết khi xét lần lượt từ nhóm điểm thấp nhất lên các nhóm điểm cao hơn, đã bao phủ được bao nhiêu phần trăm tổng số khách hàng xấu.

### Kết quả

| Nhóm điểm | Khoảng điểm | Tỷ lệ nợ xấu | Tỷ lệ lũy kế khách hàng xấu |
|---|---:|---:|---:|
| 1 | 422–468 | 74,0% | 24,7% |
| 2 | 468–485 | 60,0% | 44,7% |
| 3 | 485–497 | 47,0% | 60,3% |
| 4 | 497–509 | 39,0% | 73,3% |
| 5 | 509–521 | 34,0% | 84,7% |
| 6 | 521–533 | 19,0% | 91,0% |
| 7 | 533–545 | 8,0% | 93,7% |
| 8 | 545–557 | 8,0% | 96,3% |
| 9 | 558–576 | 9,0% | 99,3% |
| 10 | 576–643 | 2,0% | 100,0% |

### Diễn giải

Nhóm điểm thấp nhất có tỷ lệ nợ xấu 74%, trong khi nhóm điểm cao nhất chỉ có 2%.

Tỷ số giữa hai tỷ lệ là:

\[
Risk\ Separation=\frac{74\%}{2\%}=37
\]

Ba nhóm điểm thấp nhất chứa 60,3% tổng số khách hàng xấu.

Năm nhóm điểm thấp nhất chứa 84,7% tổng số khách hàng xấu.

Kết quả cho thấy điểm tín dụng có khả năng sắp xếp khách hàng theo mức độ rủi ro khá rõ trong mẫu dữ liệu này: nhóm điểm thấp nhìn chung có tỷ lệ nợ xấu cao hơn nhóm điểm cao.

Tuy nhiên, xu hướng không hoàn toàn đơn điệu. Chẳng hạn, nhóm 9 có tỷ lệ nợ xấu 9%, cao hơn mức 8% của nhóm 8. Sai khác cục bộ có thể xuất hiện do biến động mẫu và cần được xem xét thay vì bỏ qua.

### Ngân hàng có thể sử dụng kết quả như thế nào?

- Đánh giá mô hình có phân biệt được các nhóm khách hàng theo mức độ rủi ro hay không.
- Xác định nhóm điểm thấp cần được thẩm định hoặc giám sát chặt chẽ hơn.
- Hỗ trợ thảo luận về ngưỡng điểm phê duyệt.
- Theo dõi sự thay đổi trong khả năng phân hạng của mô hình qua thời gian.
- Trình bày kết quả mô hình với bộ phận kinh doanh và quản trị rủi ro.

### Giới hạn của đánh giá

Phân tích decile đánh giá khả năng xếp hạng rủi ro, không đại diện cho toàn bộ chất lượng dự báo của mô hình.

Kết quả trong notebook được tính trên toàn bộ dữ liệu, bao gồm cả các quan sát dùng để huấn luyện mô hình. Vì vậy, đây chưa phải kết quả đánh giá độc lập ngoài mẫu.

Tỷ số phân biệt rủi ro 37 lần chỉ là một thống kê mô tả trong mẫu, không thể thay thế quy trình thẩm định mô hình đầy đủ.

Một quy trình đánh giá hoàn chỉnh hơn cần bổ sung:

- ROC-AUC và Gini để đánh giá khả năng phân biệt.
- KS để đo mức độ tách biệt giữa phân phối khách hàng tốt và xấu.
- Phân tích hiệu chỉnh PD (calibration), so sánh PD dự báo với tỷ lệ nợ xấu quan sát.
- Kiểm định ngoài thời gian (out-of-time validation).
- Population Stability Index (PSI) và các kiểm tra độ ổn định khác.
- Khoảng tin cậy hoặc đánh giá bất định thống kê khi phù hợp.

---

## 7. Tổng hợp phát hiện và hàm ý quản trị

Sáu nội dung phân tích cung cấp một số góc nhìn về danh mục tín dụng mô phỏng.

### 7.1. Rủi ro tăng khi điểm tín dụng giảm

Tỷ lệ nợ xấu quan sát tăng từ 4,81% ở nhóm A lên 70,19% ở nhóm E.

**Hàm ý:** Có thể sử dụng điểm tín dụng để phân nhóm rủi ro, nhưng cần thẩm định độc lập trước khi đưa các ngưỡng điểm vào chính sách vận hành.

### 7.2. Nhóm 2024Q2 có tỷ lệ nợ xấu quan sát cao hơn PD dự báo

Tỷ lệ nợ xấu quan sát là 35,85%, so với PD dự báo bình quân 31,18%.

**Hàm ý:** Trong danh mục thực tế, chênh lệch này có thể là tín hiệu để điều tra cơ cấu khách hàng, thay đổi chính sách thẩm định và mức độ hiệu chỉnh của mô hình. Tuy nhiên, nhóm thời gian trong dự án được gán ngẫu nhiên nên không thể kết luận có sự suy giảm chất lượng tín dụng thực tế.

### 7.3. Dư nợ tập trung ở hai mục đích vay

New car và Domestic appliances chiếm 43,20% tổng mức phơi nhiễm.

**Hàm ý:** Có thể ưu tiên hai phân khúc này trong hoạt động giám sát tập trung và phân tích kịch bản rủi ro.

### 7.4. Tổn thất kỳ vọng tập trung ở một số phân khúc khách hàng

Phân khúc kết hợp lịch sử tín dụng và mức tiết kiệm đứng đầu có tổn thất kỳ vọng 188.614 đơn vị báo cáo.

**Hàm ý:** Phân tích tổn thất theo phân khúc giúp xác định nơi rủi ro đang tích tụ về mặt giá trị, từ đó ưu tiên hoạt động rà soát.

### 7.5. Mô hình thể hiện khả năng phân hạng rủi ro trong mẫu

Nhóm điểm thấp nhất có tỷ lệ nợ xấu 74%, trong khi nhóm điểm cao nhất có tỷ lệ 2%.

**Hàm ý:** Mô hình thể hiện khả năng xếp hạng rủi ro đáng chú ý trong bộ dữ liệu này. Tuy nhiên, cần đánh giá trên tập dữ liệu độc lập trước khi đưa ra kết luận về hiệu quả mô hình.

---

## 8. Giả định, hạn chế và hướng phát triển

Một báo cáo phân tích rủi ro tốt cần trình bày không chỉ kết quả mà còn cả những điều kết quả chưa thể chứng minh.

### 8.1. Tổng hợp giả định và hạn chế

| Nội dung | Cách xử lý hiện tại | Hạn chế |
|---|---|---|
| Dữ liệu | German Credit, 1.000 quan sát | Quy mô nhỏ, mang tính học tập, không đại diện cho danh mục ngân hàng thực tế |
| Định nghĩa nợ xấu | Đảo mã biến Good/Bad ban đầu | Không nhất thiết tương đương định nghĩa vỡ nợ chính thức |
| Ngày giải ngân | Gán quý ngẫu nhiên | Không thể kết luận về lịch sử giải ngân thực tế |
| Mức phơi nhiễm | Dùng số tiền vay ban đầu làm đại diện | Không phải dư nợ hiện tại hoặc EAD đã xác minh |
| Đơn vị tiền tệ | Trường kết quả mang tên EUR | Chưa xác minh đơn vị tiền tệ gốc và không thực hiện quy đổi |
| LGD | Giả định cố định 45% | Không phản ánh tài sản bảo đảm, thu hồi nợ, chi phí xử lý và thời gian thu hồi |
| Nhóm điểm | Chia khoảng điểm thủ công | Chưa được tối ưu hoặc xác nhận là ngưỡng vận hành |
| Vintage | So sánh tỷ lệ nợ xấu theo quý mô phỏng | Không kiểm soát thời gian tồn tại của khoản vay |
| Đánh giá mô hình | Phân tích decile trên toàn bộ dữ liệu | Kết quả có thể lạc quan hơn hiệu quả trên dữ liệu độc lập |
| Hiệu chỉnh PD | So sánh PD bình quân và tỷ lệ nợ xấu quan sát | Cần tập dữ liệu độc lập và đánh giá bất định |
| Ngưỡng tập trung | Giả định 20% | Không phải giới hạn pháp lý hoặc giới hạn chung của mọi ngân hàng |
| Lọc phân khúc | Tối thiểu 20 quan sát | Là ngưỡng minh họa, chưa được xác định bằng phương pháp thống kê |

### 8.2. Hướng phát triển

**1. Sử dụng ngày giải ngân và dữ liệu hiệu quả tín dụng thực tế**

Một bộ dữ liệu Vintage phù hợp cần có ngày giải ngân, ngày quan sát, số tháng kể từ giải ngân (MOB) và thời điểm phát sinh vỡ nợ. Nhờ đó, có thể so sánh các nhóm tại cùng thời gian trưởng thành.

**2. Sử dụng thước đo phơi nhiễm phù hợp hơn**

Thay số tiền vay ban đầu bằng dư nợ gốc còn lại hoặc EAD tại thời điểm phù hợp. Cần xác định rõ phân tích đang sử dụng dư nợ hiện tại, dư nợ ban đầu hay EAD tại thời điểm vỡ nợ.

**3. Ước lượng hoặc có cơ sở cho LGD**

Bổ sung dữ liệu thu hồi nợ, tài sản bảo đảm và chi phí xử lý để ước lượng LGD. Nếu chưa có dữ liệu, cần ghi rõ đây là giả định kịch bản.

**4. Xác định ngưỡng nhóm rủi ro có cơ sở**

Sử dụng lịch sử nợ xấu, khẩu vị rủi ro, hiệu quả kinh doanh và kết quả thẩm định mô hình để xác định ngưỡng điểm vận hành.

**5. Bổ sung đánh giá mô hình độc lập**

Thực hiện phân tích decile trên tập kiểm tra hoặc tập ngoài thời gian; bổ sung ROC-AUC, Gini, KS, hiệu chỉnh PD và kiểm tra độ ổn định.

**6. Mở rộng phân tích tập trung**

Phân tích theo ngành nghề, địa lý, sản phẩm, chi nhánh và các chiều dữ liệu phù hợp khác.

**7. Bổ sung theo dõi dịch chuyển rủi ro và tình trạng quá hạn**

Nếu có dữ liệu theo dõi cùng một khoản vay qua nhiều thời điểm, có thể xây dựng ma trận dịch chuyển điểm tín dụng (score migration matrix), phân tích tỷ lệ chuyển nhóm quá hạn (roll rate) và đường cong Vintage.

**8. Tăng cường kiểm soát chất lượng dữ liệu**

Bổ sung kiểm tra mã khoản vay trùng lặp, dữ liệu thiếu, PD ngoài khoảng hợp lệ, dư nợ âm, mã hóa trạng thái nợ xấu không nhất quán và đối chiếu tổng số liệu giữa cấp khoản vay với cấp danh mục.

---

## 9. Kiến thức và kỹ năng thể hiện qua dự án

Dự án thể hiện khả năng kết nối kiến thức quản trị rủi ro tín dụng với kỹ năng xử lý dữ liệu và truy vấn cơ sở dữ liệu.

### 9.1. Python và xử lý dữ liệu

- Đọc, biến đổi và xử lý dữ liệu có cấu trúc bằng Pandas.
- Xây dựng mã định danh và trường thời gian mô phỏng.
- Sử dụng giá trị `random_state` cố định để tăng khả năng tái lập kết quả.
- Chuẩn bị biến đầu vào và tạo PD dự báo ở cấp độ khách hàng.
- Chuyển đổi PD thành điểm tín dụng bằng công thức log-odds.

### 9.2. Kiến thức rủi ro tín dụng

- Hiểu mối quan hệ giữa PD, EAD, LGD và tổn thất kỳ vọng.
- Hiểu ý nghĩa WOE và IV trong xây dựng scorecard.
- Phân nhóm khách hàng theo điểm tín dụng và mức độ rủi ro.
- Phân biệt PD dự báo với tỷ lệ nợ xấu quan sát.
- Hiểu rủi ro tập trung và hoạt động giám sát danh mục.
- Phân biệt khả năng xếp hạng rủi ro với khả năng hiệu chỉnh xác suất.

### 9.3. Kỹ năng SQL

- Truy vấn và lọc dữ liệu bằng `SELECT`, `CASE`.
- Tổng hợp dữ liệu bằng `GROUP BY` và các hàm tổng hợp.
- Sử dụng Common Table Expression (CTE).
- Lọc kết quả tổng hợp bằng `HAVING`.
- Sử dụng hàm cửa sổ như `LAG()`, `NTILE()` và `RANK()`.
- Tính tổng lũy kế và tỷ trọng trong danh mục.
- Xếp hạng phân khúc và trích xuất nhóm có giá trị cao nhất.
- Tạo và sử dụng chỉ mục trong SQLite.
- Kết nối kết quả truy vấn với câu hỏi nghiệp vụ.

### 9.4. Tư duy phân tích và nghiệp vụ

- Chuyển câu hỏi quản trị rủi ro thành các chỉ số có thể đo lường.
- Diễn giải kết quả thay vì chỉ trình bày con số.
- Nhận diện giả định và giới hạn của dữ liệu.
- Phân biệt rủi ro tập trung về dư nợ với cường độ rủi ro của phân khúc.
- Liên hệ kết quả phân tích với các hành động quản trị tiềm năng.
- Trình bày kết quả kỹ thuật theo ngôn ngữ nghiệp vụ.

---

## 10. Kết luận

Dự án minh họa quy trình chuyển đổi kết quả chấm điểm tín dụng ở cấp độ khách hàng thành thông tin quản trị rủi ro ở cấp độ danh mục.

Thông qua việc kết hợp Python để ước tính PD với SQL để phân tích danh mục, dự án triển khai sáu nội dung: phân bổ rủi ro theo nhóm điểm, so sánh các nhóm thời điểm giải ngân, theo dõi biến động điểm, phân tích tập trung, phân tích tổn thất kỳ vọng theo phân khúc và đánh giá khả năng phân hạng rủi ro của scorecard.

Giá trị chính của dự án không chỉ nằm ở việc tính toán các chỉ số danh mục, mà còn ở khả năng kết nối những chỉ số đó với câu hỏi quản trị rủi ro và giải thích cách ngân hàng có thể sử dụng kết quả.

Dự án sử dụng bộ dữ liệu công khai quy mô nhỏ và có bổ sung một số trường mô phỏng. Vì vậy, kết quả chỉ có ý nghĩa minh họa phương pháp phân tích, không phải bằng chứng về hiệu quả của một danh mục cho vay thực tế hoặc một mô hình tín dụng đã sẵn sàng triển khai trong ngân hàng.

---

## 11. Hướng dẫn tái lập kết quả

### Thư viện cần thiết

```bash
pip install pandas numpy scikit-learn jupyter
```

SQLite có sẵn thông qua thư viện `sqlite3` của Python nên không cần cài đặt riêng trong môi trường Python thông thường.

### Dữ liệu đầu vào

Đặt tệp `german_credit.csv` trong thư mục làm việc mà notebook sử dụng.

### Các bước chạy

1. Mở notebook Portfolio Analysis bằng Jupyter Notebook, JupyterLab hoặc VS Code.
2. Kiểm tra tệp dữ liệu CSV đã nằm đúng thư mục làm việc.
3. Chạy lần lượt các ô lệnh trong notebook.
4. Notebook sẽ xây dựng bảng danh mục và tạo cơ sở dữ liệu `loan_portfolio.db`.
5. Các truy vấn SQL có thể được thực thi trong notebook.

### Kết quả đầu ra

Tệp cơ sở dữ liệu chính:

```text
loan_portfolio.db
```

Tệp chứa bảng `loan_book` và có thể được mở bằng các công cụ hỗ trợ SQLite.

---

## 12. Liên kết dự án

- **Kho mã nguồn:** https://github.com/duongminh975/A-score-model
- **Notebook Portfolio Analysis:** https://github.com/duongminh975/A-score-model/blob/main/portfolio%20analysis.ipynb
