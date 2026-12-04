# Ghi chú làm việc · RSD DH04 v1.4

Tài liệu này không thuộc bản RSD. Nó lưu các quyết định đã chốt và các thiết kế do người viết tự quyết, cần người dùng xác nhận.

## Quyết định đã chốt với người dùng (11/11/2026)

| Mã | Câu hỏi | Trả lời | Tác động |
|---|---|---|---|
| Q0 | Màn cần viết | DH04 · Tra cứu dịch vụ và bảng giá, viết mới từ danh sách màn; bàn giao MD + PNG trong ZIP theo `BOI-CANH-DU-AN.md` | Toàn bộ tài liệu |
| Q1 | Đầu vào của Giá áp dụng | Khoảng ngày (từ–đến) + số khách người lớn. Không tính trẻ em ở DH04; giá trẻ em xem trong DH05, tính đầy đủ ở KD06.3 | L2.1, R03, R04, AC07–AC13, W02, W03 |
| Q2 | Hiển thị giá khác loại tiền | Giữ loại tiền gốc, không quy đổi | R07, AC15 |
| Q3 | Xem thêm dịch vụ bị ẩn | Mọi vai trò bật được công tắc | L1.3, R01, AC06, W10 |

## Thiết kế do người viết tự quyết, cần xác nhận (đã chấp nhận theo Q3, 12/11/2026; riêng mục 4 thay bằng Q11)

1. **Hợp đồng “còn hiệu lực” cho bộ lọc mặc định** = có ngày kết thúc từ hôm nay trở đi, gồm cả hợp đồng kỳ sau chưa bắt đầu (R01). Xét theo hôm nay, không theo ngày sử dụng, để dịch vụ thiếu hợp đồng cho ngày đi vẫn hiện kèm chỉ báo.
2. **Dịch vụ tính theo đêm** khi căn cứ tính có đơn vị đêm; còn lại tính theo ngày, tính cả hai đầu khoảng (R03). Chỉ dịch vụ tính theo đêm có tổng tiền.
3. **Dòng giá chính** trong ô Giá áp dụng là dòng có căn cứ trùng đơn vị tính, thứ tự nhỏ nhất; thêm giường, trẻ em, phụ thu không vào ô (R04). Nhiều hạng phòng khi chưa lọc: hiện mức thấp nhất kèm “+ n hạng khác”.
4. **Phụ thu cộng thêm** hiện thành dòng riêng, không cộng vào giá và tổng (R06). Phụ thu thay thế thì thay giá của ngày đó. *(Thay ở v1.4: Q11 cho DH04 tính phụ thu; Cộng dồn nay cộng vào giá và tổng, dòng tím chỉ để giải thích.)*
5. **Không hiện tổng** khi có phần thiếu; vẫn hiện phần có giá (R08).
6. **Khoảng tối đa 31 ngày**; số khách 1–999 (E2.1).
7. **Bảng trượt mở mặc định ở tab Bảng giá và phụ thu** (không phải tab Thông tin như thứ tự DH05), vì đây là màn tra giá.
8. **Chip loại dịch vụ thay cho bộ chọn Loại dịch vụ** (một thao tác một chỗ bấm).
9. **Sắp xếp mặc định NCC, dịch vụ**; thêm Giá thấp → cao, Giá cao → thấp, Hợp đồng hết hạn sớm nhất. Sắp theo giá nhóm theo loại tiền, VND trước.
10. **Ghi bộ lọc, ngày, số khách vào đường dẫn** để chia sẻ (R09).
11. **Kế toán không có quyền xem DH04 mặc định** (nguồn không ghi Kế toán); Quản trị cấp ở QT02 nếu cần.
12. **Kiểm tra dữ liệu cũ của bảng trượt** khi chuyển tab, đổi hợp đồng, chuyển dịch vụ và mỗi 60 giây (E3.1, W15).
13. **Phân trang 50 dòng**; tính giá sau khi ngừng gõ 400 ms.
14. **Không có xuất Excel** (nguồn không yêu cầu).
15. **Hợp đồng kế tiếp trên cột Hợp đồng.** Hợp đồng hiện hành theo R01 của RSD DH02; riêng DH04, khi hợp đồng hiện hành đã hết hạn mà có hợp đồng kế tiếp thì hiện hợp đồng kế tiếp “từ dd/mm/yyyy” và Giá từ theo hợp đồng đó (R02). Ngưỡng Sắp hết hạn 30 ngày đã chốt ở RSD DH02.

## Thay đổi cần làm ở màn khác

- **(Đã làm 11/11/2026, dùng danh mục điểm đến thay cho tỉnh, thành)** **DH03.1.** Trường Địa điểm của NCC đã có ở RSD DH02 (chữ tự do, tối đa 100 ký tự). Đề nghị chọn từ danh sách tỉnh, thành (có giá trị Toàn quốc) để bộ lọc Địa điểm của DH04 không bị trùng do cách viết khác nhau.
- **DH03.3 và DH05.** Nhận tham số mở thẳng: ID NCC, ID dịch vụ, ID hợp đồng, tab; mở bảng trượt DH05 ở chế độ sửa. Hiện banner “Mở từ Tra cứu dịch vụ và bảng giá” kèm liên kết Về Tra cứu dịch vụ (W08).
- **DH03.2.** Nhận tham số mở thẳng tới bảng trượt của một hợp đồng (liên kết Xem hợp đồng và chính sách); Kinh doanh xem ở chế độ chỉ đọc.
- **(Đã làm 11/11/2026: DH03 dẫn sang mục 2.5 của DH04)** **DH05 (bảng trượt).** Thêm chế độ chỉ xem (không ô nhập, không Lưu, có nhãn Chỉ xem) và ô Giá áp dụng tô xanh ô được dùng khi mở từ DH04 có ngày, số khách. Mỗi dịch vụ cần số phiên bản để phát hiện dữ liệu cũ (E3.1).
- **(Đã làm 11/11/2026: cờ theo đêm của đơn vị tính, R14 của DH03)** **DH05.2.** Căn cứ tính cần phân biệt được đơn vị “đêm” để DH04 tính theo đêm (R03).
- **QT02.** Quyền xem DH04 cho Điều hành và Kinh doanh; tùy chọn cho Kế toán.
- **Quản trị.** Cấu hình ngưỡng Sắp hết hạn của hợp đồng (dùng chung DH02, DH03, DH04); danh mục hạng phòng, loại dịch vụ.
- **Danh sách màn (DH04).** Có thể ghi thêm: khoảng ngày (không chỉ một ngày), số khách là người lớn, giữ loại tiền gốc, công tắc xem thêm cho mọi vai trò.

## Kiểm tra đã thực hiện

- `wireframes-src/check-rsd.js --final` (bản Node; máy không có Python): 30 tham chiếu ảnh, 15 mã W, không lỗi bảng hay đường dẫn, không còn nhãn chưa chốt. Mọi bước ở mục 3 có mã W; mọi mục con có ngoại lệ mã E.
- Đã xem trực quan 13/15 ảnh (W02–W13, W15). W01 và W14 chưa mở riêng; W01 cùng bố cục và dữ liệu với W12 (trừ thanh nhập), W14 là khung lỗi đơn giản giống DH07.
- Đã sửa sau khi xem: khung giá từng đêm ở W03 che ô giá và tràn mép phải; danh sách hợp đồng ở W07 đè lên ô chọn.
- Số liệu đã đối chiếu: chip W01 128 = 46 + 22 + 25 + 18 + 7 + 10; W10 141 = 51 + 24 + 28 + 19 + 8 + 11 (13 dịch vụ ẩn); W11 4 = 3 + 1; W04 3. Deluxe Garden View 2.800.000 × 2 + 2.400.000 + 3.500.000 = 11.500.000 ₫ (W02, W03, W05, W15); Superior 2.300.000 × 2 + 2.000.000 + 3.000.000 = 9.600.000 ₫. 18/12/2026 là thứ Sáu; 18/12 – 22/12 là 4 đêm, 5 ngày. Vị trí 6 / 128 khớp thứ tự dòng ở W02, W09.
- ZIP `docs/rsd/DH04-RSD-v1.0.zip` (RSD, `wireframes/` gồm 15 PNG và `index.html`) đã được giải nén thử và chạy lại `check-rsd --final`: mọi ảnh mở được.
- Đã đối chiếu với RSD DH02: định nghĩa Hợp đồng hiện hành (R01), ngưỡng 30 ngày, trường Địa điểm, nhãn Ngừng sử dụng.
- v1.1 (12/11/2026, chuyển sang khung 6 mục, không đổi nghiệp vụ): `indent-images.js`, `sync-md.js`, `check-rsd.js --final` bản mới của skill; 15 ảnh, 15 mã W, mỗi ảnh nhúng một lần, không cảnh báo. Tập ảnh và tập mã L, E, R, AC giống hệt v1.0. Mục 2.1–2.5 giữ số cũ, nên các dẫn chiếu “mục 2.5” từ RSD DH03 vẫn đúng.

## Thống nhất 4 RSD DH01–DH04 (11/11/2026)

Sau khi rà chồng chéo giữa bốn RSD, các điểm dưới đã được sửa thẳng trong RSD (không đổi số phiên bản). Bản trước khi sửa và ZIP cũ ở `docs/rsd/_backup-20261111-truoc-thong-nhat-DH01-DH04/`.

| # | Điểm | Chốt | Nơi sửa |
|---|---|---|---|
| 1 | Kỳ hiệu lực chồng lấn | Chặn (theo Q2 của DH03); bỏ câu “chỉ cảnh báo” và cách chọn khi chồng lấn | DH02 R01; DH04 R02 |
| 2 | Hợp đồng hiện hành và hợp đồng mặc định khi xem giá | Giữ định nghĩa **hợp đồng hiện hành** của DH02 R01 (hết hạn thì lấy hợp đồng hết hạn gần nhất). Thêm khái niệm **hợp đồng để xem giá**: chứa hôm nay → bắt đầu sớm nhất sau hôm nay → hợp đồng hiện hành. DH03.3 (ô chọn mặc định, số trên tab) và DH04 (cột Hợp đồng, Giá từ, bộ lọc Loại tiền) dùng chung. Việc 1 ở DH03 R03 đổi điều kiện thành “không có hợp đồng chứa hôm nay”. **Do người viết tự chọn, cần xác nhận** | DH02 R01; DH03 2.2, 2.4, L5.1, R03; DH04 2.2, L3.1, R02, R05, R07 |
| 3 | Nhãn “Hợp đồng hết hạn” ở DH04 khác nghĩa “Hết hạn” của DH02 | Đổi thành **Không còn hợp đồng**, ghi rõ khác biệt | DH04 2.4; W10 |
| 4 | Sắp hết hạn ở DH04 | Theo R01 của DH02: 0 ≤ n ≤ N và chưa có hợp đồng kế tiếp; có hợp đồng kế tiếp thì ghi “HĐ kế tiếp từ dd/mm”. Ví dụ Hải Vân (HVT-2027 nối tiếp) sửa lại | DH04 2.2, 2.4, AC02; W01, W02, W04, W10… (dựng lại 15 ảnh) |
| 5 | DH05 chỉ xem mở từ DH04 đặc tả hai lần | Chỉ DH04 mục 2.5 đặc tả; DH03 L6.1, L7.1, 2.5 dẫn sang | DH03 |
| 6 | Hai công thức Giá từ | Một công thức ở DH03 R14: giá nhỏ nhất của **dòng chính** (căn cứ tính trùng căn cứ mặc định theo đơn vị tính), mọi mùa, mọi loại ngày; DH04 R04, R05 dẫn về | DH03 R14, L5.1; DH04 R04, R05 |
| 7 | Tính theo đêm | Cờ “theo đêm” của đơn vị tính ở QT05 (DH03 R14, R21); DH04 R03 dẫn về | DH03 R14, R21; DH04 R03 |
| 8 | Địa điểm NCC | Chọn từ **danh mục địa điểm (điểm đến, có Toàn quốc)** do Quản trị quản lý, thay chữ tự do. Dùng điểm đến (Hạ Long, Sa Pa, Hội An…) thay cho tỉnh, thành để khớp dữ liệu trên hình. **Cần xác nhận** | DH02 R07, R10; DH03 5.2, R21, W01 (gợi ý ô); DH04 2.3, R11 |
| 9 | Nút hộp thoại ngừng sử dụng NCC | “Giữ đang dùng” ở cả DH02 và DH03 | DH02 L2.2, AC19, 8.3; W07, W11 |
| 10 | Chủ sở hữu danh mục Loại dịch vụ (QT05) | Quản trị hệ thống, Điều hành | DH01 R11; DH03 R21; DH04 R11 |
| 11 | Banner Về Tra cứu dịch vụ | Nằm trong bảng trượt DH05 chế độ sửa (khớp W08 của DH04) | DH03 1.2 |
| 12 | Nguồn lịch sử cho phép sử dụng | Thêm hàng loạt, Hoàn tác, nhập NCC từ Excel ở DH02 | DH03 R20 |
| 13 | Sự kiện lưu email ở DH03 | Thiếu email không thuộc Cần xử lý của DH02 | DH03 R03 |
| 14 | Ngưỡng Sắp hết hạn | Khai ở DH02 R10; DH03 R21, DH04 R11 ghi dẫn chiếu | DH03, DH04 |
| 15 | Mã NCC khi nhập Excel | DH02 R07 ghi cấp mã `NCC-NNNN` theo R19 của DH03 | DH02 R07 |

Kiểm tra sau khi sửa: DH03 dựng lại từ `wireframes-src/rsd-src.md` bằng `expand-md.js`; dựng lại ảnh DH02 (W07, W11), DH03 (48 ảnh), DH04 (15 ảnh); `check-rsd.js --final` đạt cho cả bốn RSD; đã xem W07 của DH02, W01 và W10 của DH04; đóng lại bốn ZIP và giải nén thử ZIP DH04.

## Cập nhật v1.2 (12/11/2026) · sửa sau rà soát mâu thuẫn giữa các RSD

Tệp mới `RSD-DH04-Tra-cuu-dich-vu-va-bang-gia-v1.2.md`, đã xóa bản v1.1. Không thêm mã mới.

- **L1.1.** Cột Giá từ theo “hợp đồng để xem giá” (R02), thay “hợp đồng hiện hành”.
- **R06, 5.1.** Kiểu kết hợp phụ thu gọi đúng như RSD DH03 R15: Cộng dồn, Thay thế (bỏ “cộng thêm”). Mục 4 ở trên (quyết định người viết, 11/11) vẫn đúng về nghĩa.
- **E3.7 bỏ.** RSD DH03 bắt buộc khai ngày cuối tuần khi hợp đồng có mùa tách (mục 5.2; R11 điền sẵn Thứ Bảy, Chủ nhật) nên trường hợp này không xảy ra. Mã E3.7 không dùng lại; R11 (Cấu hình phụ thuộc) sửa cột Khi thiếu.
- **R04.** Dẫn trường Thứ tự của dòng giá mới thêm ở RSD DH03 R14, mục 5.2 (vị trí dòng trong lưới DH05.2).
- **Nguồn nghiệp vụ.** Dẫn RSD DH02 v1.2, DH03 v1.2.
- **Hình.** `screens-dh04.js`: bảng Phụ thu trong bảng trượt đổi tiêu đề cột “Cách áp” thành “Kết hợp”, giá trị “Cộng thêm” thành “Cộng dồn”; dựng lại W05, W07, W08, W09, W15; đã xem W05. Chạy `sync-md.js`, `indent-images.js`.
- **Kiểm tra.** `node wireframes-src/check-rsd.js RSD-DH04-Tra-cuu-dich-vu-va-bang-gia-v1.2.md --final`: 15 tham chiếu ảnh, 15 mã W, không lỗi.

## Cập nhật v1.3 (12/11/2026) · rà soát mâu thuẫn lần ba

Tệp mới `RSD-DH04-Tra-cuu-dich-vu-va-bang-gia-v1.3.md`, đã xóa bản v1.2 (đổi tên bằng `mv`). Không thêm mã mới, không dựng lại hình.

- **R04, E2.10 (quyết định người dùng 12/11/2026).** Thứ tự chỉ áp trong cùng hạng phòng; khác hạng phòng giữ cách hiện mức thấp nhất kèm “+ n hạng khác” (mục 3 ở trên). Khớp RSD DH03 v1.4 R14.
- **R04, E2.7.** RSD DH03 mục 5.2 bắt buộc khai khoảng số khách (mặc định 1 – không giới hạn), nên bỏ trường hợp “dòng giá không khai khoảng số khách”; thay bằng khoảng mặc định 1 – không giới hạn áp cho mọi số khách.
- **Loại tiền gốc (mục quyết định 11/11/2026 ở đầu tài liệu, 1.1).** “Loại tiền gốc của hợp đồng” sửa thành “của dòng giá”, khớp RSD DH03 R14 và R07 của DH04 (BOI-CANH đã chốt theo dòng giá).
- **Mục 2.6.** Số chữ số thập phân theo loại tiền (RSD QT05 R11): VND, JPY 0; ngoại tệ khác 2.
- **R11.** Chủ sở hữu Loại dịch vụ, Địa điểm, Hạng phòng là Điều hành (RSD QT05 mục 1.5).
- **Nguồn nghiệp vụ.** Dẫn DH02 v1.3, DH03 v1.4, QT05 v1.2.
- **Kiểm tra.** `node wireframes-src/check-rsd.js RSD-DH04-Tra-cuu-dich-vu-va-bang-gia-v1.3.md --final`: 15 tham chiếu ảnh, 15 mã W, không lỗi.

## Cập nhật 12/11/2026 theo quyết định phase coding

Tệp mới `RSD-DH04-Tra-cuu-dich-vu-va-bang-gia-v1.4.md` (đổi tên bằng `git mv`). Nguồn: `docs/QUYET-DINH-PHASE-CODING.md`, `docs/rsd/BOI-CANH-DU-AN.md`. Không đổi số hiệu L, E, R, W, AC; không thêm mã mới.

**Thay đổi**

- **Q11, Q15.** DH04 dùng bộ tính giá dùng chung với KD02, KD06, có tính phụ thu (1.3, R06). Phụ thu Cộng dồn nay cộng vào giá của các ngày áp dụng (khoảng giá, tổng, khung ⓘ); dòng tím giữ lại để giải thích. Nhiều phụ thu cùng áp: Thay thế lấy mức cao nhất, rồi cộng mọi Cộng dồn. L2.1 bước 2 và AC10 sửa theo (Bay Pearl: 210 USD /khách cho 18/12 – 19/12, 240 USD /khách cho 20/12 – 22/12, hiện “210 – 240 USD /khách”).
- **Q12, Q14.** R04, R06: đầu vào DH04 vẫn chỉ là khoảng ngày và số khách người lớn (quyết định 11/11/2026), nên ô Giá áp dụng không tính trẻ em, phòng đơn; bảng trượt hiện giá trẻ em theo nhóm tuổi của hợp đồng của chính dòng giá và phụ thu phòng đơn đã khai; ghi công thức phòng đơn.
- **Q1, Q25.** Mục 1.4 thành bảng quyền mặc định theo vai trò (phần × thao tác), thêm cột Quản trị (xem được DH04), cấu hình ở QT02. R10 sửa theo. L3.4: điều khoản thanh toán ở DH03.2 chỉ hiện với người có quyền Xem thông tin thanh toán NCC (RSD DH03 v1.5 R04). E5.1 nói theo quyền thay vì “Kinh doanh (xem)”.
- **U5.** Trường chỉ đọc hiện dạng chữ (2.5, 2.6, L3.1 bước 2).
- **K6.** “ngừng sử dụng”, “cho phép sử dụng” đổi thành Ngừng dùng, Đang dùng trong thân RSD; tên công tắc lọc thành “Gồm cả ngừng dùng, hết hạn”.
- **Q6.** R01 ghi chỉ báo hợp đồng tính lúc đọc.

**Tự đơn giản hóa giao diện (U6):** không có.

**Giữ nguyên, đã rà:** “Thử lại” ở E1.1, E2.9, E3.5, AC23 là thử lại khi lỗi tải hoặc lỗi tính giá của chính màn, không phải tác động chéo module (Q5). “Kênh nội bộ” ở E5.2 là liên lạc ngoài hệ thống, không phải email nội bộ. E3.1 (banner dữ liệu cũ, nút Tải lại) đã khớp Q8. Màn không có hộp thoại nên không chạm U2.

**Hình chưa cập nhật** (ghi chú ngay dưới hình): W01, W10 (công tắc “Gồm cả ngừng sử dụng, hết hạn”; W10 còn chỉ báo “ngừng sử dụng”); W02 (Bay Pearl chưa tính phụ thu); W06 (viền nét đứt, ô “Cho phép sử dụng”); W08 (công tắc “Cho phép sử dụng” ở phần đầu DH03). Thanh lọc ở các hình danh sách khác (W02–W04, W09, W11–W14, nền của W05, W07, W15) cũng còn chữ “ngừng sử dụng”, không ghi chú riêng. Chú thích ảnh W10 trong RSD đã đổi sang “ngừng dùng” nhưng `wireframes-src/captions.js` chưa sửa.

**Câu hỏi cho người dùng**

1. **Phụ thu khác căn cứ với giá (R06, AC10).** Q11 cho DH04 tính phụ thu, nhưng DH04 hiện giá đơn vị (mỗi phòng mỗi đêm, mỗi khách) và không có số phòng. Đã viết: phụ thu Cộng dồn cộng vào giá của ngày đó. Khi phụ thu theo khách mà giá theo phòng (hoặc ngược lại) thì không cộng thẳng được vào giá đơn vị nếu không biết số phòng. Cần chốt: DH04 cộng phụ thu chỉ khi cùng căn cứ (khác căn cứ thì chỉ hiện dòng tím), hay thêm ô số phòng.
2. **Đầu vào trẻ em, phòng đơn ở DH04 (R04).** Quyết định 11/11/2026 chỉ cho nhập số khách người lớn; Q11, Q12, Q14 nói bộ tính giá dùng chung cho DH04. Đã giữ đầu vào cũ, chỉ hiện giá trẻ em và phụ thu phòng đơn trong bảng trượt. Nếu muốn DH04 tính cả trẻ em (nhập tuổi từng trẻ) và phòng đơn thì là thay đổi luồng, cần thêm ô nhập.
3. **Số trong AC10.** 210 → 240 USD /khách là suy từ R05 (giá theo ngày khác nhau thì hiện khoảng thấp – cao). Cần xác nhận cách hiển thị này với dịch vụ “khách/chuyến”.


## Dịch vụ đi kèm 12/11/2026

Sửa tại chỗ `RSD-DH04-Tra-cuu-dich-vu-va-bang-gia-v1.4.md`, dòng “Thay đổi ở v1.4 (bổ sung 12/11/2026 · dịch vụ đi kèm)”. Thêm E1.8, E3.8 (E3.7 không dùng lại), R12, AC26–AC29.

**Lựa chọn hiển thị (tự quyết):** dịch vụ đi kèm **không đứng riêng** trong danh sách (không dòng, không tính chip, số dòng, sắp xếp); dòng dịch vụ chính ghi “+ n dịch vụ đi kèm” (một đi kèm thì ghi tên); tìm theo tên đi kèm thì hiện dòng dịch vụ chính. Không chọn cách hiện dòng riêng có nhãn “Đi kèm <dịch vụ chính>” vì đi kèm không chọn riêng ở KD06, DH08 và người dùng tra giá theo dịch vụ chính.

**Bảng trượt:** khối Dịch vụ đi kèm cuối tab Bảng giá, giá theo mùa của hợp đồng đang chọn; khi đã nhập ngày có Giá áp dụng của đi kèm (cùng hợp đồng áp dụng của dịch vụ chính, theo đêm nếu đơn vị theo đêm). Ô Giá áp dụng trên danh sách không cộng giá đi kèm vì số lượng đi kèm do KD06 chọn. Đường dẫn mang ID đi kèm mở bảng trượt của dịch vụ chính (E3.8).

**Hình chưa cập nhật:** W05 (khối Dịch vụ đi kèm).

**Kiểm tra.** `check-rsd.py`: 15 ảnh, 15 mã W, không lỗi.

## Quyết định rà soát 13/11/2026

- **Quyết định rà soát 13/11/2026 (Q-RS03).** Bỏ trường Thứ tự của dòng giá; trong cùng hạng phòng tối đa một dòng chính khớp vì DH03 chặn chồng lấn. Sửa đầu tài liệu, R04 (bullet Dòng giá chính), E2.10, 5.1.
- **Quyết định rà soát 13/11/2026 (Q-RS27).** Ô Số khách là một số; dòng căn cứ khách, phòng hiểu là người lớn, dòng căn cứ đoàn, đơn vị dịch vụ hiểu là tổng khách gồm trẻ em. DH04 không nhập trẻ em nên không đổi kết quả; không thêm AC (không quan sát được khác biệt ở DH04, khác biệt kiểm ở RSD KD06 AC101). Sửa R04, 5.2.
- **Quyết định rà soát 13/11/2026 (Q-RS04).** Phụ thu Thay thế cùng căn cứ với dòng giá (chặn ở DH03), nên so mức trực tiếp. Sửa R06.
- **Quyết định rà soát 13/11/2026 (Q-RS02, Q-RS05).** Bảng trượt hiện giá trẻ em là đơn giá; ô trống ở dòng căn cứ đoàn, đơn vị dịch vụ không phải thiếu giá. Sửa R04.
- **Quyết định rà soát 13/11/2026 · người dùng trả lời (Q-RS02).** Ô trẻ em ở dòng căn cứ đoàn, đơn vị dịch vụ bị khóa ở DH03, nên bảng trượt luôn hiện ô trống, không thiếu giá. Sửa đầu tài liệu, R04.

## Cách hiểu đã chọn khi làm ticket 22 (16/11/2026)

Theo quy tắc “tài liệu chưa rõ hoặc vênh nhau” (người dùng chốt 16/11/2026), các điểm dưới được chọn để mọi câu của RSD cùng đúng:

1. **Hợp đồng mở mặc định của bảng trượt khi đã tính giá (L3.1).** Là hợp đồng chứa ngày (đêm) đầu tiên của khoảng đã nhập; không có thì là hợp đồng để xem giá (R02). Chưa tính giá thì là hợp đồng để xem giá.
2. **Hợp đồng chọn trong bảng trượt chỉ phủ một phần khoảng ngày (L3.3, AC16).** Ô Giá áp dụng vẫn là giá của danh sách (mỗi ngày theo hợp đồng chứa ngày đó, R02), chỉ tô xanh các ô của hợp đồng đang chọn. Câu “Hợp đồng này không áp dụng cho …” chỉ hiện khi hợp đồng đang chọn không chứa ngày nào trong khoảng; khi đó không tô ô nào và khối Dịch vụ đi kèm không có Giá áp dụng.
3. **Về Tra cứu dịch vụ (L4.2, R09).** Mở lại đúng đường dẫn DH04 lúc bấm Sửa trong hồ sơ NCC (ngày, số khách, tìm kiếm, bộ lọc, chip, công tắc, sắp xếp, trang, bảng trượt đang mở), giống nút quay lại của trình duyệt; vị trí cuộn trả lại một lần. Ngữ cảnh giữ trong phiên trình duyệt.
4. **Cỡ bảng trượt.** 1100 px theo CGD K5.03 (DH05 cùng cỡ ở DH03 và DH04), thay 760 px của mục 2.6.
5. **Giá trẻ em ở dòng căn cứ đoàn, đơn vị dịch vụ (R04, Q-RS02).** Bảng trượt vẫn hiện dòng nhóm tuổi nhưng ô để trống (không “—”, không thiếu giá); dòng căn cứ khách, phòng chưa có giá trẻ em hiện “—”.
6. **Phụ thu phòng đơn kèm công thức (R04, R06, Q14).** Mỗi dòng giá của dịch vụ lưu trú có một dòng “Phòng đơn” trong bảng phụ thu: Không áp dụng → “Đã gồm trong giá phòng”; Trọn gói → giá theo từng mùa và “Giá phòng đơn = giá phòng đơn trọn gói”; Phụ thu thêm → mức, căn cứ và “Giá phòng đơn = giá phòng + phụ thu phòng đơn”. *(Sửa 16/11/2026, rà soát code 22-29-36: cách hiểu cũ “phần vượt nửa giá phòng đôi không hiện” trái chữ R06, Q14 “chỉ để hiển thị, không dùng để tính”.)* Với Trọn gói và Phụ thu thêm, dòng Phòng đơn hiện thêm “Phần vượt nửa giá phòng đôi (chỉ để hiển thị)” theo từng mùa, loại ngày của dòng giá: giá phòng đơn của mùa trừ nửa giá phòng đôi của mùa đó (làm tròn half-up theo loại tiền), ví dụ phòng 1.600.000 ₫, phụ thu phòng đơn 500.000 ₫ → 1.300.000 ₫. Số này không vào Giá áp dụng hay tổng nào. Không áp dụng (giá đã theo phòng) thì không có dòng này.
7. **Kiểm tra dữ liệu cũ (E3.1).** Bảng trượt so phiên bản của dịch vụ, hợp đồng đang chọn, bảng giá của dịch vụ trong hợp đồng đó và của từng dịch vụ đi kèm; banner nêu người lưu gần nhất trong các phần đã đổi. Đổi hợp đồng, chuyển dịch vụ là một lần đọc mới nên không cần banner.
8. **Giá áp dụng của đi kèm khi lọc hạng phòng (R12).** R12 chọn “dòng giá chính của đi kèm theo số khách đã nhập”, không nhắc hạng phòng; dòng giá của đi kèm (Giường phụ) không có hạng phòng. Nên bộ lọc Hạng phòng của danh sách chỉ thu hẹp dòng giá của dịch vụ chính; giá áp dụng của đi kèm vẫn tính trên mọi dòng giá chính của đi kèm.
9. **Dịch vụ hoặc NCC vừa Ngừng dùng khi bảng trượt mở (E3.2).** Bảng trượt so cả phần Đang dùng của NCC (phiên bản và thời điểm đổi của NCC). Khi lần kiểm thấy dịch vụ hoặc NCC đã chuyển Ngừng dùng so với lúc đọc, banner E3.1 ghi thêm “Dịch vụ đã ngừng dùng từ dd/mm/yyyy” (ngày nghiệp vụ của lần lưu chuyển Ngừng dùng); câu dùng cho cả dịch vụ và NCC như RSD viết.
10. **Quay về khi dịch vụ ra khỏi bộ lọc (E4.4).** Khi về DH04 bằng “Về Tra cứu dịch vụ” mà đường dẫn có bảng trượt đang mở, danh sách trả thêm dịch vụ đó còn nằm trong kết quả lọc (mọi trang) hay không. Không còn thì bảng trượt không mở lại, đường dẫn bỏ dịch vụ, thông báo ngắn “Dịch vụ … không còn khớp bộ lọc” kèm nút Xem dịch vụ mở bảng trượt của dịch vụ đó. Còn khớp thì mở lại như cũ.

**19/11/2026 · ticket 92 (cách hiểu đã chọn).**
11. **Nhớ bộ lọc (1.2, CGD U3.02).** “Mở DH04 với bộ lọc, ngày sử dụng và số khách lần trước trong phiên” làm theo U3.02: ngày sử dụng, số khách, chip loại dịch vụ, Địa điểm, Hạng phòng, Loại tiền, công tắc Gồm cả ngừng dùng, hết hạn và sắp xếp nhớ trên máy chủ theo tài khoản, còn sau khi đăng xuất; ô tìm, trang và bảng trượt không nhớ. Sắp xếp luôn ghi trên URL (`?sort=SUPPLIER`), nên `/services` không tham số là mở từ menu. Ngày đã nhớ dù đã qua vẫn áp như người dùng nhập (thanh Tính giá cho nhập ngày bất kỳ).

**02/12/2026 · người dùng chốt (bố cục danh sách).**
12. **Chip loại dịch vụ thành bộ lọc “Loại dịch vụ”** (ngoại lệ 2.3, CGD K1.02). Hàng chip loại dịch vụ (một chip mỗi loại trong danh mục, dễ chiếm hai dòng) bỏ khỏi trên bảng; thay bằng bộ lọc chọn một “Loại dịch vụ” trên thanh công cụ, đứng sau ô tìm, mỗi lựa chọn (cả “Tất cả”) kèm số đếm như chip cũ (“–” khi tải lỗi). Tham số URL và giá trị nhớ không đổi (`type`). “Xóa bộ lọc” bỏ cả Loại dịch vụ. Ô Sắp xếp chuyển lên đầu phải thanh công cụ, cạnh nút Dạng xem.
