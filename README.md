# PD Credit Risk Scorecard

Project xây dựng mô hình dự báo xác suất vỡ nợ (Probability of Default – PD) và quy đổi thành thẻ điểm tín dụng (Credit Scorecard) trên bộ dữ liệu Statlog (German Credit). Toàn bộ quy trình nằm trong một notebook: [`PD_Credit_Risk_Scorecard.ipynb`](PD_Credit_Risk_Scorecard.ipynb).

## Mục lục

1. [Giới thiệu dự án](#1-giới-thiệu-dự-án)
2. [Mục tiêu dự án](#2-mục-tiêu-dự-án)
3. [Công nghệ sử dụng](#3-công-nghệ-sử-dụng)
4. [Dữ liệu](#4-dữ-liệu)
5. [Quy trình thực hiện](#5-quy-trình-thực-hiện)
6. [Đánh giá mô hình](#6-đánh-giá-mô-hình)
7. [Calibration và Model Stability](#7-calibration-và-model-stability)
8. [Kết quả dự án](#8-kết-quả-dự-án)
9. [Cấu trúc thư mục](#9-cấu-trúc-thư-mục)
10. [Hạn chế và hướng phát triển](#11-hạn-chế-và-hướng-phát-triển)
11. [Tác giả](#12-tác-giả)

---

## 1. Giới thiệu dự án

Trong cho vay tiêu dùng, ngân hàng phải quyết định có cấp tín dụng cho một hồ sơ vay hay không, và nếu cấp thì mức rủi ro của hồ sơ đó là bao nhiêu. Credit Scoring giải quyết việc này bằng cách chuyển thông tin của khách hàng thành một xác suất vỡ nợ (PD) và một điểm số có thể xếp hạng, đặt ngưỡng phê duyệt, từ đó làm đầu vào cho các quyết định như phê duyệt, từ chối, phân hạng rủi ro và ước tính tổn thất kỳ vọng.

Project này đi theo cách làm quen thuộc của mô hình Application Scorecard: phân nhóm biến (binning), chuyển sang Weight of Evidence (WoE), sàng lọc biến bằng Information Value (IV), ước lượng bằng Logistic Regression, rồi quy đổi log-odds thành điểm theo cơ chế Points to Double the Odds (PDO). Sau khi có mô hình, project đánh giá khả năng phân biệt (AUC, Gini, KS), kiểm tra thứ tự rủi ro theo hạng, kiểm tra độ hiệu chuẩn của PD (Calibration) và độ ổn định phân phối (PSI).

Lý do chọn Logistic Regression trên biến WoE: mỗi nhóm của mỗi biến có một số điểm cụ thể, người làm nghiệp vụ có thể đọc và kiểm tra từng đóng góp vào điểm số, điều mà các mô hình phức tạp hơn khó đáp ứng.

## 2. Mục tiêu dự án

- Tìm hiểu dữ liệu hồ sơ vay và định nghĩa biến mục tiêu vỡ nợ.
- Phân nhóm biến, tính WoE/IV và sàng lọc biến theo IV.
- Xây dựng mô hình PD bằng Logistic Regression.
- Quy đổi PD thành Credit Scorecard theo thang điểm PDO.
- Đánh giá khả năng phân biệt khách hàng tốt/xấu trên tập huấn luyện và tập kiểm tra.
- Phân hạng rủi ro (A–E), tính tổn thất kỳ vọng theo giả định và phân tích ngưỡng phê duyệt.
- Kiểm tra Calibration của PD (Brier Score, Log Loss, bảng và biểu đồ calibration).
- Kiểm tra độ ổn định của điểm số và PD giữa tập huấn luyện và tập kiểm tra bằng PSI.

## 3. Công nghệ sử dụng
| Thư viện | Dùng để làm gì |
|---|---|
| Python 3 (Jupyter Notebook) | Môi trường chạy toàn bộ quy trình |
| `pandas`, `numpy` | Xử lý dữ liệu, phân nhóm, tính WoE/IV, PSI |
| `scikit-learn` | `train_test_split`, `LogisticRegression`, `roc_auc_score`, `roc_curve`, `brier_score_loss`, `log_loss` |
| `matplotlib` | Biểu đồ calibration và phân phối điểm số |

## 4. Dữ liệu

**Nguồn:** File dữ liệu là [`german_credit.csv`](german_credit.csv).

- 1.000 hồ sơ vay, 20 biến đầu vào và 1 cột nhãn `credit_risk` (21 cột). Dữ liệu không có giá trị thiếu.
- Các biến phân loại đã được ghi dưới dạng nhãn chữ (ví dụ `... < 100 DM`, `no checking account`), không phải mã ký hiệu.

**Biến mục tiêu.** Trong file gốc, `credit_risk = 1` là khách hàng tốt và `0` là xấu (700 tốt, 300 xấu). Notebook đảo lại thành `default = 1 - credit_risk` để mô hình hóa xác suất vỡ nợ: `default = 1` là Bad (vỡ nợ), `default = 0` là Good. Tỷ lệ vỡ nợ toàn bộ là 30,00%.

**Các biến đầu vào** (nhóm theo ý nghĩa nghiệp vụ để dễ đọc, notebook không chia nhóm này):

| Nhóm | Biến |
|---|---|
| Tài khoản và tiết kiệm | `status`, `savings` |
| Lịch sử tín dụng và nghĩa vụ hiện tại | `credit_history`, `other_installment_plans`, `number_credits`, `other_debtors`, `installment_rate` |
| Đặc điểm khoản vay | `duration`, `amount`, `purpose` |
| Nhân khẩu và nghề nghiệp | `age`, `personal_status_sex`, `employment_duration`, `job`, `people_liable`, `telephone`, `foreign_worker` |
| Nhà ở và tài sản | `housing`, `present_residence`, `property` |

## 5. Quy trình thực hiện

Các bước dưới đây theo đúng thứ tự trong notebook.

### 5.1 Chuẩn bị dữ liệu và chia tập

Đọc dữ liệu, tạo biến `default`, rồi chia 70/30 bằng `train_test_split(test_size=0.30, random_state=42, stratify=default)`. Việc stratify giữ tỷ lệ vỡ nợ bằng nhau ở cả hai tập.

| Tập | Số hồ sơ | Tỷ lệ vỡ nợ |
|---|---|---|
| Huấn luyện | 700 | 30,00% |
| Kiểm tra | 300 | 30,00% |

### 5.2 Phân nhóm (Binning)

Mục đích là đưa mọi biến về dạng nhóm để tính WoE. Điểm cắt chỉ được tính trên tập huấn luyện rồi áp dụng cho tập kiểm tra, tránh rò rỉ thông tin.

- Biến số có hơn 5 giá trị khác nhau (thực tế là `duration`, `amount`, `age`) được chia thành 5 nhóm theo phân vị (quantile).
- Các biến số còn lại (`installment_rate`, `present_residence`, `number_credits`, `people_liable`) và toàn bộ biến phân loại được giữ nguyên từng giá trị như một nhóm.

### 5.3 Weight of Evidence (WoE) và Information Value (IV)

Với mỗi nhóm của mỗi biến:

```
WoE = ln( %Good trong nhóm / %Bad trong nhóm )
IV  = Σ ( %Good − %Bad ) × WoE
```

WoE cao nghĩa là nhóm đó có rủi ro thấp hơn. Để tránh `ln(0)` khi nhóm có rất ít quan sát, notebook cộng hiệu chỉnh 0,5 vào số Good và Bad của mỗi nhóm. Tất cả được tính trên tập huấn luyện.

IV được xếp mức theo các ngưỡng 0,02 / 0,10 / 0,30 / 0,50 (không có khả năng dự báo, yếu, trung bình, mạnh, mạnh bất thường).

| Biến | IV | Mức dự báo |
|---|---|---|
| `status` | 0,6300 | Mạnh bất thường |
| `credit_history` | 0,2520 | Trung bình |
| `savings` | 0,2213 | Trung bình |
| `duration` | 0,1838 | Trung bình |
| `property` | 0,1386 | Trung bình |
| `employment_duration` | 0,1385 | Trung bình |
| `purpose` | 0,1290 | Trung bình |
| `other_installment_plans` | 0,1176 | Trung bình |
| `housing` | 0,1027 | Trung bình |
| `foreign_worker` | 0,0657 | Yếu |
| `amount` | 0,0636 | Yếu |
| `age` | 0,0467 | Yếu |
| `personal_status_sex` | 0,0395 | Yếu |
| `installment_rate` | 0,0326 | Yếu |
| `other_debtors` | 0,0259 | Yếu |
| `job` | 0,0238 | Yếu |
| `number_credits` | 0,0043 | Không có khả năng dự báo |
| `telephone` | 0,0029 | Không có khả năng dự báo |
| `present_residence` | 0,0020 | Không có khả năng dự báo |
| `people_liable` | 0,0002 | Không có khả năng dự báo |

`status` (tình trạng tài khoản vãng lai) vượt rõ mức 0,5, là biến chi phối mô hình. Cần lưu ý rằng IV trên 0,5 thường được coi là đáng nghi trong thực tế, và ở đây nó phản ánh một biến rất mạnh trong bộ dữ liệu này (nhóm `... < 100 DM` có tỷ lệ vỡ nợ 47,9% so với 11,6% ở nhóm `no checking account`).

### 5.4 Chọn biến (Feature Selection)

Notebook giữ các biến có IV ≥ 0,02, tức giữ 16 trong 20 biến. Bốn biến bị loại là `number_credits`, `telephone`, `present_residence` và `people_liable`. Đây là bước chọn biến duy nhất; project chưa kiểm tra đa cộng tuyến giữa các biến WoE.

### 5.5 Logistic Regression

Biến WoE của 16 biến được dùng làm đầu vào cho `LogisticRegression(C=1.0, max_iter=1000, random_state=42)` (các tham số còn lại là mặc định của scikit-learn, trong đó có regularization L2). Nhóm chưa từng xuất hiện ở tập kiểm tra được gán WoE = 0 (trung tính). Đầu ra là PD huấn luyện và PD kiểm tra.

Hệ số của 15/16 biến mang dấu âm, đúng như kỳ vọng vì WoE cao nghĩa là rủi ro thấp. Riêng `job` có hệ số dương (+0,4536), ngược chiều với các biến còn lại. Xem thêm ở [mục 11](#11-hạn-chế-và-hướng-phát-triển).

### 5.6 Credit Scorecard

PD được quy đổi thành điểm theo công thức PDO:

```
Factor = PDO / ln(2)
Offset = Base_Score − Factor × ln(Base_Odds)
Điểm của một nhóm = −(β × WoE + intercept / n) × Factor + Offset / n
```

với `PDO = 20`, `Base_Score = 600` tại odds Good:Bad = 50:1 (tương ứng PD khoảng 2%), `n = 16` là số biến. Kết quả: `Factor = 28,8539`, `Offset = 487,1229`. Điểm tăng 20 thì odds Good:Bad tăng gấp đôi. Intercept được chia đều cho các biến và mỗi nhóm được làm tròn thành số điểm nguyên. Điểm tổng của hồ sơ là tổng điểm các nhóm; nhóm chưa gặp được gán `Offset / n`.

Thang 600 điểm tại odds 50:1 là tham số quy ước của scorecard, không phải odds thực của dữ liệu (dữ liệu có Good:Bad khoảng 70:30). Vì vậy điểm trên tập kiểm tra nằm trong khoảng 424–626, trung bình 521.

Ví dụ bảng điểm của biến `status` (trích từ [`output_scorecard.csv`](output_scorecard.csv)):

| Nhóm | WoE | Điểm |
|---|---|---|
| `... < 100 DM` | −0,7589 | 15 |
| `0 <= ... < 200 DM` | −0,4121 | 23 |
| `... >= 200 DM / salary for at least 1 year` | 0,1136 | 35 |
| `no checking account` | 1,1761 | 58 |

`status` có độ chênh điểm giữa các nhóm lớn nhất (43 điểm), tiếp theo là `foreign_worker` (37) và `purpose` (35).

### 5.7 Phân hạng rủi ro và tổn thất kỳ vọng

Trên tập kiểm tra, notebook chia điểm thành 5 hạng bằng `qcut` (A: rủi ro thấp nhất, E: cao nhất) và so sánh tỷ lệ vỡ nợ thực tế với PD dự báo trung bình của từng hạng, để kiểm tra thứ tự rủi ro có đúng hay không.

Tổn thất kỳ vọng được tính theo `EL = PD × LGD × EAD × số hồ sơ` với `LGD = 0,45` (mức tham chiếu Foundation IRB cho bán lẻ không có tài sản bảo đảm) và `EAD = 250.000` cho mỗi hồ sơ. Hai giá trị này là giả định đặt ra trong code, không được ước lượng từ dữ liệu.

Notebook cũng có một bảng phân tích ngưỡng: nếu chỉ phê duyệt hồ sơ có điểm từ ngưỡng X trở lên (X lấy tại các phân vị 0/10/20/30/40/50% của điểm tập kiểm tra) thì tỷ lệ duyệt, tỷ lệ xấu và số khoản vỡ nợ tránh được là bao nhiêu.

Các bước đánh giá mô hình, calibration và PSI được trình bày ở các mục 6, 7 và 8.

## 6. Đánh giá mô hình

Các chỉ số được tính trên cả tập huấn luyện và tập kiểm tra, trừ khi ghi chú khác.

| Chỉ số | Ý nghĩa |
|---|---|
| **AUC** (ROC-AUC) | Xác suất mô hình xếp một hồ sơ Bad có PD cao hơn một hồ sơ Good ngẫu nhiên. 0,5 là ngẫu nhiên, 1,0 là hoàn hảo. |
| **Gini** | `2 × AUC − 1`. Cùng thông tin với AUC nhưng trên thang quen thuộc trong ngân hàng. |
| **KS** | Khoảng cách lớn nhất giữa phân phối tích lũy của Good và Bad. Notebook tính bằng `max(TPR − FPR)` từ đường ROC. |
| **Brier Score** | Sai số bình phương trung bình giữa PD dự báo và nhãn 0/1. Càng thấp càng tốt (tập kiểm tra). |
| **Log Loss** | Hàm mất mát log của PD dự báo, phạt nặng khi dự báo sai mà rất tự tin (tập kiểm tra). |

Notebook không tính Confusion Matrix, Precision, Recall hay F1, vì đây là mô hình xếp hạng và định giá PD, chưa gắn với một ngưỡng cắt cố định.

## 7. Calibration và Model Stability

### Calibration

Discrimination (xếp hạng đúng) và Calibration (PD dự báo khớp với tỷ lệ vỡ nợ thực tế) là hai việc khác nhau. Một mô hình có thể xếp hạng rất tốt nhưng PD lệch hẳn so với thực tế, điều này quan trọng khi PD dùng để tính trích lập hay tổn thất kỳ vọng.

Project **đánh giá** calibration, chưa **áp dụng** phương pháp hiệu chỉnh nào (không có Platt scaling hay isotonic regression). Cách đánh giá:

1. Brier Score và Log Loss trên tập kiểm tra.
2. Chia 300 hồ sơ kiểm tra thành 10 nhóm bằng nhau (mỗi nhóm 30 hồ sơ) theo PD dự báo, rồi so PD dự báo trung bình với tỷ lệ vỡ nợ thực tế của từng nhóm (`calibration_gap = thực tế − dự báo`).
3. Biểu đồ calibration so với đường hiệu chuẩn hoàn hảo, lưu thành `output_calibration_curve.png`.

### Population Stability Index (PSI)

PSI đo mức thay đổi của một phân phối so với phân phối tham chiếu. Notebook lấy tập huấn luyện làm tham chiếu và tập kiểm tra làm so sánh, cho hai đại lượng là điểm số tín dụng và PD dự báo:

- Chia tham chiếu thành 10 nhóm theo phân vị, dùng cùng điểm cắt cho tập so sánh.
- `PSI = Σ (%so_sánh − %tham_chiếu) × ln( (%so_sánh + ε) / (%tham_chiếu + ε) )`, với `ε = 1e-6` để tránh chia cho 0.
- Diễn giải theo code: PSI < 0,10 là ổn định; 0,10 đến dưới 0,25 là cần theo dõi; từ 0,25 trở lên là biến động lớn.

PSI chỉ cho biết phân phối dữ liệu có đổi hay không, nó **không** nói mô hình còn dự báo đúng hay không. Hai việc đó cần theo dõi riêng: PSI cho sự dịch chuyển phân phối, còn AUC/Gini/KS và calibration cho chất lượng dự báo.

## 8. Kết quả dự án

Mọi số liệu dưới đây lấy từ output của notebook và các file `output_*.csv`. Mình đã chạy lại toàn bộ code của notebook và các chỉ số khớp với các file đã lưu.

### 8.1 Tổng hợp chỉ số

| Chỉ số | Huấn luyện | Kiểm tra |
|---|---|---|
| AUC | 0,8238 | 0,8000 |
| Gini | 0,6475 | 0,6000 |
| KS | 0,5231 | 0,5190 |
| Brier Score | – | 0,1583 |
| Log Loss | – | 0,4841 |

- Chênh lệch AUC giữa huấn luyện và kiểm tra là 0,0238, khá nhỏ.
- Brier Score 0,1583 thấp hơn mốc tham chiếu 0,21 của mô hình luôn dự báo đúng tỷ lệ vỡ nợ chung (0,30 × 0,70), tức mô hình có thêm thông tin so với dự báo không phân biệt hồ sơ.
- Điểm số tập kiểm tra từ 424 đến 626, trung bình 521.
- Số biến giữ lại: 16/20.

### 8.2 Phân hạng rủi ro (tập kiểm tra)

| Hạng | Số hồ sơ | Số vỡ nợ | Tỷ lệ vỡ nợ thực tế | PD dự báo TB | Điểm TB | Tổn thất kỳ vọng (giả định) |
|---|---|---|---|---|---|---|
| A (rủi ro thấp nhất) | 60 | 4 | 6,7% | 5,0% | 576,1 | 335.719 |
| B | 57 | 8 | 14,0% | 12,1% | 545,3 | 772.952 |
| C | 59 | 10 | 16,9% | 23,1% | 522,6 | 1.531.363 |
| D | 64 | 28 | 43,8% | 40,8% | 498,7 | 2.934.490 |
| E (rủi ro cao nhất) | 60 | 40 | 66,7% | 66,3% | 466,5 | 4.477.326 |

Tỷ lệ vỡ nợ thực tế tăng đều từ A đến E, tức thứ tự rủi ro đúng. Ở hạng C, PD dự báo (23,1%) cao hơn tỷ lệ thực tế (16,9%); mỗi hạng chỉ có khoảng 60 hồ sơ nên chênh lệch này có thể do nhiễu mẫu. Cột tổn thất kỳ vọng dựa trên LGD và EAD giả định (xem [mục 11](#11-hạn-chế-và-hướng-phát-triển)), chỉ nên đọc để so sánh giữa các hạng.

### 8.3 Phân tích ngưỡng phê duyệt (tập kiểm tra)

| Ngưỡng điểm | Được duyệt | Tỷ lệ duyệt | Tỷ lệ xấu trong nhóm duyệt | Số khoản xấu tránh được |
|---|---|---|---|---|
| 424 | 300 | 100,0% | 30,0% | 0 |
| 467 | 272 | 90,7% | 25,7% | 20 |
| 486 | 240 | 80,0% | 20,8% | 40 |
| 498 | 212 | 70,7% | 17,0% | 54 |
| 509 | 181 | 60,3% | 13,8% | 65 |
| 521 | 150 | 50,0% | 10,7% | 74 |

Chẳng hạn, nếu chỉ duyệt hồ sơ có điểm từ 486, mô hình giữ lại 80% hồ sơ và đưa tỷ lệ xấu từ 30,0% xuống 20,8%, loại được 40 trong 90 khoản vỡ nợ. Bảng này không tối ưu ngưỡng theo lợi nhuận hay chi phí, các ngưỡng chỉ lấy theo phân vị điểm.

### 8.4 Calibration

Brier Score 0,1583, Log Loss 0,4841. Bảng 10 nhóm PD trên tập kiểm tra (mỗi nhóm 30 hồ sơ):

| Nhóm PD dự báo | PD dự báo TB | Tỷ lệ vỡ nợ thực tế | Chênh lệch (thực tế − dự báo) |
|---|---|---|---|
| (0,007; 0,051] | 3,1% | 3,3% | +0,2 điểm % |
| (0,051; 0,090] | 6,8% | 10,0% | +3,2 |
| (0,090; 0,121] | 10,2% | 13,3% | +3,1 |
| (0,121; 0,166] | 14,3% | 13,3% | −1,0 |
| (0,166; 0,239] | 19,6% | 13,3% | −6,3 |
| (0,239; 0,323] | 28,4% | 26,7% | −1,7 |
| (0,323; 0,408] | 37,2% | 40,0% | +2,8 |
| (0,408; 0,511] | 45,5% | 46,7% | +1,1 |
| (0,511; 0,664] | 58,1% | 60,0% | +1,9 |
| (0,664; 0,900] | 74,6% | 73,3% | −1,3 |

![PD Calibration Curve](output_calibration_curve.png)

Đường calibration bám khá sát đường chéo. Độ lệch lớn nhất nằm ở nhóm PD dự báo 16,6%–23,9% (dự báo 19,6% so với thực tế 13,3%). Với 30 hồ sơ mỗi nhóm, mỗi điểm trên biểu đồ chỉ khác nhau vài hồ sơ nên khó kết luận có lệch hệ thống hay không.

### 8.5 PSI

| Đại lượng | PSI | Diễn giải |
|---|---|---|
| Credit Score | 0,0188 | Ổn định |
| Predicted PD | 0,0251 | Ổn định |

![Credit Score Distribution Stability](output_psi_score.png)

PSI thấp ở đây là điều dễ hiểu vì tập huấn luyện và tập kiểm tra được chia ngẫu nhiên từ cùng một bộ dữ liệu. Kết quả cho thấy việc chia tập không làm lệch phân phối điểm, nhưng chưa chứng minh mô hình ổn định theo thời gian (xem mục 11).

## 9. Cấu trúc thư mục

```
A-score-model/
├── PD_Credit_Risk_Scorecard.ipynb   # Notebook chứa toàn bộ quy trình
├── german_credit.csv                # Dữ liệu đầu vào (1.000 hồ sơ, 21 cột)
├── README.md
├── output_iv_table.csv              # IV, số nhóm và mức dự báo của 20 biến
├── output_bin_detail.csv            # Chi tiết từng nhóm: số hồ sơ, số Bad, bad rate, WoE
├── output_scorecard.csv             # Bảng điểm: biến, nhóm, WoE, hệ số, điểm
├── output_risk_grades.csv           # Phân hạng rủi ro A-E trên tập kiểm tra
├── output_summary.csv               # Chỉ số tổng hợp của mô hình
├── output_calibration.csv           # Bảng calibration theo 10 nhóm PD
├── output_calibration_curve.png     # Biểu đồ calibration
├── output_psi_summary.csv           # PSI của điểm số và PD
├── output_psi_detail.csv            # Chi tiết PSI theo từng nhóm
└── output_psi_score.png             # So sánh phân phối điểm huấn luyện/kiểm tra
```

## 10. Hạn chế và hướng phát triển

**Hạn chế của project hiện tại**

- **Dữ liệu nhỏ và chỉ một lần chia tập.** Tập kiểm tra có 300 hồ sơ (90 vỡ nợ). Chưa có cross-validation hay khoảng tin cậy cho AUC/KS, và các nhóm calibration chỉ có 30 hồ sơ.
- **Chưa có kiểm định ngoài thời gian (Out-of-Time).** Bộ dữ liệu không có biến thời gian. PSI trong project chỉ so sánh hai phần chia ngẫu nhiên của cùng một mẫu, nên không phản ánh sự dịch chuyển theo thời gian.
- **Calibration mới dừng ở bước đánh giá**, chưa áp dụng phương pháp hiệu chỉnh nào.
- **Phân nhóm bằng phân vị**, chưa kiểm tra tính đơn điệu của WoE và chưa gộp nhóm theo số lượng tối thiểu. Biến `purpose` có 10 nhóm, một số nhóm có thể rất ít quan sát.
- **Chưa kiểm tra đa cộng tuyến** giữa các biến WoE. Hệ số của `job` dương (+0,4536) trong khi 15 biến còn lại âm, và `installment_rate` có hệ số lớn (−1,3393) dù IV chỉ 0,0326. Cả hai dấu hiệu này cần được xem xét trước khi dùng mô hình thực tế.
- **Biến nhạy cảm.** Mô hình giữ `personal_status_sex`, `foreign_worker` và `age`. Trong thực tế, việc dùng các biến này có thể bị hạn chế bởi quy định về công bằng trong cho vay; project chưa đánh giá khía cạnh này.
- **Tổn thất kỳ vọng chỉ mang tính minh họa.** `LGD = 0,45` và `EAD = 250.000` là giả định.
- Không có Confusion Matrix, Precision/Recall/F1, và chưa chọn ngưỡng phê duyệt theo chi phí hoặc lợi nhuận.


## 11. Tác giả

**duongminh975** – [github.com/duongminh975](https://github.com/duongminh975)

Project được thực hiện để nghiên cứu và thực hành quy trình xây dựng Credit Risk Scorecard. Dữ liệu là bộ dữ liệu công khai, và kết quả không dùng để ra quyết định cấp tín dụng thực tế.
