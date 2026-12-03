# TÀI LIỆU CHUYÊN MÔN
# XÂY DỰNG MÔ HÌNH CHẤM ĐIỂM TÍN DỤNG HỒ SƠ VAY (APPLICATION SCORECARD)

**Dự án:** PD Estimation & Credit Scorecard Development  
**Phương pháp:** Weight of Evidence (WoE) + Logistic Regression  
**Dữ liệu:** Statlog (German Credit Data)  
**Công cụ:** Python, Pandas, NumPy, Scikit-learn, Matplotlib  
**Loại mô hình:** Application Credit Scoring Model

---

# 1. TỔNG QUAN DỰ ÁN (EXECUTIVE SUMMARY)

## 1.1. Bối cảnh nghiệp vụ

Trong hoạt động cho vay, ngân hàng phải đối mặt với rủi ro khách hàng không thực hiện đầy đủ nghĩa vụ trả nợ theo hợp đồng tín dụng.

Trước khi phê duyệt một khoản vay, ngân hàng cần đánh giá khả năng trả nợ của người vay nhằm hạn chế tổn thất tín dụng, đồng thời đảm bảo hoạt động kinh doanh có lợi nhuận.

Một trong những công cụ được sử dụng phổ biến để giải quyết vấn đề này là **Credit Scoring Model (Mô hình chấm điểm tín dụng)**.

Mô hình sử dụng thông tin của khách hàng để:
- Ước tính xác suất vỡ nợ (Probability of Default – PD).
- Xếp hạng khách hàng theo mức độ rủi ro tín dụng.
- Hỗ trợ xây dựng chính sách phê duyệt khoản vay.
- Phân tích rủi ro và tổn thất kỳ vọng của danh mục tín dụng.

## 1.2. Mục tiêu dự án

Dự án xây dựng một Application Scorecard theo phương pháp truyền thống, sử dụng WoE và Logistic Regression để ước tính PD và chuyển đổi kết quả thành điểm tín dụng.

Quy trình bao gồm:

1. Phân tích dữ liệu và xác định biến mục tiêu.
2. Phân nhóm biến (Binning).
3. Chuyển đổi biến bằng Weight of Evidence (WoE).
4. Đánh giá sức mạnh dự báo của biến bằng Information Value (IV).
5. Lựa chọn biến và xây dựng Logistic Regression.
6. Chuyển đổi kết quả mô hình thành Credit Scorecard bằng PDO.
7. Đánh giá khả năng phân biệt và độ hiệu chuẩn của mô hình.
8. Phân hạng rủi ro và phân tích ngưỡng phê duyệt.
9. Ước tính Expected Loss và kiểm tra độ ổn định bằng PSI.

Điểm trọng tâm của dự án không chỉ là xây dựng một mô hình phân loại Good/Bad, mà còn chuyển đổi kết quả thống kê thành thông tin có thể sử dụng trong quản trị rủi ro tín dụng.

---

# 2. HIỂU BÀI TOÁN NGHIỆP VỤ (BUSINESS UNDERSTANDING)

## 2.1. Tại sao ngân hàng cần Application Scorecard?

Giả sử ngân hàng nhận được 10.000 hồ sơ vay trong một tháng.

Nếu chỉ dựa vào đánh giá thủ công, ngân hàng sẽ gặp một số vấn đề:

- Khó đảm bảo tính nhất quán giữa các chuyên viên tín dụng.
- Khó xử lý số lượng lớn hồ sơ.
- Khó định lượng chính xác mức độ rủi ro của từng khách hàng.
- Khó xây dựng chính sách phê duyệt dựa trên khẩu vị rủi ro.

Application Scorecard giải quyết những vấn đề này bằng cách chuyển đổi thông tin của khách hàng thành một hệ thống điểm số có quy tắc rõ ràng.

Mỗi khách hàng được chấm điểm dựa trên các đặc điểm như:
- Tình trạng tài khoản ngân hàng.
- Lịch sử tín dụng.
- Thu nhập và tiết kiệm.
- Thời hạn và số tiền vay.
- Nghề nghiệp và thời gian làm việc.
- Tài sản và tình trạng nhà ở.

Khách hàng có điểm cao được đánh giá là có mức độ rủi ro thấp hơn, trong khi khách hàng có điểm thấp được đánh giá là có mức độ rủi ro cao hơn.

## 2.2. PD là gì và tại sao cần ước tính PD?

Probability of Default (PD) là xác suất một khách hàng không thực hiện được nghĩa vụ trả nợ theo định nghĩa vỡ nợ đã được thiết lập trong một khoảng thời gian xác định.

Ví dụ:

Nếu một khách hàng có PD = 10%, điều đó có nghĩa là mô hình ước tính xác suất khách hàng đó rơi vào trạng thái vỡ nợ trong kỳ hạn dự báo là 10%.

PD có thể được sử dụng để:

1. Xếp hạng khách hàng theo mức độ rủi ro.
2. Phân tích rủi ro của danh mục cho vay.
3. Ước tính Expected Credit Loss (ECL) khi kết hợp với LGD và EAD.
4. Hỗ trợ xây dựng chính sách tín dụng.
5. Làm đầu vào cho các hệ thống quản trị rủi ro.

Lưu ý: PD trong dự án là xác suất dự báo từ mô hình trên bộ dữ liệu giáo dục, không phải PD đã được hiệu chuẩn cho một danh mục tín dụng thực tế.

## 2.3. Phân biệt Application Scorecard và Behavioral Scorecard

| Tiêu chí | Application Scorecard | Behavioral Scorecard |
|---|---|---|
| Đối tượng | Khách hàng đăng ký vay | Khách hàng đang có khoản vay |
| Thời điểm | Trước khi giải ngân | Trong quá trình vay |
| Dữ liệu | Hồ sơ đăng ký, thông tin tài chính | Lịch sử thanh toán, giao dịch |
| Mục đích | Đánh giá rủi ro ban đầu | Theo dõi hành vi tín dụng |

Dự án này tập trung vào Application Scorecard.

---

# 3. TÌM HIỂU VÀ CHUẨN BỊ DỮ LIỆU

## 3.1. Tổng quan dữ liệu

Dự án sử dụng Statlog (German Credit Data).

| Chỉ tiêu | Giá trị |
|---|---:|
| Tổng số quan sát | 1.000 |
| Số biến đầu vào | 20 |
| Biến mục tiêu ban đầu | 1 |
| Tổng số cột | 21 |
| Khách hàng Good | 700 |
| Khách hàng Bad | 300 |
| Bad Rate | 30% |
| Giá trị thiếu | Không có |

Dữ liệu chứa thông tin về đặc điểm nhân khẩu học, tài chính, lịch sử tín dụng và khoản vay của khách hàng.

## 3.2. Phân nhóm biến theo ý nghĩa nghiệp vụ

| Nhóm | Các biến |
|---|---|
| Tình trạng tài chính | `status`, `savings` |
| Lịch sử tín dụng và nghĩa vụ hiện tại | `credit_history`, `number_credits`, `other_installment_plans`, `other_debtors`, `installment_rate` |
| Đặc điểm khoản vay | `duration`, `amount`, `purpose` |
| Nhân khẩu học và nghề nghiệp | `age`, `personal_status_sex`, `employment_duration`, `job`, `people_liable`, `telephone`, `foreign_worker` |
| Nhà ở và tài sản | `housing`, `present_residence`, `property` |

**Tại sao cần phân nhóm biến?**

Trong mô hình Credit Risk, một biến có ý nghĩa thống kê không nhất thiết có ý nghĩa nghiệp vụ rõ ràng.

Việc phân nhóm giúp người xây dựng mô hình hiểu được những yếu tố nào đang phản ánh khả năng tài chính, lịch sử trả nợ hoặc đặc điểm khoản vay.

**Ngân hàng sử dụng kết quả như thế nào?**

Việc phân nhóm giúp đội ngũ Credit Risk giải thích các yếu tố ảnh hưởng đến rủi ro, đồng thời hỗ trợ đánh giá tính hợp lý của biến trước khi đưa vào mô hình chính thức.

## 3.3. Xác định biến mục tiêu (Target Definition)

Trong dữ liệu gốc:

- `credit_risk = 1`: Khách hàng Good.
- `credit_risk = 0`: Khách hàng Bad.

Để mô hình trực tiếp ước tính xác suất vỡ nợ, biến mục tiêu được chuyển đổi:

`default = 1 - credit_risk`

Kết quả:

- `default = 1`: Bad / Default.
- `default = 0`: Good / Non-default.

### Tại sao cần chuyển đổi biến mục tiêu?

Logistic Regression trong dự án được thiết kế để ước tính xác suất xảy ra sự kiện có giá trị bằng 1.

Do mục tiêu cần dự báo là vỡ nợ, việc đặt Default = 1 giúp hệ số mô hình, xác suất dự báo và các chỉ số đánh giá được diễn giải trực tiếp theo rủi ro vỡ nợ.

### Kết quả cho biết điều gì?

| Nhóm | Số lượng | Tỷ trọng |
|---|---:|---:|
| Good | 700 | 70% |
| Bad | 300 | 30% |

Bad Rate toàn bộ dữ liệu là 30%.

### Ý nghĩa đối với ngân hàng

Việc xác định chính xác Good/Bad là nền tảng của toàn bộ quá trình xây dựng scorecard.

Nếu định nghĩa Default không phù hợp với chính sách tín dụng hoặc khoảng thời gian quan sát, mô hình có thể dự báo một loại rủi ro khác với rủi ro ngân hàng thực sự muốn kiểm soát.

Trong thực tế, ngân hàng phải thiết lập định nghĩa Default dựa trên chính sách nội bộ và các yêu cầu pháp lý, thay vì tùy ý sử dụng nhãn trong dữ liệu.

---

# 4. PHÂN CHIA DỮ LIỆU (TRAIN-TEST SPLIT)

## 4.1. Phương pháp thực hiện

Dữ liệu được chia thành hai tập:

- Training Set: 70%.
- Testing Set: 30%.

Sử dụng `train_test_split` với:

- `test_size = 0.30`
- `random_state = 42`
- `stratify = default`

Kết quả:

| Tập dữ liệu | Số quan sát | Bad Rate |
|---|---:|---:|
| Training | 700 | 30% |
| Testing | 300 | 30% |

## 4.2. Tại sao cần chia dữ liệu?

Nếu xây dựng và đánh giá mô hình trên cùng một tập dữ liệu, kết quả có thể phản ánh khả năng ghi nhớ dữ liệu thay vì khả năng dự báo trên những khách hàng chưa từng xuất hiện.

Việc chia Training và Testing giúp đánh giá mức độ tổng quát hóa của mô hình.

### Stratified Sampling hoạt động như thế nào?

Stratified Sampling chia dữ liệu sao cho tỷ lệ các nhóm mục tiêu được duy trì tương đối đồng đều giữa các tập.

Ví dụ:

Nếu toàn bộ dữ liệu có 30% Bad, việc chia stratified giúp Training và Testing đều duy trì tỷ lệ Bad xấp xỉ 30%.

Điều này đặc biệt quan trọng khi dữ liệu có tỷ lệ Good/Bad không cân bằng.

## 4.3. Kết quả cho biết điều gì?

Cả hai tập đều có Bad Rate bằng 30%, đảm bảo việc so sánh kết quả đánh giá không bị ảnh hưởng đáng kể bởi sự khác biệt về tỷ trọng lớp mục tiêu.

## 4.4. Ngân hàng sử dụng kết quả như thế nào?

Ngân hàng cần đánh giá mô hình trên dữ liệu không được sử dụng trong quá trình phát triển để có cơ sở xem xét khả năng áp dụng thực tế.

Tuy nhiên, random train-test split chưa đủ để chứng minh mô hình hoạt động ổn định trong tương lai. Đối với mô hình triển khai thực tế, cần bổ sung Out-of-Time Validation.

---

# 5. PHÂN NHÓM BIẾN (BINNING)

## 5.1. Binning là gì?

Binning là quá trình chia các giá trị của một biến thành những nhóm riêng biệt.

Ví dụ, biến `age` có thể được phân thành:

- Nhóm dưới 25 tuổi.
- Nhóm 25–35 tuổi.
- Nhóm 35–45 tuổi.
- Nhóm 45–55 tuổi.
- Nhóm trên 55 tuổi.

Thay vì sử dụng từng giá trị tuổi riêng lẻ, mô hình sử dụng thông tin của nhóm tuổi.

## 5.2. Tại sao cần Binning?

Trong dữ liệu tín dụng, mối quan hệ giữa một đặc điểm khách hàng và xác suất vỡ nợ thường không tuyến tính.

Ví dụ, rủi ro của khách hàng có tuổi 20 và 21 có thể tương đối giống nhau. Việc xem từng tuổi là một giá trị riêng biệt có thể làm mô hình phức tạp và khó diễn giải.

Binning giúp:

1. Giảm độ phức tạp của dữ liệu.
2. Xử lý mối quan hệ phi tuyến.
3. Giảm ảnh hưởng của các giá trị riêng lẻ.
4. Tạo ra các nhóm khách hàng có đặc điểm rủi ro tương đồng.
5. Tạo tiền đề cho WoE transformation.

## 5.3. Phương pháp được sử dụng

Dự án áp dụng Quantile Binning đối với các biến có nhiều hơn 5 giá trị khác nhau.

Cụ thể:

- `duration`
- `amount`
- `age`

Các biến này được chia thành 5 nhóm dựa trên phân vị.

Các biến còn lại được giữ theo từng giá trị riêng biệt.

### Quantile Binning hoạt động như thế nào?

Phương pháp phân chia dữ liệu dựa trên phân vị của phân phối.

Ví dụ, nếu chia thành 5 nhóm, mỗi nhóm sẽ có số lượng quan sát tương đối gần nhau, trong điều kiện các giá trị không trùng lặp quá nhiều.

Khác với Equal Width Binning, Quantile Binning không chia theo độ rộng khoảng giá trị mà chia theo số lượng quan sát.

## 5.4. Kiểm soát Data Leakage

Các điểm cắt được tính trên Training Set và sau đó áp dụng nguyên trạng cho Testing Set.

**Tại sao?**

Nếu sử dụng toàn bộ dữ liệu để xác định các điểm cắt, thông tin từ Testing Set có thể tác động đến quá trình xây dựng mô hình.

Điều này khiến việc đánh giá mô hình không còn hoàn toàn độc lập.

## 5.5. Kết quả và ý nghĩa nghiệp vụ

Sau khi phân nhóm, mỗi biến được chia thành các nhóm có thể phân tích riêng biệt về tỷ trọng Good và Bad.

Ví dụ, ngân hàng có thể nhận diện một số nhóm khách hàng có tỷ lệ vỡ nợ cao hơn đáng kể so với những nhóm khác.

Thông tin này giúp ngân hàng:
- Xây dựng các phân khúc rủi ro.
- Hiểu mối quan hệ giữa đặc điểm khách hàng và khả năng trả nợ.
- Xác định các nhóm cần đánh giá kỹ hơn trong quá trình thẩm định.

Lưu ý: Quantile Binning là phương pháp phân nhóm ban đầu. Nó chưa đảm bảo các nhóm có quan hệ rủi ro đơn điệu (Monotonicity).

---

# 6. WEIGHT OF EVIDENCE (WoE)

## 6.1. WoE là gì?

Weight of Evidence là phương pháp chuyển đổi các nhóm dữ liệu thành giá trị số dựa trên phân phối Good và Bad.

WoE thể hiện mức độ một nhóm khách hàng có xu hướng thuộc nhóm Good hay Bad so với toàn bộ dân số trong mẫu phát triển.

Công thức:

`WoE_i = ln(%Good_i / %Bad_i)`

Trong đó:

- `%Good_i`: Tỷ lệ tổng số khách hàng Good nằm trong nhóm i.
- `%Bad_i`: Tỷ lệ tổng số khách hàng Bad nằm trong nhóm i.

## 6.2. Tại sao cần WoE?

Sau khi Binning, dữ liệu vẫn tồn tại dưới dạng các nhóm phân loại.

Logistic Regression cần đầu vào dạng số.

Có thể sử dụng One-Hot Encoding hoặc Label Encoding, nhưng hai phương pháp này không trực tiếp thể hiện mối quan hệ giữa từng nhóm với rủi ro tín dụng.

WoE giải quyết vấn đề bằng cách chuyển đổi mỗi nhóm thành một giá trị phản ánh tương quan giữa Good và Bad.

Ngoài ra, WoE giúp:
- Chuẩn hóa cách biểu diễn các biến phân loại.
- Hỗ trợ xây dựng mối quan hệ tuyến tính trên thang log-odds.
- Tăng khả năng diễn giải mô hình.
- Hỗ trợ xây dựng scorecard.

## 6.3. Cơ chế hoạt động

Giả sử một biến có ba nhóm:

| Nhóm | Good | Bad |
|---|---:|---:|
| A | 100 | 20 |
| B | 100 | 50 |
| C | 100 | 100 |

Tổng Good = 300.

Tổng Bad = 170.

Ta có:

**Nhóm A:**

`WoE_A = ln((100/300)/(20/170))`

`WoE_A ≈ 0,929`

**Nhóm B:**

`WoE_B = ln((100/300)/(50/170))`

`WoE_B ≈ 0,531`

**Nhóm C:**

`WoE_C = ln((100/300)/(100/170))`

`WoE_C ≈ -0,560`

## 6.4. Diễn giải kết quả

| WoE | Ý nghĩa |
|---|---|
| WoE dương | Nhóm có tỷ trọng Good tương đối cao |
| WoE âm | Nhóm có tỷ trọng Bad tương đối cao |
| WoE gần 0 | Phân phối Good/Bad tương đối giống toàn bộ mẫu |

Trong ví dụ:

- Nhóm A có WoE cao nhất, thể hiện mức độ rủi ro tương đối thấp.
- Nhóm C có WoE âm, thể hiện mức độ rủi ro tương đối cao.

WoE không trực tiếp biểu thị PD. Nó phản ánh tỷ lệ phân phối Good/Bad tương đối của từng nhóm.

## 6.5. Xử lý nhóm không có Good hoặc Bad

Nếu một nhóm không có quan sát Good hoặc Bad, phép tính logarithm có thể không xác định.

Dự án sử dụng hiệu chỉnh 0,5 vào số lượng Good và Bad của từng nhóm nhằm tránh trường hợp chia cho 0 hoặc lấy logarithm của 0.

## 6.6. Ngân hàng sử dụng WoE như thế nào?

WoE giúp ngân hàng hiểu được mức độ rủi ro tương đối của từng nhóm khách hàng.

Ví dụ:

Nếu nhóm khách hàng có tình trạng tài khoản ngân hàng nhất định có WoE âm đáng kể, nhóm này có thể được xem xét là phân khúc rủi ro cao.

Khi kết hợp với Logistic Regression, WoE trở thành đầu vào để lượng hóa tác động của từng đặc điểm khách hàng lên xác suất vỡ nợ.

---

# 7. INFORMATION VALUE (IV)

## 7.1. IV là gì?

Information Value đo lường khả năng phân biệt giữa nhóm khách hàng Good và Bad của một biến.

Công thức:

`IV = Σ (%Good_i - %Bad_i) × WoE_i`

Trong đó, tổng được tính trên tất cả các nhóm của biến.

## 7.2. Tại sao cần IV?

Sau quá trình Binning và WoE, chúng ta cần đánh giá biến nào chứa nhiều thông tin hữu ích cho việc phân biệt Good và Bad.

Không phải biến nào trong dữ liệu cũng có giá trị dự báo.

Ví dụ:

- Tình trạng tài khoản có thể liên quan đáng kể đến khả năng trả nợ.
- Số người phụ thuộc có thể không cung cấp nhiều thông tin phân biệt trong một bộ dữ liệu cụ thể.

IV giúp sàng lọc ban đầu những biến có khả năng phân biệt tốt hơn.

## 7.3. Cơ chế hoạt động

IV tổng hợp sự khác biệt về phân phối Good và Bad trên tất cả các nhóm của một biến.

Nếu phân phối Good và Bad giữa các nhóm khác nhau đáng kể, biến đó thường có IV cao.

Nếu phân phối Good và Bad gần giống nhau, IV thường thấp.

## 7.4. Ngưỡng diễn giải

| IV | Khả năng phân biệt |
|---|---|
| Dưới 0,02 | Rất thấp |
| 0,02–0,10 | Yếu |
| 0,10–0,30 | Trung bình |
| 0,30–0,50 | Mạnh |
| Trên 0,50 | Bất thường mạnh, cần kiểm tra |

Đây là các ngưỡng tham khảo phổ biến trong thực hành scorecard, không phải tiêu chuẩn bắt buộc áp dụng cho mọi mô hình.

## 7.5. Kết quả dự án

Một số biến có IV cao:

| Biến | IV | Đánh giá |
|---|---:|---|
| status | 0,6300 | Bất thường mạnh |
| credit_history | 0,2520 | Trung bình |
| savings | 0,2213 | Trung bình |
| duration | 0,1838 | Trung bình |
| property | 0,1386 | Trung bình |
| employment_duration | 0,1385 | Trung bình |
| purpose | 0,1290 | Trung bình |

Biến `status` có IV = 0,6300, cao hơn đáng kể so với những biến còn lại.

Điều này cho thấy tình trạng tài khoản vãng lai có khả năng phân biệt Good/Bad rất mạnh trong bộ dữ liệu này.

Tuy nhiên, IV quá cao cũng là dấu hiệu cần điều tra. Cần kiểm tra cách mã hóa, nguồn dữ liệu, khả năng leakage và tính ổn định của mối quan hệ trước khi sử dụng trong mô hình thực tế.

## 7.6. Lựa chọn biến

Dự án giữ lại các biến có:

`IV >= 0.02`

Kết quả:

- Giữ lại 16 biến.
- Loại bỏ 4 biến:
  - `number_credits`
  - `telephone`
  - `present_residence`
  - `people_liable`

## 7.7. Ý nghĩa đối với ngân hàng

IV giúp đội ngũ phát triển mô hình ưu tiên các biến có thông tin dự báo hữu ích, giảm bớt những biến ít đóng góp.

Tuy nhiên, ngân hàng không nên lựa chọn biến chỉ dựa trên IV.

Cần kết hợp:
- Kiểm tra đa cộng tuyến.
- Kiểm tra tính hợp lý về nghiệp vụ.
- Đánh giá dấu và độ lớn của hệ số.
- Kiểm tra độ ổn định của biến theo thời gian.
- Đánh giá yêu cầu pháp lý và công bằng tín dụng.

---

# 8. LOGISTIC REGRESSION – XÂY DỰNG MÔ HÌNH PD

## 8.1. Tại sao lựa chọn Logistic Regression?

Trong Credit Risk Modeling, mục tiêu là ước tính xác suất một khách hàng rơi vào trạng thái Default.

Biến mục tiêu chỉ có hai trạng thái:

- Default = 1.
- Non-default = 0.

Logistic Regression phù hợp với bài toán này vì mô hình ước tính xác suất trong khoảng từ 0 đến 1.

Ngoài khả năng dự báo, Logistic Regression có ưu điểm quan trọng là khả năng diễn giải.

Đây là lý do mô hình thường được sử dụng trong các hệ thống Application Scorecard truyền thống.

## 8.2. Cơ chế hoạt động

Logistic Regression xây dựng mối quan hệ giữa các biến đầu vào và xác suất xảy ra sự kiện Default.

Công thức:

`ln(PD / (1-PD)) = β0 + β1X1 + ... + βnXn`

Trong đó:

- PD: Xác suất vỡ nợ.
- β0: Intercept.
- βi: Hệ số hồi quy.
- Xi: Giá trị WoE của biến thứ i.

Vế trái được gọi là Log-Odds.

Từ phương trình trên, mô hình chuyển đổi Log-Odds thành PD:

`PD = 1 / (1 + exp(-Z))`

Với:

`Z = β0 + β1X1 + ... + βnXn`

## 8.3. Tại sao sử dụng WoE làm đầu vào?

WoE đã chuyển các nhóm dữ liệu thành những giá trị phản ánh phân phối Good/Bad.

Khi đưa WoE vào Logistic Regression, mô hình có thể ước lượng mối quan hệ giữa đặc điểm khách hàng và Log-Odds của Default.

Điều này tạo ra một mô hình có khả năng diễn giải theo từng nhóm khách hàng và dễ chuyển đổi thành điểm scorecard.

## 8.4. Cấu hình mô hình

| Tham số | Giá trị |
|---|---|
| Algorithm | Logistic Regression |
| Input | 16 biến WoE |
| C | 1.0 |
| Regularization | L2 |
| Max iterations | 1.000 |

Mô hình được huấn luyện trên Training Set và sau đó dự báo PD cho cả Training Set và Testing Set.

## 8.5. Regularization là gì và tại sao cần sử dụng?

Regularization là kỹ thuật bổ sung một thành phần phạt vào hàm mục tiêu của mô hình nhằm hạn chế hệ số hồi quy tăng quá lớn.

Dự án sử dụng L2 Regularization.

Về nguyên tắc, L2 thêm thành phần phạt liên quan đến tổng bình phương các hệ số vào hàm mất mát.

Điều này giúp hạn chế mô hình phụ thuộc quá mức vào một số biến và hỗ trợ kiểm soát hiện tượng overfitting.

Trong Scikit-learn, tham số C là nghịch đảo của cường độ regularization:

- C nhỏ: Regularization mạnh hơn.
- C lớn: Regularization yếu hơn.

## 8.6. Diễn giải hệ số hồi quy

Với quy ước WoE = ln(%Good / %Bad) và Default = 1, hệ số âm thường phù hợp với kỳ vọng:

WoE tăng → Log-Odds Default giảm → PD giảm.

Trong dự án:

- 15/16 biến có hệ số âm.
- Biến `job` có hệ số dương (+0,4536), ngược chiều với kỳ vọng chung.

Đây là một dấu hiệu cần điều tra thêm.

Các nguyên nhân có thể bao gồm:
- Quan hệ giữa các biến đầu vào.
- Đa cộng tuyến.
- Cách phân nhóm biến.
- Cấu trúc mẫu dữ liệu.
- Ảnh hưởng của regularization.

## 8.7. Ngân hàng sử dụng kết quả như thế nào?

PD là đầu ra quan trọng của mô hình.

Ngân hàng có thể sử dụng PD để:

- Xếp hạng khách hàng theo rủi ro.
- Xây dựng Risk Grade.
- Phân tích tổn thất kỳ vọng.
- Hỗ trợ xây dựng chính sách phê duyệt.
- Làm đầu vào cho các hệ thống quản trị rủi ro tín dụng.

Tuy nhiên, PD chỉ là một thành phần của đánh giá tín dụng. Quyết định cấp tín dụng thực tế còn phụ thuộc vào các điều kiện chính sách, khả năng chi trả, hạn mức và khẩu vị rủi ro của ngân hàng.

---

# 9. XÂY DỰNG CREDIT SCORECARD – PDO

## 9.1. Tại sao cần chuyển PD thành Score?

PD là một xác suất có giá trị từ 0 đến 1.

Mặc dù PD phù hợp cho việc đo lường rủi ro, trong hoạt động tín dụng, một hệ thống điểm số thường dễ sử dụng hơn khi cần:

- Xếp hạng khách hàng.
- Thiết lập ngưỡng phê duyệt.
- So sánh mức độ rủi ro.
- Trình bày kết quả cho các bộ phận nghiệp vụ.

Credit Scorecard chuyển đổi kết quả Logistic Regression thành một thang điểm dễ diễn giải.

## 9.2. Mối quan hệ giữa Odds và Score

Vì:

`Odds (Good:Bad) = (1-PD)/PD`

Khi PD giảm, Odds Good:Bad tăng.

Scorecard được xây dựng theo nguyên tắc:

**Điểm càng cao → Odds Good:Bad càng cao → PD càng thấp.**

## 9.3. Points to Double the Odds (PDO)

PDO là số điểm cần tăng để Odds Good:Bad tăng gấp đôi.

Dự án sử dụng:

| Tham số | Giá trị |
|---|---:|
| PDO | 20 |
| Base Score | 600 |
| Base Good:Bad Odds | 50:1 |

Công thức:

`Factor = PDO / ln(2)`

`Offset = Base Score - Factor × ln(Base Odds)`

Với các tham số trên:

- Factor ≈ 28,8539.
- Offset ≈ 487,1229.

## 9.4. Tại sao sử dụng PDO?

PDO cho phép ngân hàng thiết lập một thang điểm có ý nghĩa trực quan.

Ví dụ:

Nếu PDO = 20, khi điểm số tăng thêm 20 điểm, Odds Good:Bad tăng gấp đôi.

Ngược lại, khi điểm giảm 20 điểm, Odds Good:Bad giảm một nửa.

Điều này giúp người sử dụng scorecard hiểu được ý nghĩa của sự thay đổi điểm số.

## 9.5. Tính điểm từng biến

Với n là số biến được chọn, điểm đóng góp của mỗi nhóm được tính theo:

`Points_i = -(β_i × WoE_i + β0/n) × Factor + Offset/n`

Điểm tổng của khách hàng bằng tổng điểm đóng góp từ các biến.

Việc phân bổ Intercept đều cho các biến giúp tạo bảng điểm theo từng biến, trong đó tổng điểm vẫn phản ánh cấu trúc của mô hình.

## 9.6. Kết quả và diễn giải

Điểm trên tập kiểm tra:

- Điểm thấp nhất: 424.
- Điểm cao nhất: 626.
- Điểm trung bình: 521.

Ví dụ với biến `status`:

| Nhóm | WoE | Điểm |
|---|---:|---:|
| ... < 100 DM | -0,7589 | 15 |
| 0 <= ... < 200 DM | -0,4121 | 23 |
| ... >= 200 DM / salary for at least 1 year | 0,1136 | 35 |
| no checking account | 1,1761 | 58 |

Nhóm `no checking account` có WoE cao nhất và được phân bổ số điểm cao nhất.

Chênh lệch điểm giữa các nhóm của biến `status` là 43 điểm.

## 9.7. Ngân hàng sử dụng Scorecard như thế nào?

Scorecard cho phép hệ thống tín dụng tính điểm tự động dựa trên thông tin của khách hàng.

Ví dụ:

- Khách hàng có điểm cao: Có thể đáp ứng điều kiện phê duyệt theo chính sách.
- Khách hàng có điểm trung bình: Có thể được chuyển sang quy trình thẩm định bổ sung.
- Khách hàng có điểm thấp: Có thể bị từ chối hoặc cần đánh giá thêm.

Điểm số không tự động đồng nghĩa với quyết định phê duyệt. Ngân hàng cần kết hợp scorecard với các điều kiện tín dụng và chính sách quản trị rủi ro.

Lưu ý: Base Score = 600 và Base Odds = 50:1 là quy ước thiết lập thang điểm, không phải tỷ lệ Good:Bad thực tế của bộ dữ liệu.

---

# 10. ĐÁNH GIÁ KHẢ NĂNG PHÂN BIỆT (MODEL DISCRIMINATION)

## 10.1. Tại sao cần đánh giá mô hình?

Sau khi xây dựng mô hình, cần xác định liệu mô hình có thực sự phân biệt được khách hàng Good và Bad hay không.

Một mô hình có thể chạy được và tạo ra PD cho mọi khách hàng nhưng điều đó không đồng nghĩa với việc mô hình có khả năng phân loại rủi ro tốt.

Dự án sử dụng ba chỉ số:

- ROC-AUC.
- Gini.
- Kolmogorov-Smirnov (KS).

## 10.2. ROC-AUC

ROC Curve biểu diễn mối quan hệ giữa:

- True Positive Rate (TPR): Tỷ lệ nhận diện đúng khách hàng Bad.
- False Positive Rate (FPR): Tỷ lệ khách hàng Good bị nhận diện nhầm thành Bad.

AUC là diện tích dưới đường ROC.

AUC có thể được hiểu là xác suất mô hình xếp một khách hàng Bad có PD cao hơn một khách hàng Good được chọn ngẫu nhiên.

Diễn giải:

- AUC = 0,5: Khả năng phân biệt tương đương ngẫu nhiên.
- AUC càng gần 1: Khả năng phân biệt càng tốt.

## 10.3. Gini Coefficient

Gini được tính bằng:

`Gini = 2 × AUC - 1`

Gini là thước đo khả năng phân biệt thường được sử dụng trong Credit Risk Modeling.

Ví dụ:

Nếu AUC = 0,8:

`Gini = 2 × 0,8 - 1 = 0,6`

## 10.4. Kolmogorov-Smirnov (KS)

KS đo khoảng cách lớn nhất giữa phân phối tích lũy của khách hàng Good và Bad.

Công thức triển khai:

`KS = max(TPR - FPR)`

KS càng cao thể hiện khả năng phân tách hai nhóm càng tốt tại một ngưỡng phân biệt.

## 10.5. Kết quả mô hình

| Chỉ số | Training | Testing |
|---|---:|---:|
| AUC | 0,8238 | 0,8000 |
| Gini | 0,6475 | 0,6000 |
| KS | 0,5231 | 0,5190 |

## 10.6. Diễn giải kết quả

AUC trên Testing Set đạt 0,8000, cho thấy mô hình có khả năng phân biệt tương đối tốt giữa khách hàng Good và Bad trong mẫu kiểm tra.

Gini đạt 0,6000, tương ứng với AUC = 0,8000.

KS đạt 0,5190, cho thấy khoảng cách phân phối tích lũy giữa hai nhóm tương đối rõ ràng.

Đáng chú ý, chênh lệch AUC giữa Training và Testing chỉ là 0,0238.

Điều này cho thấy hiệu suất phân biệt giữa hai tập tương đối gần nhau, chưa xuất hiện dấu hiệu suy giảm mạnh trên tập kiểm tra.

Tuy nhiên, một lần chia dữ liệu ngẫu nhiên chưa đủ để kết luận mô hình không bị overfitting hoặc có thể tổng quát hóa tốt trên dữ liệu tương lai.

## 10.7. Ngân hàng sử dụng kết quả như thế nào?

AUC, Gini và KS giúp bộ phận Model Development và Model Validation đánh giá khả năng xếp hạng rủi ro của mô hình.

Các chỉ số này có thể được theo dõi định kỳ sau khi triển khai.

Nếu hiệu suất giảm đáng kể, ngân hàng cần điều tra:
- Sự thay đổi của khách hàng đầu vào.
- Thay đổi chính sách tín dụng.
- Thay đổi môi trường kinh tế.
- Sự suy giảm quan hệ giữa biến đầu vào và Default.

Lưu ý: Các chỉ số discrimination không phản ánh trực tiếp độ chính xác của giá trị PD.

---

# 11. ĐÁNH GIÁ ĐỘ HIỆU CHUẨN (PROBABILITY CALIBRATION)

## 11.1. Calibration là gì?

Calibration đánh giá mức độ phù hợp giữa xác suất Default dự báo và tỷ lệ Default thực tế.

Ví dụ:

Nếu mô hình dự báo PD = 10% cho một nhóm 1.000 khách hàng có đặc điểm tương tự, ta kỳ vọng khoảng 100 khách hàng trong nhóm đó sẽ vỡ nợ trong kỳ quan sát tương ứng.

Nếu tỷ lệ thực tế là 25%, mô hình đang đánh giá thấp rủi ro của nhóm khách hàng này.

## 11.2. Tại sao Calibration quan trọng?

Discrimination và Calibration là hai khía cạnh khác nhau của mô hình.

Một mô hình có thể xếp hạng khách hàng rất tốt nhưng xác suất PD dự báo lại không phản ánh đúng tỷ lệ vỡ nợ thực tế.

Điều này đặc biệt quan trọng khi ngân hàng sử dụng PD để:
- Ước tính tổn thất kỳ vọng.
- Đánh giá mức độ rủi ro danh mục.
- Phân bổ vốn.
- Hỗ trợ các quyết định quản trị rủi ro.

## 11.3. Brier Score

Brier Score đo sai số bình phương trung bình giữa PD dự báo và kết quả thực tế.

Công thức:

`Brier Score = (1/N) × Σ(PD_i - Default_i)^2`

Giá trị càng thấp càng tốt.

Brier Score đánh giá đồng thời khả năng phân biệt và độ hiệu chuẩn, vì vậy không nên diễn giải nó như một chỉ số calibration thuần túy.

## 11.4. Log Loss

Log Loss đo mức độ sai lệch của xác suất dự báo so với kết quả thực tế thông qua hàm logarithm.

Công thức:

`Log Loss = -1/N × Σ[y_i ln(p_i) + (1-y_i)ln(1-p_i)]`

Log Loss phạt mạnh các dự báo sai nhưng có mức độ tự tin quá cao.

Ví dụ:

Nếu khách hàng thực tế Default = 1 nhưng mô hình dự báo PD = 0,01, mô hình sẽ phải chịu mức phạt lớn.

## 11.5. Calibration Curve

Dự án chia Testing Set thành 10 nhóm theo PD dự báo.

Với mỗi nhóm, tính:

- PD trung bình dự báo.
- Bad Rate thực tế.
- Khoảng cách giữa hai giá trị.

Một mô hình được hiệu chuẩn tốt sẽ có các điểm nằm tương đối gần đường chéo 45 độ.

## 11.6. Kết quả dự án

| Chỉ số | Testing |
|---|---:|
| Brier Score | 0,1583 |
| Log Loss | 0,4841 |

Một số nhóm:

| PD dự báo trung bình | Bad Rate thực tế |
|---:|---:|
| 3,1% | 3,3% |
| 6,8% | 10,0% |
| 10,2% | 13,3% |
| 19,6% | 13,3% |
| 37,2% | 40,0% |
| 58,1% | 60,0% |
| 74,6% | 73,3% |

Nhìn chung, các giá trị dự báo tương đối gần với tỷ lệ vỡ nợ thực tế ở nhiều nhóm.

Tuy nhiên, nhóm có PD trung bình 19,6% có Bad Rate thực tế 13,3%, thể hiện mô hình đang dự báo cao hơn thực tế trong nhóm này.

Mỗi nhóm chỉ có 30 quan sát nên cần thận trọng khi kết luận về sai lệch hệ thống.

## 11.7. Ngân hàng sử dụng kết quả như thế nào?

Nếu mô hình có khả năng phân biệt tốt nhưng calibration chưa tốt, ngân hàng có thể xem xét các phương pháp hiệu chỉnh PD.

Một số phương pháp phổ biến:
- Platt Scaling.
- Isotonic Regression.

Mục tiêu là cải thiện sự phù hợp giữa PD dự báo và tỷ lệ Default quan sát được.

Trong dự án hiện tại, Calibration mới dừng ở mức đánh giá, chưa triển khai bước hiệu chỉnh.

---

# 12. PHÂN HẠNG RỦI RO (RISK GRADING)

## 12.1. Tại sao cần Risk Grading?

PD là một con số liên tục. Tuy nhiên, ngân hàng thường cần phân nhóm khách hàng thành các mức rủi ro để xây dựng chính sách tín dụng.

Risk Grading chuyển các giá trị PD hoặc Score thành những hạng rủi ro có ý nghĩa nghiệp vụ.

## 12.2. Phương pháp thực hiện

Dự án sử dụng `qcut` để chia điểm của Testing Set thành 5 nhóm:

- Grade A: Rủi ro thấp nhất.
- Grade B: Rủi ro thấp.
- Grade C: Rủi ro trung bình.
- Grade D: Rủi ro cao.
- Grade E: Rủi ro cao nhất.

## 12.3. Kết quả

| Grade | Số hồ sơ | Bad Rate thực tế | PD dự báo TB | Điểm TB |
|---|---:|---:|---:|---:|
| A | 60 | 6,7% | 5,0% | 576,1 |
| B | 57 | 14,0% | 12,1% | 545,3 |
| C | 59 | 16,9% | 23,1% | 522,6 |
| D | 64 | 43,8% | 40,8% | 498,7 |
| E | 60 | 66,7% | 66,3% | 466,5 |

## 12.4. Diễn giải kết quả

Từ Grade A đến Grade E:

- Điểm trung bình giảm.
- PD dự báo tăng.
- Bad Rate thực tế nhìn chung tăng.

Điều này cho thấy scorecard có khả năng phân chia khách hàng thành các nhóm với mức độ rủi ro khác nhau.

Đặc biệt, Grade E có Bad Rate thực tế 66,7%, trong khi Grade A chỉ có 6,7%.

Đây là dấu hiệu cho thấy hệ thống điểm số có khả năng phân tầng rủi ro tương đối rõ ràng.

Tuy nhiên, Grade C có PD dự báo 23,1% trong khi Bad Rate thực tế là 16,9%. Đây là một điểm cần tiếp tục kiểm tra về calibration.

## 12.5. Ngân hàng sử dụng kết quả như thế nào?

Risk Grading có thể hỗ trợ xây dựng chính sách tín dụng:

| Nhóm | Chính sách minh họa |
|---|---|
| A | Có thể áp dụng quy trình phê duyệt đơn giản nếu đáp ứng điều kiện |
| B | Xem xét phê duyệt theo chính sách thông thường |
| C | Có thể yêu cầu thẩm định bổ sung |
| D | Tăng cường kiểm tra khả năng trả nợ |
| E | Xem xét từ chối hoặc áp dụng điều kiện tín dụng chặt chẽ |

Đây chỉ là ví dụ về cách ứng dụng, không phải chính sách được xác định từ kết quả của dự án.

Ngân hàng cần thiết lập ngưỡng và chính sách dựa trên khẩu vị rủi ro, lợi nhuận, dữ liệu thực tế và quy định liên quan.

---

# 13. EXPECTED LOSS (TỔN THẤT KỲ VỌNG)

## 13.1. Expected Loss là gì?

Expected Loss là tổn thất tín dụng trung bình mà ngân hàng kỳ vọng phải chịu do rủi ro vỡ nợ trong một khoảng thời gian xác định.

Công thức:

`EL = PD × LGD × EAD`

Trong đó:

- PD (Probability of Default): Xác suất vỡ nợ.
- LGD (Loss Given Default): Tỷ lệ tổn thất khi xảy ra vỡ nợ.
- EAD (Exposure at Default): Giá trị dư nợ tại thời điểm vỡ nợ.

## 13.2. Tại sao cần Expected Loss?

PD chỉ cho biết xác suất vỡ nợ, không cho biết ngân hàng sẽ mất bao nhiêu tiền nếu vỡ nợ xảy ra.

Ví dụ:

Hai khách hàng đều có PD = 5%, nhưng:
- Khách hàng A có dư nợ 100 triệu đồng.
- Khách hàng B có dư nợ 1 tỷ đồng.

Nếu LGD giống nhau, tổn thất kỳ vọng của khách hàng B sẽ lớn hơn đáng kể.

Do đó, ngân hàng cần kết hợp PD, LGD và EAD để ước tính mức độ tổn thất tín dụng.

## 13.3. Phương pháp trong dự án

Dự án sử dụng các giả định:

- LGD = 45%.
- EAD = 250.000 cho mỗi hồ sơ.

Tổn thất kỳ vọng của danh mục được tính bằng:

`Portfolio EL = Σ(PD_i × LGD × EAD_i)`

## 13.4. Diễn giải kết quả

Khi PD tăng, Expected Loss tăng nếu LGD và EAD không đổi.

Điều này có nghĩa là các nhóm khách hàng có rủi ro vỡ nợ cao hơn thường tạo ra mức tổn thất kỳ vọng lớn hơn.

## 13.5. Ngân hàng sử dụng kết quả như thế nào?

Expected Loss giúp ngân hàng:
- Ước tính tổn thất tín dụng dự kiến.
- Phân tích rủi ro theo từng nhóm khách hàng.
- Đánh giá chất lượng danh mục cho vay.
- Hỗ trợ định giá tín dụng và quản trị rủi ro.
- Làm đầu vào cho các khuôn khổ đo lường tổn thất tín dụng.

Trong thực tế, ECL theo IFRS 9 hoặc các khuôn khổ tương ứng có những yêu cầu riêng về kỳ hạn dự báo, thông tin hướng tới tương lai và các kịch bản kinh tế. Công thức EL đơn giản trong dự án chỉ nhằm minh họa mối quan hệ giữa PD, LGD và EAD.

---

# 14. PHÂN TÍCH NGƯỠNG PHÊ DUYỆT (APPROVAL THRESHOLD ANALYSIS)

## 14.1. Tại sao cần Approval Threshold?

Một mô hình có thể xếp hạng khách hàng rất tốt nhưng ngân hàng vẫn cần quyết định mức điểm nào sẽ được chấp nhận để cấp tín dụng.

Đây là vấn đề cân bằng giữa:

- Tỷ lệ phê duyệt.
- Rủi ro tín dụng.
- Khối lượng cho vay.
- Lợi nhuận kỳ vọng.

Nếu ngân hàng đặt ngưỡng quá thấp, nhiều khách hàng được phê duyệt nhưng rủi ro tín dụng có thể cao.

Nếu đặt ngưỡng quá cao, ngân hàng giảm rủi ro nhưng cũng có thể từ chối nhiều khách hàng có khả năng trả nợ tốt.

## 14.2. Phương pháp thực hiện

Dự án mô phỏng các ngưỡng điểm khác nhau.

Khách hàng có Score lớn hơn hoặc bằng ngưỡng sẽ được xem là được phê duyệt.

Các chỉ tiêu được tính:

- Approval Rate.
- Số hồ sơ được duyệt.
- Bad Rate của nhóm được duyệt.
- Số khoản Bad bị loại khỏi nhóm được duyệt.

## 14.3. Kết quả

| Ngưỡng điểm | Approval Rate | Bad Rate nhóm được duyệt | Số khoản Bad bị loại |
|---:|---:|---:|---:|
| 424 | 100,0% | 30,0% | 0 |
| 467 | 90,7% | 25,7% | 20 |
| 486 | 80,0% | 20,8% | 40 |
| 498 | 70,7% | 17,0% | 54 |
| 509 | 60,3% | 13,8% | 65 |
| 521 | 50,0% | 10,7% | 74 |

## 14.4. Diễn giải kết quả

Tại ngưỡng 486:

- Ngân hàng có thể giữ lại 80% hồ sơ.
- Bad Rate giảm từ 30% xuống 20,8%.
- Loại được 40 trong tổng số 90 hồ sơ Bad của tập kiểm tra.

Khi nâng ngưỡng lên 521, Approval Rate giảm xuống 50%, nhưng Bad Rate trong nhóm được duyệt cũng giảm còn 10,7%.

Kết quả thể hiện mối quan hệ đánh đổi giữa quy mô cho vay và mức độ rủi ro.

## 14.5. Ngân hàng sử dụng kết quả như thế nào?

Ngân hàng có thể sử dụng phân tích này để xây dựng chính sách phê duyệt phù hợp với Risk Appetite.

Ví dụ:

- Khi ưu tiên tăng trưởng tín dụng, ngân hàng có thể cân nhắc ngưỡng phê duyệt thấp hơn.
- Khi ưu tiên kiểm soát rủi ro, ngân hàng có thể nâng ngưỡng phê duyệt.

Tuy nhiên, ngưỡng tối ưu không thể chỉ dựa trên Bad Rate.

Ngân hàng cần cân nhắc:
- Lãi suất và thu nhập từ khoản vay.
- Chi phí huy động vốn.
- LGD và EAD.
- Chi phí vận hành.
- Chi phí thu hồi nợ.
- Giá trị vòng đời khách hàng.

Do đó, bảng trong dự án là phân tích kịch bản, chưa phải bài toán tối ưu hóa lợi nhuận.

---

# 15. POPULATION STABILITY INDEX (PSI)

## 15.1. PSI là gì?

Population Stability Index là chỉ số đo lường sự thay đổi trong phân phối của một quần thể so với quần thể tham chiếu.

Trong Credit Risk Modeling, PSI thường được sử dụng để theo dõi sự thay đổi của:
- Phân phối biến đầu vào.
- Phân phối điểm tín dụng.
- Phân phối PD dự báo.

## 15.2. Tại sao cần PSI?

Sau khi triển khai mô hình, ngân hàng có thể gặp tình trạng khách hàng mới khác biệt so với nhóm khách hàng trong dữ liệu phát triển.

Ví dụ:

Một ngân hàng ban đầu chủ yếu cấp tín dụng cho khách hàng có thu nhập ổn định. Sau đó, ngân hàng mở rộng sang nhóm khách hàng tự doanh.

Đặc điểm của nhóm khách hàng mới có thể khác đáng kể với dữ liệu phát triển mô hình.

Khi đó, mối quan hệ giữa các biến đầu vào và Default có thể thay đổi.

PSI giúp phát hiện những thay đổi trong phân phối này.

## 15.3. Công thức

`PSI = Σ(%Actual_i - %Expected_i) × ln(%Actual_i / %Expected_i)`

Trong đó:

- Expected: Tỷ trọng nhóm trong quần thể tham chiếu.
- Actual: Tỷ trọng nhóm trong quần thể so sánh.

## 15.4. Ngưỡng diễn giải

| PSI | Diễn giải |
|---|---|
| Dưới 0,10 | Tương đối ổn định |
| 0,10–0,25 | Có biến động, cần theo dõi |
| Từ 0,25 trở lên | Biến động đáng kể |

Đây là các ngưỡng tham khảo thường dùng, không phải ngưỡng pháp lý phổ quát.

## 15.5. Kết quả dự án

| Chỉ tiêu | PSI | Diễn giải |
|---|---:|---|
| Credit Score | 0,0188 | Tương đối ổn định |
| Predicted PD | 0,0251 | Tương đối ổn định |

## 15.6. Diễn giải kết quả

Cả hai chỉ số đều nhỏ hơn 0,10.

Điều này cho thấy phân phối điểm số và PD giữa Training Set và Testing Set tương đối giống nhau.

Tuy nhiên, cần nhấn mạnh rằng hai tập được chia ngẫu nhiên từ cùng một bộ dữ liệu.

Vì vậy, kết quả này chỉ phản ánh sự tương đồng giữa hai mẫu, chưa chứng minh mô hình ổn định khi áp dụng trên dữ liệu ở các thời kỳ khác nhau.

## 15.7. Ngân hàng sử dụng kết quả như thế nào?

Trong môi trường thực tế, ngân hàng có thể so sánh:
- Population tại thời điểm phát triển mô hình.
- Population tại thời điểm triển khai.
- Population trong các kỳ giám sát tiếp theo.

Nếu PSI tăng đáng kể, ngân hàng cần điều tra nguyên nhân và đánh giá lại hiệu suất mô hình.

Quan trọng: PSI chỉ phản ánh sự thay đổi phân phối, không trực tiếp cho biết khả năng dự báo của mô hình có suy giảm hay không.

Vì vậy, PSI cần được theo dõi cùng với AUC, Gini, KS và Calibration.

---

# 16. TỔNG HỢP KẾT QUẢ MÔ HÌNH

## 16.1. Model Performance

| Chỉ tiêu | Training | Testing |
|---|---:|---:|
| AUC | 0,8238 | 0,8000 |
| Gini | 0,6475 | 0,6000 |
| KS | 0,5231 | 0,5190 |
| Brier Score | - | 0,1583 |
| Log Loss | - | 0,4841 |

## 16.2. Những kết quả quan trọng

**1. Khả năng phân biệt**

AUC Testing đạt 0,8000, cho thấy mô hình có khả năng xếp hạng khách hàng Good/Bad tương đối tốt.

**2. Khả năng phân tầng rủi ro**

Bad Rate tăng từ 6,7% ở Grade A lên 66,7% ở Grade E.

**3. Ứng dụng trong chính sách tín dụng**

Tại ngưỡng điểm 486, mô hình giữ lại 80% hồ sơ và giảm Bad Rate của nhóm được duyệt từ 30% xuống 20,8%.

**4. Độ ổn định phân phối**

PSI của Score và PD lần lượt là 0,0188 và 0,0251 khi so sánh Training và Testing.

**5. Khả năng diễn giải**

Mô hình sử dụng WoE và Logistic Regression, cho phép chuyển đổi hệ số thành điểm đóng góp của từng nhóm biến trong scorecard.

---

# 17. HẠN CHẾ VÀ HƯỚNG PHÁT TRIỂN

Một mô hình Credit Risk không chỉ cần có khả năng dự báo tốt mà còn cần đảm bảo tính ổn định, khả năng giải thích và sự phù hợp với môi trường kinh doanh.

Dự án hiện tại vẫn có một số hạn chế.

## 17.1. Hạn chế về dữ liệu

- Dataset chỉ có 1.000 quan sát.
- Không có dữ liệu theo thời gian để thực hiện Out-of-Time Validation.
- Chưa có dữ liệu khoản vay thực tế để ước lượng LGD và EAD.
- Định nghĩa Default được kế thừa từ nhãn Good/Bad của bộ dữ liệu giáo dục.

## 17.2. Hạn chế về Binning và Feature Selection

- Chưa sử dụng Optimal Binning.
- Chưa đảm bảo Monotonicity của WoE.
- Chưa kiểm tra đầy đủ Multicollinearity bằng VIF.
- Chưa đánh giá đầy đủ tính ổn định của biến.
- Một số hệ số hồi quy cần được điều tra thêm, đặc biệt là biến `job`.

## 17.3. Hạn chế về Model Validation

- Chưa thực hiện Cross-validation.
- Chưa có Out-of-Time Validation.
- Chưa triển khai PD Recalibration.
- Chưa thực hiện Independent Model Validation.
- PSI mới được tính giữa hai mẫu ngẫu nhiên, chưa phải giám sát theo thời gian.

## 17.4. Hạn chế về Business Application

- LGD và EAD là giả định, chưa được ước lượng từ dữ liệu thực tế.
- Ngưỡng phê duyệt chưa được tối ưu theo lợi nhuận.
- Chưa có phân tích về chi phí vốn và lợi nhuận theo phân khúc.
- Chưa triển khai mô hình trong hệ thống quyết định tín dụng thực tế.

## 17.5. Hướng phát triển

Các bước phát triển tiếp theo:

1. Sử dụng Optimal Binning với ràng buộc Monotonicity.
2. Kiểm tra Multicollinearity bằng Correlation Matrix và VIF.
3. Thực hiện Cross-validation và Out-of-Time Validation.
4. Bổ sung PD Calibration bằng Platt Scaling hoặc Isotonic Regression.
5. So sánh Logistic Regression với các thuật toán Machine Learning khác.
6. Tối ưu Approval Threshold dựa trên Expected Profit.
7. Xây dựng hệ thống Model Monitoring định kỳ.
8. Phát triển thêm Behavioral Scorecard và Collections Model.

---

# 18. KẾT LUẬN

Dự án đã triển khai các bước chính trong quy trình phát triển một Application Credit Scorecard truyền thống, từ xử lý dữ liệu, phân nhóm biến, WoE/IV, Logistic Regression đến chuyển đổi điểm số bằng PDO.

Bên cạnh khả năng dự báo PD, dự án tập trung vào việc giải thích kết quả mô hình và kết nối chúng với các hoạt động quản trị rủi ro tín dụng.

Thông qua Risk Grading, Expected Loss và Approval Threshold Analysis, kết quả thống kê được chuyển đổi thành các thông tin có thể hỗ trợ quá trình đánh giá rủi ro và xây dựng chính sách tín dụng.

Đây là nền tảng để tiếp tục nghiên cứu các phương pháp phát triển, kiểm định và giám sát mô hình Credit Risk trong môi trường ngân hàng thực tế.

**Lưu ý:** Đây là dự án nghiên cứu và thực hành độc lập sử dụng dữ liệu công khai. Các kết quả và giả định trong dự án chỉ có mục đích học tập, không được sử dụng trực tiếp cho quyết định cấp tín dụng thực tế.
