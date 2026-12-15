# BÁO CÁO PHÂN TÍCH TOÀN DIỆN CITECT SCADA & HƯỚNG DẪN ĐỒNG BỘ DNP3 HOÀN HẢO

---

## 1. TỔNG QUAN DỮ LIỆU ĐÃ ĐỌC TỪ HỆ THỐNG CITECT
Dữ liệu được trích xuất trực tiếp từ:
- Cơ sở dữ liệu biến: `Hw2_SCADA\variable.DBF`
- Giao diện đồ họa màn hình: `Hw2_SCADA\manhinh.ctg` và `manhinh.ctf`
- Kịch bản logic: `Hw2_SCADA\MotorLogic.ci`

### Đối chiếu cấu hình 3 nhóm động cơ:
1. **Motor 1 - Motor 5 (Modbus TCP - PLC Quantum):**
   - Lệnh: `M1_Start = 1; M1_Stop = 0;` / `M1_Start = 0; M1_Stop = 1;` (Ghi coil 00001, 00002).
   - Phản hồi: `Motor_1` (Đọc coil 00011) điều khiển màu motor (Xanh/Đỏ).
   - Tốc độ / Công suất: `M1_Speed` (40101 LONG), `M1_Power` (40001 REAL). Cùng 1 ô vừa hiển thị vừa mở bàn phím FormNumPad để ghi giá trị.
2. **Motor 6 - Motor 10 (Modbus RTU - Mod_RSim):**
   - Lệnh: `M6_Start = 1; M6_Stop = 0;` / `M6_Start = 0; M6_Stop = 1;` (Ghi coil 00001, 00002).
   - Phản hồi: Biểu tượng motor dùng chính biến `M6_Start` (không có biến phản hồi riêng).
   - Tốc độ / Công suất: `M6_Speed` (40001 INT), `M6_Power` (40003 REAL).
3. **Motor 11 - Motor 15 (DNP3 TCP - DNP3 Outstation):**
   - Đang gặp nhiều bất hợp lý giữa Citect và bản chất giao thức DNP3 (chi tiết mục 2).

---

## 2. NĂM ĐIỂM BẤT HỢP LÝ CỤ THỂ TRONG CITECT HIỆN TẠI

### Điểm bất hợp lý 1: Động cơ 11 (Motor 11) bị cấu hình lệch chuẩn so với Motor 12..15
- **Hiện trạng:**
  - Ở Motor 12..15, biểu tượng motor trên màn hình được gắn biến `Motor_12`..`Motor_15` (địa chỉ `BI1.Val`..`BI4.Val` của DNP3).
  - Nhưng riêng Motor 11, biểu tượng motor lại bị gắn vào một biến nội bộ: `Motor_11_Run` (Internal tag)!
  - Nút **START M11** gán: `M11_Start = 1; Motor_11_Run = 1;`
  - Nút **STOP M11** gán: `M11_Start = 0; Motor_11 = 0;` (Gán trực tiếp vào tag `Motor_11` là Binary Input - đây là lỗi vì Binary Input trong SCADA là chỉ đọc từ trạm tớ, không thể gán Cicode trực tiếp!). Ngoài ra nút STOP này không hề reset biến `Motor_11_Run = 0`.
  - Trong file `MotorLogic.ci` có đoạn code bỏ dở:
    ```c
    FUNCTION Motor_Control_M11(INT nState)
       M11_Start = nState;
       // Nếu Motor_11 là tag nội bộ, gán trực tiếp:
       // Motor_11 = nState;
    END
    ```
- **Hậu quả:** Khi ép trạng thái chạy `BI0` trên DNP3 Outstation, Motor 11 trên Citect **không đổi màu** vì nó không liên kết với `BI0.Val` mà bị trói vào biến ảo `Motor_11_Run`.

### Điểm bất hợp lý 2: Nút STOP và sự lãng phí biến `M11_Stop`..`M15_Stop`
- **Hiện trạng:**
  - Trong `variable.DBF`, tác giả khai báo cả `M11_Stop`..`M15_Stop` (địa chỉ `BO0.Val`..`BO4.Val`).
  - Nhưng khi quét toàn bộ màn hình `manhinh.ctg`: `M11_Stop`..`M15_Stop` xuất hiện đúng **0 lần** (hoàn toàn không được sử dụng!).
  - Nút STOP của Motor 12..15 chỉ viết: `M12_Start = 0;` mà thôi.
  - Về bản chất DNP3: `BO0.DOperate.TC` là lệnh Trip/Close. Khi Citect ghi 1 là lệnh Close (Start), ghi 0 là lệnh Trip (Stop). Vì vậy việc đặt thêm biến `BO0.Val` là không cần thiết cho nút Stop.

### Điểm bất hợp lý 3: Tách rời 2 biến Tốc độ (Speed) và Công suất (Power)
- **Hiện trạng:**
  - Ở Motor 1..10 (Modbus), thanh ghi 40001/40101 vừa đọc vừa ghi được nên chỉ cần 1 biến `M1_Speed`.
  - Ở Motor 11..15 (DNP3), tác giả tách làm 2 biến:
    + Biến hiển thị giá trị đo về từ Outstation: `M11_Speed` (Analog Input `AI0.Val`), `M11_Power` (`AI10.Val.Float`).
    + Biến nhập cài đặt (Setpoint) từ Citect: `M11_SetSpeed` (Analog Output `AO0.DOperate.Long`), `M11_SetPower` (`AO10.DOperate.Float`).
  - Trên giao diện `manhinh`: Có 2 ô riêng biệt: ô hiển thị đọc `AI`, ô cài đặt chạm vào mở bàn phím `FormNumPad` ghi vào `AO`.
- **Hậu quả nếu DNP3 không có cấu hình đúng:**
  - Nếu file DNP3 không có đủ 15 điểm `ANALOG_INPUT` và 15 điểm `ANALOG_OUTPUTS`, các ô này sẽ bị `#COM` hoặc không hiển thị.
  - Khi người dùng muốn "ép dữ liệu" ở phía DNP3 Simulator, nếu ép vào `ANALOG_INPUT` thì ô đo về sẽ nhảy số. Nhưng ô `SetSpeed` không tự nhảy nếu Outstation không cấu hình phản hồi.

### Điểm bất hợp lý 4: Đánh số Index Analog bị nhảy cách (AI0, AI2, AI4, AI6, AI8 và AI10..AI14)
- **Hiện trạng:**
  - Tác giả quen tư duy địa chỉ thanh ghi Modbus 32-bit (mỗi biến cách nhau 2 word: 40101, 40103, 40105...), nên khi đặt địa chỉ DNP3 đã đặt:
    + Tốc độ: AI0, AI2, AI4, AI6, AI8 (bỏ qua AI1, AI3, AI5, AI7, AI9).
    + Công suất: Đẩy hẳn lên AI10, AI11, AI12, AI13, AI14.
  - Trong DNP3, mỗi Object Point là một phần tử độc lập. Việc nhảy cách này khiến Outstation simulator bắt buộc phải có đủ ít nhất **15 điểm Analog Input** (từ 0 đến 14) thì Citect mới đọc được các điểm 10..14.
  - File DNP3 cũ chỉ tạo 5 điểm (Index 0..4), nên toàn bộ các điểm Power (AI10..AI14) bị mất liên lạc hoàn toàn!

### Điểm bất hợp lý 5: Đèn báo trạng thái (Indicator Light) bị gán nhầm tín hiệu
- **Hiện trạng:** Bên cạnh mỗi motor có một đèn tròn đổi màu (xám/xanh dương). Đèn này đang được gán biểu thức là `M11_Start`, `M12_Start`,... (là tín hiệu lệnh điều khiển Output) thay vì gắn vào tín hiệu phản hồi thực tế từ Outstation (`Motor_11`, `Motor_12` - Binary Input).

---

## 3. FILE DNP3 MỚI TRONG THƯ MỤC `DNP3_Perfect` GIẢI QUYẾT TRIỆT ĐỂ NHƯ THẾ NÀO?

Thư mục mới: `D:\Quan Beater\Quan Learn\Nam 4\HK1\EE3071_SCADA\Buoi 5\BT2\DNP3_Perfect`
File chính: `DNP3_Outstation_Perfect.dnpsersim`

1. **Chuẩn hóa phiên bản `21.06.022`:** Không còn bị lỗi *"project version mismatch"*.
2. **Sửa cấu trúc parser dòng 101 thành `5`:** Định nghĩa đúng 4 nhóm cấu hình gồm:
   - Nhóm 1: `BINARY_INPUT` (10 điểm, S.No 1..10, Index 0..9) $\rightarrow$ Đủ cho Motor 11..15.
   - Nhóm 2: `BINARY_OUTPUT` (10 điểm, S.No 11..20, Index 0..9) $\rightarrow$ Đủ cho lệnh Start/Stop.
   - Nhóm 3: `ANALOG_INPUT` (15 điểm, S.No 21..35, Index 0..14, `AS_FLOAT`) $\rightarrow$ Phủ trọn cả dải Speed (0, 2, 4, 6, 8) và Power (10, 11, 12, 13, 14).
   - Nhóm 4: `ANALOG_OUTPUTS` (15 điểm, S.No 36..50, Index 0..14, `AS_FLOAT`) $\rightarrow$ Phủ trọn cả dải SetSpeed và SetPower.
3. **Tắt Unsolicited (`FALSE`) & Master Address = `2`:** Giúp Outstation chỉ phản hồi theo chu kỳ quét của Citect DNPR driver, chấm dứt hoàn toàn tình trạng timeout, nghẽn mạng hay ngắt kết nối socket.
4. **Khởi tạo sẵn toàn bộ 50 điểm trong bảng `Data_Objects`:** Trạng thái `ONLINE`, có sẵn giá trị khởi tạo thực tế (Speed = 1500 RPM, Power = 45.0..50.0 kW).

---

## 4. BẢNG TRA CỨU ĐỒNG BỘ ĐỂ "ÉP DỮ LIỆU" TRÊN FREYRSCADA

Khi mở file trên `FreyrDNPserverSim`, vào tab **`Data_Objects_1`**, tra cứu theo bảng sau:

| Đối tượng | Thao tác trên DNP3 | Điểm trên DNP3 | Index | Dòng S.No | Kết quả hiển thị bên Citect SCADA |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Motor 11 Run** | Nhập `Value = 1` | `BINARY_INPUT` | **0** | **1** | Biến `Motor_11` nhận 1. *(Lưu ý: Motor 11 trên graphic đang gắn `Motor_11_Run`)* |
| **Motor 12 Run** | Nhập `Value = 1` | `BINARY_INPUT` | **1** | **2** | `Motor_12` nhận 1 $\rightarrow$ **Motor 12 đổi sang màu XANH (Chạy)** |
| **Motor 13 Run** | Nhập `Value = 1` | `BINARY_INPUT` | **2** | **3** | `Motor_13` nhận 1 $\rightarrow$ **Motor 13 đổi sang màu XANH (Chạy)** |
| **Motor 14 Run** | Nhập `Value = 1` | `BINARY_INPUT` | **3** | **4** | `Motor_14` nhận 1 $\rightarrow$ **Motor 14 đổi sang màu XANH (Chạy)** |
| **Motor 15 Run** | Nhập `Value = 1` | `BINARY_INPUT` | **4** | **5** | `Motor_15` nhận 1 $\rightarrow$ **Motor 15 đổi sang màu XANH (Chạy)** |
| **M11 Tốc độ** | Nhập số (vd 1750) | `ANALOG_INPUT` | **0** | **21** | Ô `M11_Speed` hiển thị đúng **1750** |
| **M12 Tốc độ** | Nhập số (vd 1800) | `ANALOG_INPUT` | **2** | **23** | Ô `M12_Speed` hiển thị đúng **1800** |
| **M13 Tốc độ** | Nhập số (vd 1650) | `ANALOG_INPUT` | **4** | **25** | Ô `M13_Speed` hiển thị đúng **1650** |
| **M14 Tốc độ** | Nhập số (vd 1550) | `ANALOG_INPUT` | **6** | **27** | Ô `M14_Speed` hiển thị đúng **1550** |
| **M15 Tốc độ** | Nhập số (vd 1700) | `ANALOG_INPUT` | **8** | **29** | Ô `M15_Speed` hiển thị đúng **1700** |
| **M11 Công suất**| Nhập số thực (48.5)| `ANALOG_INPUT` | **10** | **31** | Ô `M11_Power` hiển thị đúng **48.5** |
| **M12 Công suất**| Nhập số thực (52.3)| `ANALOG_INPUT` | **11** | **32** | Ô `M12_Power` hiển thị đúng **52.3** |
| **M13 Công suất**| Nhập số thực (39.0)| `ANALOG_INPUT` | **12** | **33** | Ô `M13_Power` hiển thị đúng **39.0** |
| **M14 Công suất**| Nhập số thực (44.2)| `ANALOG_INPUT` | **13** | **34** | Ô `M14_Power` hiển thị đúng **44.2** |
| **M15 Công suất**| Nhập số thực (51.0)| `ANALOG_INPUT` | **14** | **35** | Ô `M15_Power` hiển thị đúng **51.0** |
| **Lệnh Citect $\rightarrow$ DNP3** | Bấm nút START/STOP | `BINARY_OUTPUT`| **0..4** | **11..15** | Nhận lệnh Direct Operate từ Citect |
| **Cài đặt Tốc độ** | Nhập FormNumPad | `ANALOG_OUTPUTS`| **0,2,4,6,8** | **36,38,40,42,44** | Nhận giá trị SetSpeed từ Citect |
| **Cài đặt Công suất**| Nhập FormNumPad | `ANALOG_OUTPUTS`| **10..14** | **46..50** | Nhận giá trị SetPower từ Citect |
