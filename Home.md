# Настройка библиотеки BME280 для ESP32

BME280 - это датчик температуры, влажности и давления, который можно использовать с ESP32. Вот как его настроить:

## Установка библиотеки

1. В Arduino IDE перейдите в `Скетч` → `Подключить библиотеку` → `Управлять библиотеками...`
2. Введите "BME280" в поиск
3. Выберите одну из популярных библиотек: 
   - **Adafruit BME280 Library** (от Adafruit)
   - **BME280** (от Bosch Sensortec)

## Подключение датчика

BME280 может работать по I2C или SPI. Для I2C подключение:

```
BME280   ESP32
-----------------
VIN      → 3.3V
GND      → GND
SCL      → GPIO22 (стандартный SCL)
SDA      → GPIO21 (стандартный SDA)
```

## Пример кода для Adafruit библиотеки

```cpp
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_BME280.h>

#define SEALEVELPRESSURE_HPA (1013.25)

Adafruit_BME280 bme; // I2C

void setup() {
  Serial.begin(115200);
  
  if (!bme.begin(0x76)) { // Адрес 0x76 или 0x77
    Serial.println("Не удалось найти BME280 датчик!");
    while (1);
  }
}

void loop() {
  Serial.print("Температура = ");
  Serial.print(bme.readTemperature());
  Serial.println(" *C");
  
  Serial.print("Давление = ");
  Serial.print(bme.readPressure() / 100.0F);
  Serial.println(" hPa");
  
  Serial.print("Влажность = ");
  Serial.print(bme.readHumidity());
  Serial.println(" %");
  
  Serial.print("Высота = ");
  Serial.print(bme.readAltitude(SEALEVELPRESSURE_HPA));
  Serial.println(" m");
  
  Serial.println();
  delay(2000);
}
```

## Пример кода для Bosch Sensortec библиотеки

```cpp
#include <Wire.h>
#include "BME280.h"

BME280 bme;

void setup() {
  Serial.begin(115200);
  
  if(bme.beginI2C() == false) {
    Serial.println("Датчик не найден");
    while(1);
  }
}

void loop() {
  Serial.print("Температура: ");
  Serial.print(bme.readTempC(), 2);
  Serial.println(" C");
  
  Serial.print("Давление: ");
  Serial.print(bme.readFloatPressure() / 100.0F, 2);
  Serial.println(" hPa");
  
  Serial.print("Влажность: ");
  Serial.print(bme.readFloatHumidity(), 2);
  Serial.println(" %");
  
  delay(1000);
}
```

## Дополнительные настройки

1. **Изменение адреса I2C**: Если датчик использует адрес 0x77 вместо 0x76, измените параметр в `begin()`.
2. **Настройка параметров измерения**:

   ```cpp
   // Для Adafruit библиотеки
   bme.setSampling(Adafruit_BME280::MODE_NORMAL,
                  Adafruit_BME280::SAMPLING_X2,  // температура
                  Adafruit_BME280::SAMPLING_X16, // давление
                  Adafruit_BME280::SAMPLING_X1,  // влажность
                  Adafruit_BME280::FILTER_OFF);
   ```
3. **SPI подключение**: Если используете SPI, потребуется изменить метод инициализации и подключить дополнительные пины.

Проверьте документацию к вашей конкретной библиотеке для получения дополнительных возможностей настройки.