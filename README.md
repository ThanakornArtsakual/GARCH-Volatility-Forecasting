# AAPL GARCH Volatility Forecasting

## เกี่ยวกับโปรเจกต์
โปรเจกต์นี้เป็นการนำแบบจำลอง GARCH (Generalized Autoregressive Conditional Heteroskedasticity) มาใช้ในการวิเคราะห์และพยากรณ์ความผันผวนของราคาหุ้น Apple Inc. (AAPL)

## ขั้นตอนการดำเนินงาน
1. ดึงข้อมูลราคาหุ้น AAPL ย้อนหลัง
2. คำนวณ Log Returns
3. วิเคราะห์ลักษณะความผันผวนของผลตอบแทน
4. สร้างแบบจำลอง GARCH
5. พยากรณ์ความผันผวนล่วงหน้า 7 วันทำการ

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- yfinance
- ARCH

## Objective
เพื่อศึกษาและประยุกต์ใช้ GARCH Model ในการวิเคราะห์และพยากรณ์ความผันผวนของสินทรัพย์ทางการเงิน โดยใช้ข้อมูลหุ้น AAPL เป็นกรณีศึกษา
