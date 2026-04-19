# X-Ray IGBT Capacitor Charger PCB

دائرة شحن مكثفات جهاز الأشعة السينية باستخدام IGBT GT40J121، تعمل من كهرباء 220V منزلية.

## المواصفات
- **المدخلات**: 220V AC (كهرباء منزلية)
- **الخرج**: 310V DC حتى 400V (لشحن مكثفات الأشعة)
- **تيار الشحن**: قابل للتعديل 1-10 أمبير
- **التحكم**: Arduino Nano + IGBT GT40J121

## المكونات
| الكمية | المكون |
|--------|--------|
| 1 | Bridge Rectifier GBU410 |
| 1 | IGBT GT40J121 |
| 1 | Gate Driver HCPL-3120 |
| 1 | Arduino Nano |
| 1 | ACS712-20A |
| 1 | LM7805, LM7815 |
| 1 | Inductor 10mH / 10A |
| 1 | Capacitor 1000µF / 450V |
| 1 | Flyback Diode RHRG75120 |

## الملفات
- `Gerber/` - ملفات التصنيع
- `Schematic/` - مخطط الدائرة
- `Code/` - كود Arduino
- `BOM/` - قائمة التصنيع

