# he-thong-gui-xe


# 1. Linh kiện cần chuẩn bị

* **Arduino Uno R3**.
* **Module RFID RC522** (Kèm thẻ từ và móc khóa).
* **Động cơ Servo SG90** (Đóng vai trò là thanh chắn Barrier).
* **Màn hình LCD 1602 (kèm module I2C)** để hiển thị thông báo.
* **Đèn LED (Xanh/Đỏ)** và **Còi Buzz** để báo hiệu đúng/sai thẻ.
* **Breadboard** và **Dây nhảy**.

---

# 2. Sơ đồ đấu nối



### Module RFID RC522 (Giao tiếp SPI):

* **VCC** -> 3.3V
* **RST** -> Pin 9.
* **GND** -> GND.
* **MISO** -> Pin 12.
* **MOSI** -> Pin 11.
* **SCK** -> Pin 13.
* **SDA (SS)** -> Pin 10.

### Servo & LCD:

* **Servo:** Dây cam (Signal) vào **Pin 6**, Đỏ vào 5V, Nâu vào GND.
* **LCD I2C:** SDA vào **A4**, SCL vào **A5**, VCC vào 5V, GND vào GND.

---

# 3. Lập trình 

 cài đặt thư viện **MFRC522** và **LiquidCrystal_I2C**

```cpp
#include <SPI.h>
#include <MFRC522.h>
#include <Servo.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

#define SS_PIN 10
#define RST_PIN 9
MFRC522 mfrc522(SS_PIN, RST_PIN);
Servo myServo;
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Thay ID thẻ của bạn vào đây (quẹt thẻ để xem ID trên Serial Monitor trước)
String masterID = "A1 B2 C3 D4"; 

void setup() {
  Serial.begin(9600);
  SPI.begin();
  mfrc522.PCD_Init();
  myServo.attach(6);
  myServo.write(0); // Đóng thanh chắn
  
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("MOI QUET THE...");
}

void loop() {
  // Kiểm tra xem có thẻ mới không
  if (!mfrc522.PICC_IsNewCardPresent() || !mfrc522.PICC_ReadCardSerial()) {
    return;
  }

  // Đọc ID của thẻ
  String content = "";
  for (byte i = 0; i < mfrc522.uid.size; i++) {
    content.concat(String(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " "));
    content.concat(String(mfrc522.uid.uidByte[i], HEX));
  }
  content.toUpperCase();
  
  Serial.println("ID the: " + content.substring(1));

  // Kiểm tra ID có khớp không
  if (content.substring(1) == masterID) {
    lcd.clear();
    lcd.print("THE DUNG! MOI VAO");
    myServo.write(90); // Mở cổng
    delay(3000);       // Chờ 3 giây
    myServo.write(0);  // Đóng cổng
    lcd.clear();
    lcd.print("MOI QUET THE...");
  } else {
    lcd.clear();
    lcd.print("THE SAI! TU CHOI");
    delay(2000);
    lcd.clear();
    lcd.print("MOI QUET THE...");
  }
}

```


