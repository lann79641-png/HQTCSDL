# 🦁 Hệ thống CSDL Quản lý động vật – Vườn thú Hà Nội

![Oracle](https://img.shields.io/badge/Oracle-19c-F80000?logo=oracle&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-10%20truy%20v%E1%BA%A5n-4479A1)
![PL/SQL](https://img.shields.io/badge/PL%2FSQL-12%20kh%E1%BB%91i%20l%E1%BB%87nh-orange)
![RMAN](https://img.shields.io/badge/Backup-RMAN-informational)
![Normalization](https://img.shields.io/badge/Chu%E1%BA%A9n%20h%C3%B3a-3NF-success)

> **Bài tập lớn học phần Hệ quản trị cơ sở dữ liệu** – Học viện Ngân hàng (Khoa Công nghệ thông tin & Kinh tế số)
> Nhóm 11 · Lớp học phần 251MIS07A01 · GVHD: Th.S Nguyễn Thị Thu Trang · 12/2025

---

## 📌 Mục lục

1. [Giới thiệu](#-giới-thiệu)
2. [Phạm vi nghiệp vụ](#-phạm-vi-nghiệp-vụ)
3. [Thiết kế cơ sở dữ liệu](#-thiết-kế-cơ-sở-dữ-liệu)
4. [Triển khai trên Oracle](#-triển-khai-trên-oracle)
5. [Truy vấn nghiệp vụ SQL & PL/SQL](#-truy-vấn-nghiệp-vụ-sql--plsql)
6. [Quản lý người dùng & phân quyền](#-quản-lý-người-dùng--phân-quyền)
7. [Chiến lược sao lưu & phục hồi](#-chiến-lược-sao-lưu--phục-hồi)
8. [Công nghệ sử dụng](#-công-nghệ-sử-dụng)
9. [Thành viên nhóm](#-thành-viên-nhóm)

---

## 🧭 Giới thiệu

Vườn thú không chỉ là nơi trưng bày mà còn tham gia giáo dục, nghiên cứu và bảo tồn đa dạng sinh học. Tuy nhiên dữ liệu về từng cá thể động vật thường được ghi rời rạc trên giấy tờ hoặc tệp thủ công, dễ sai sót, khó tổng hợp và khó phục vụ ra quyết định.

Dự án xây dựng **cơ sở dữ liệu tập trung trên Oracle** cho việc quản lý động vật tại Vườn thú Hà Nội, đi qua toàn bộ vòng đời của một hệ CSDL:

`Phân tích nghiệp vụ → Thiết kế mức khái niệm/logic/vật lý → Cài đặt trên Oracle → Truy vấn SQL & PL/SQL → Phân quyền người dùng → Sao lưu & phục hồi`

## 🧩 Phạm vi nghiệp vụ

| Nghiệp vụ | Nội dung quản lý |
| --- | --- |
| **Quản lý động vật** | Hồ sơ từng cá thể: nguồn gốc, ngày nhập, tình trạng bảo tồn, tập tính, sinh sản, giai đoạn (non – trưởng thành – già), phân bố, chuồng và lớp |
| **Chuồng trại & khu vực** | Loại chuồng, khu vực, diện tích, sức chứa, tình trạng (Đang sử dụng / Đang sửa chữa / Trống) |
| **Nhân viên** | Hồ sơ nhân sự, chức vụ, lương, phân công chăm sóc theo chuồng |
| **Thức ăn & kho dự trữ** | Danh mục thức ăn, nhà cung cấp, lô hàng, tồn kho, hạn sử dụng, lịch cho ăn |
| **Y tế** | Hồ sơ khám chữa bệnh của từng cá thể: ngày khám, chẩn đoán, điều trị, bác sĩ phụ trách |
| **Thống kê & báo cáo** | Số lượng theo khu vực, theo mức độ bảo tồn, cảnh báo hết hạn, tồn kho thấp |

**Đối tượng sử dụng:** Ban quản lý Vườn thú · Nhân viên chăm sóc động vật · Nhân viên thú y · Nhân viên kho.

## 🗄️ Thiết kế cơ sở dữ liệu

### Mô hình thực thể liên kết (ERD)

<p align="center"><img src="images/erd.png" width="900" alt="ERD"/></p>

**Các mối quan hệ chính**

- Động vật **ở** Chuồng trại (N:1) · Động vật **thuộc** Lớp (N:1) · Động vật **có** Hồ sơ y tế (1:N)
- Nhân viên **chăm sóc** Chuồng trại (N:N, kèm ngày bắt đầu/kết thúc)
- Chuồng trại **ăn** Thức ăn (N:N, kèm ngày, bữa, giờ, số lượng, ghi chú)
- Nhà cung cấp **cung cấp** Thức ăn (1:N) · Thức ăn **thuộc** Kho dự trữ (N:1)

### Mô hình logic (chuẩn hóa 3NF)

<p align="center"><img src="images/logical-model.png" width="800" alt="Mô hình logic"/></p>

### Mô hình vật lý – 10 bảng

| Bảng | Vai trò | Khóa chính | Khóa ngoại |
| --- | --- | --- | --- |
| `NHA_CUNG_CAP` | Nhà cung cấp thức ăn, vật tư | `Ma_nha_cung_cap` | – |
| `NHAN_VIEN` | Hồ sơ nhân viên (email `UNIQUE`) | `Ma_nhan_vien` | – |
| `KHO_DU_TRU` | Lô hàng, tồn kho, ngày nhập, hạn sử dụng | `Ma_lo` | → `NHA_CUNG_CAP` |
| `CHUONG_TRAI` | Chuồng, khu vực, sức chứa, tình trạng (`CHECK` 3 giá trị) | `Ma_chuong` | – |
| `PHAN_CONG_CHAM_SOC` | Nhân viên chăm sóc chuồng nào, từ ngày nào | (`Ma_nhan_vien`, `Ma_chuong`, `Ngay_bat_dau`) | → `NHAN_VIEN`, `CHUONG_TRAI` |
| `THUC_AN` | Danh mục thức ăn | `Ma_thuc_an` | → `NHA_CUNG_CAP`, `KHO_DU_TRU` |
| `LICH_CHO_AN` | Lịch cho ăn theo chuồng | `Ma_lich_su` | → `THUC_AN`, `CHUONG_TRAI` |
| `LOP` | Phân loại động vật theo lớp | `Ma_lop` | – |
| `DONG_VAT` | Hồ sơ từng cá thể động vật | `Ma_dong_vat` | → `LOP`, `CHUONG_TRAI` |
| `HO_SO_Y_TE` | Lịch sử khám chữa bệnh | `Ma_ho_so` | → `DONG_VAT`, `NHAN_VIEN` |

## 🏗️ Triển khai trên Oracle

Cơ sở dữ liệu được tạo bằng Oracle Database Configuration Assistant, kết nối bằng SQL Developer, sau đó tạo bảng, ràng buộc và nạp dữ liệu mẫu.

<table>
<tr>
<td align="center"><img src="images/data-nhan-vien.png" width="420"/><br/><sub>Dữ liệu mẫu <code>NHAN_VIEN</code></sub></td>
<td align="center"><img src="images/data-chuong-trai.png" width="420"/><br/><sub>Dữ liệu mẫu <code>CHUONG_TRAI</code></sub></td>
</tr>
<tr>
<td align="center"><img src="images/data-phan-cong-cham-soc.png" width="420"/><br/><sub>Dữ liệu mẫu <code>PHAN_CONG_CHAM_SOC</code></sub></td>
<td align="center"><img src="images/data-thuc-an.png" width="420"/><br/><sub>Dữ liệu mẫu <code>THUC_AN</code></sub></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="images/data-nha-cung-cap.png" width="420"/><br/><sub>Dữ liệu mẫu <code>NHA_CUNG_CAP</code></sub></td>
</tr>
</table>

### Tối ưu lưu trữ bằng Tablespace

Dữ liệu được chia theo tần suất thay đổi:

| Tablespace | Loại dữ liệu | Các bảng |
| --- | --- | --- |
| `TBSPACE_1` | **Dữ liệu tĩnh** – tham chiếu, ít thay đổi, chủ yếu đọc | `NHAN_VIEN`, `LOP`, `NHA_CUNG_CAP`, `CHUONG_TRAI`, `THUC_AN`, `PHAN_CONG_CHAM_SOC` |
| `TBSPACE_2` | **Dữ liệu động** – ghi/cập nhật nhiều, I/O cao | `DONG_VAT`, `HO_SO_Y_TE`, `LICH_CHO_AN`, `KHO_DU_TRU` |

```sql
CREATE TABLESPACE TBSPACE_1
  LOGGING DATAFILE '<đường dẫn>/tablespace1.dbf' SIZE 50M
  AUTOEXTEND ON NEXT 10M MAXSIZE 100M
  EXTENT MANAGEMENT LOCAL;

ALTER TABLE Nhan_vien MOVE TABLESPACE TBSPACE_1;
```

## 🔎 Truy vấn nghiệp vụ SQL & PL/SQL

### 10 truy vấn SQL

| # | Bài toán nghiệp vụ |
| --- | --- |
| 1 | Liệt kê thức ăn/lô hàng **sắp hết hạn trong 30 ngày** |
| 2 | Nhân viên chăm sóc các chuồng đang sử dụng, còn hiệu lực phân công |
| 3 | Chuồng trại có **số lượng động vật lớn nhất** (đánh giá rủi ro quá tải) |
| 4 | Thống kê số cá thể theo **tình trạng bảo tồn** (CR, EN, VU, LC) |
| 5 | Động vật có **vấn đề về da/lông** (theo hồ sơ y tế) |
| 6 | Cập nhật chức vụ nhân viên |
| 7 | Thăng chức nhân viên `HC003`, `HC005` lên Quản lý |
| 8 | **Bác sĩ thú y** có nhiều ca khám nhất năm 2024 |
| 9 | Nhân viên chăm sóc **chưa từng** được phân công chuồng nào |
| 10 | Động vật được khám sức khỏe **từ 3 lần trở lên** |

<table>
<tr>
<td align="center"><img src="images/sql-cau2-nhan-vien-cham-soc.png" width="450"/><br/><sub>Kết quả truy vấn SQL câu 2</sub></td>
<td align="center"><img src="images/sql-cau10-dong-vat-kham-nhieu.png" width="450"/><br/><sub>Kết quả truy vấn SQL câu 10</sub></td>
</tr>
</table>

### 12 khối lệnh PL/SQL (thủ tục, hàm, con trỏ, trigger)

| # | Loại | Chức năng |
| --- | --- | --- |
| 1 | Block | Thống kê số chuồng mà mỗi nhân viên từng chăm sóc |
| 2 | Block | Đánh giá tình trạng sử dụng chuồng trại |
| 3 | Procedure `Chuyen_Den_Y_Te` | Chuyển động vật sang khu cách ly y tế, kiểm tra chuồng đích tồn tại, xử lý ngoại lệ |
| 4 | Cursor | Tra cứu **lịch sử y tế** của một động vật (chẩn đoán, điều trị, bác sĩ) |
| 5 | Block | Liệt kê nhân viên có lương cao |
| 6 | Procedure `P_XEM_THUC_AN_CHUONG` | Xem dữ liệu thức ăn của một chuồng |
| 7 | Function `PHAN_LOAI_BAO_TON` | Phân loại mức độ bảo tồn của động vật |
| 8 | Block | Động vật có nhiều hồ sơ y tế nhất |
| 9 | Block | Nhà cung cấp của lô hàng có tồn kho thấp nhất |
| 10 | Procedure `SP_Tang_Luong_HC` | Tăng lương theo phần trăm cho nhân viên hành chính |
| 11 | Trigger `trg_update_chuong_time` | Tự động ghi thời điểm cập nhật cuối của chuồng trại |
| 12 | Trigger `trg_giam_ton_kho_sau_an` | Tự động **trừ tồn kho** khi thêm lịch cho ăn |

<details>
<summary><b>Ví dụ: Procedure chuyển động vật sang khu y tế</b></summary>

```sql
CREATE OR REPLACE PROCEDURE Chuyen_Den_Y_Te (
  p_Ma_Dong_Vat        IN VARCHAR2,
  p_Ma_Chuong_Y_Te_Moi IN VARCHAR2
)
AS
  v_Ma_Chuong_Cu             DONG_VAT.Ma_chuong%TYPE;
  v_Check_Chuong_Y_Te_Exists NUMBER;
BEGIN
  SELECT Ma_chuong INTO v_Ma_Chuong_Cu
  FROM DONG_VAT WHERE Ma_dong_vat = p_Ma_Dong_Vat;

  SELECT COUNT(*) INTO v_Check_Chuong_Y_Te_Exists
  FROM Chuong_Trai WHERE Ma_chuong = p_Ma_Chuong_Y_Te_Moi;

  IF v_Check_Chuong_Y_Te_Exists = 0 THEN
    DBMS_OUTPUT.PUT_LINE('Lỗi: Mã chuồng y tế mới ' || p_Ma_Chuong_Y_Te_Moi || ' không tồn tại.');
    RETURN;
  END IF;

  UPDATE DONG_VAT SET Ma_chuong = p_Ma_Chuong_Y_Te_Moi
  WHERE Ma_dong_vat = p_Ma_Dong_Vat;
  COMMIT;

  DBMS_OUTPUT.PUT_LINE('Đã di chuyển động vật ' || p_Ma_Dong_Vat ||
    ' từ chuồng ' || v_Ma_Chuong_Cu || ' sang khu cách ly y tế: ' || p_Ma_Chuong_Y_Te_Moi);
EXCEPTION
  WHEN NO_DATA_FOUND THEN
    DBMS_OUTPUT.PUT_LINE('Lỗi: Không tìm thấy Mã Động vật: ' || p_Ma_Dong_Vat);
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Lỗi hệ thống không xác định: ' || SQLERRM);
    ROLLBACK;
END;
```

</details>

<details>
<summary><b>Ví dụ: Trigger tự động trừ tồn kho sau khi cho ăn</b></summary>

```sql
CREATE OR REPLACE TRIGGER trg_giam_ton_kho_sau_an
AFTER INSERT ON Lich_cho_an
FOR EACH ROW
DECLARE
  v_ma_lo KHO_DU_TRU.Ma_Lo%TYPE;
BEGIN
  SELECT Ma_Lo INTO v_ma_lo
  FROM Thuc_an
  WHERE Ma_thuc_an = :NEW.Ma_thuc_an;

  UPDATE KHO_DU_TRU
  SET So_Luong_Ton_Kho = So_Luong_Ton_Kho - :NEW.So_luong
  WHERE Ma_Lo = v_ma_lo;
EXCEPTION
  WHEN NO_DATA_FOUND THEN
    RAISE_APPLICATION_ERROR(-20001,
      'Không tìm thấy Mã thức ăn (' || :NEW.Ma_thuc_an || ') trong bảng Thuc_an.');
END;
```

</details>

<table>
<tr>
<td align="center"><img src="images/plsql-cau4-lich-su-y-te.png" width="420"/><br/><sub>PL/SQL câu 4: lịch sử y tế của một động vật</sub></td>
<td align="center"><img src="images/plsql-cau9-ton-kho-thap-nhat.png" width="480"/><br/><sub>PL/SQL câu 9: lô hàng tồn kho thấp nhất và nhà cung cấp</sub></td>
</tr>
</table>

## 🔐 Quản lý người dùng & phân quyền

Hệ thống tạo **4 nhóm người dùng** kèm role, profile giới hạn đăng nhập sai/thời gian chờ và cấp quyền tối thiểu theo nghiệp vụ. Ban quản lý có quyền DBA.

| Bảng | Nhân viên chăm sóc | Nhân viên thú y | Nhân viên kho |
| --- | --- | --- | --- |
| `NHAN_VIEN` | – | – | – |
| `CHUONG_TRAI` | SELECT | SELECT | – |
| `LOP` | SELECT | SELECT | – |
| `DONG_VAT` | SELECT, UPDATE | SELECT, UPDATE | – |
| `LICH_CHO_AN` | SELECT, INSERT, UPDATE | – | – |
| `PHAN_CONG_CHAM_SOC` | SELECT | – | – |
| `HO_SO_Y_TE` | SELECT | SELECT, INSERT, UPDATE | – |
| `THUC_AN` | SELECT | – | SELECT, INSERT, UPDATE |
| `KHO_DU_TRU` | – | – | SELECT, INSERT, UPDATE |
| `NHA_CUNG_CAP` | – | – | SELECT |

## 💾 Chiến lược sao lưu & phục hồi

Sử dụng **Oracle RMAN** với kế hoạch:

| Hạng mục | Thiết kế |
| --- | --- |
| **Sao lưu toàn phần** | Mỗi tháng một lần, ngày 20 lúc 2h sáng (rơi vào cuối tuần thì dời sang ngày làm việc kế tiếp), tránh cao điểm lễ và hè |
| **Sao lưu gia tăng** | Hằng ngày lúc 23h, chỉ sao lưu phần dữ liệu thay đổi |
| **Nơi lưu trữ** | Offline (ổ cứng rời, NAS) + online (máy chủ dự phòng/đám mây), lưu tại nhiều địa điểm vật lý khác nhau |
| **Bảo mật bản sao lưu** | Mã hóa, xác thực người dùng, phân quyền truy cập |
| **Kiểm tra** | Xác minh kích thước, thời gian, nội dung; thử phục hồi định kỳ trong môi trường riêng |

**Quy trình phục hồi sau sự cố**

```
1. Khởi động instance ở trạng thái NOMOUNT
2. RESTORE CONTROLFILE FROM AUTOBACKUP
3. Đưa database về trạng thái MOUNT
4. RESTORE DATABASE   (khôi phục data files từ backup set)
5. RECOVER DATABASE   (áp dụng archived/redo logs, đưa về trạng thái nhất quán)
```

## 🛠️ Công nghệ sử dụng

| Lớp | Công cụ |
| --- | --- |
| Hệ quản trị CSDL | Oracle Database 19c |
| Ngôn ngữ | SQL, PL/SQL (procedure, function, cursor, trigger) |
| Công cụ làm việc | Oracle DBCA, SQL Developer |
| Sao lưu & phục hồi | Oracle RMAN |
| Mô hình hóa | ERD, mô hình logic, chuẩn hóa 3NF |

## 👥 Thành viên nhóm

**Nhóm 11 – Học viện Ngân hàng**

| Thành viên | Phần phụ trách |
| --- | --- |
| Phạm Thị Thu Dịu (nhóm trưởng) | Phân công, chỉnh sửa nội dung · Chương 3, 4 · Thuyết trình |
| Tô Thị Phương Anh | Chương 2, 3, 4, 6 · Thuyết trình |
| Nguyễn Thị Thu Hiền | Chương 1, 2, 3, 4, 5 · Làm slide |
| Nguyễn Thu Lan | Chương 1, 3, 4, 6 · Tổng hợp báo cáo Word |
| Lường Thị Hà Linh | Chương 1, 3, 4, 6 · Tổng hợp báo cáo Word |

Giảng viên hướng dẫn: **Th.S Nguyễn Thị Thu Trang**

---

<sub>📄 Dự án phục vụ mục đích học tập. Dữ liệu trong cơ sở dữ liệu là dữ liệu mẫu do nhóm tự xây dựng.</sub>
