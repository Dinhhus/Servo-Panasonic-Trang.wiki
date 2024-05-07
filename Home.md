Encoder increment 10000 cpr (Kinh day)
Phải quay thủ công  4 vòng để tính số đếm (dùng plot trong OdriveGUI)- Xem MKS Odirve mini 

Loại motor phải chuyển sang Gimbal không để ở dạng high current dc vì điện trở pha rất lớn cỡ 5 Ohm  nên cái nguồn 12 V không kéo lên 10A được báo lỗi MOTOR_ERROR_MODULATION_MAGNITUDE. Nhớ khai là odrv0.axis0.motor.config.motor_type = MOTOR_TYPE_HIGH_CURRENT thành GIMBAL để bỏ qua bước này.
(Lỗi lúc đầu là Motor Phase resistance out of range, cho tang odrv0.axis0.motor.config.resistance_calib_max_voltage = 20 và phase  resistance báo lỗi) 

![image](https://github.com/Dinhhus/Servo-Panasonic-Trang/assets/87411014/7852f9cc-9217-4eb5-b38b-b16c98ce2280)