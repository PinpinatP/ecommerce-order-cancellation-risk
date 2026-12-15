# E-Commerce Order Cancellation Risk Analysis

![E-Commerce Order Cancellation Risk Overview](images/dashboard_overview.png)

## About This Project

An order cancellation risk analysis and machine learning project built on UK e-commerce transaction logs. The workflow cleans raw invoice records, aggregates orders to the invoice level, analyzes temporal and basket-size cancellation patterns, and trains a leakage-free Random Forest model using chronological customer history and a time-based train/test split.

## What Was Done

Analyzed UK online retail transactions from the **UCI Online Retail II** dataset (Dec 2010 – Dec 2011), totaling **541,910 raw line items** (**23,195 cleaned invoices**):

- **Data Cleaning & Aggregation:** Removed non-product entries (postage, bank charges, discounts, manual/bad-debt adjustments) and invalid price or quantity rows, then aggregated line items to the invoice level.
- **EDA & Pattern Analysis:** Analyzed cancellation rates across order size, hour of day, and day of week — finding an overall rate of **14.75%** (peaking on Thursday at **17.5%** and during 16:00–20:00).
- **Leakage-Free Modeling:** Built past-only customer history features (`Prev_Orders`, `Prev_Cancel_Rate`) and evaluated a Random Forest classifier on a chronological 80/20 split (**ROC-AUC = 0.962**, **PR-AUC = 0.824**, **Canceled Recall = 89.6%**).

## Tools & Technologies

- **Programming Language:** Python
- **Data Processing:** `pandas`, `numpy`
- **Machine Learning:** `scikit-learn` (Random Forest, Chronological Split, ROC-AUC / PR-AUC)
- **Data Visualization:** `matplotlib`, `seaborn`
- **Notebook Environment:** Jupyter Notebook

## Author

Pinpinat Khemthong

---

# การวิเคราะห์ความเสี่ยงการยกเลิกคำสั่งซื้ออีคอมเมิร์ซ

## โปรเจกต์นี้คืออะไร

โปรเจกต์วิเคราะห์ข้อมูลและสร้างโมเดล Machine Learning เพื่อศึกษาพฤติกรรมและประเมินความเสี่ยงในการยกเลิกคำสั่งซื้ออีคอมเมิร์ซ โดยเริ่มจากการทำความสะอาดข้อมูลดิบ ยุบข้อมูลเป็นระดับใบสั่งซื้อ วิเคราะห์รูปแบบการยกเลิกตามช่วงเวลาและขนาดตะกร้าสินค้า และสร้างโมเดล Random Forest แบบปลอด Data Leakage ด้วยประวัติลูกค้าย้อนหลังตามลำดับเวลา

## สิ่งที่ทำในโปรเจกต์

วิเคราะห์ข้อมูลธุรกรรมร้านค้าออนไลน์ในสหราชอาณาจักรจากชุดข้อมูล **UCI Online Retail II** (ธ.ค. 2010 – ธ.ค. 2011) จำนวน **541,910 แถว** (หลังทำความสะอาดเหลือ **23,195 ใบสั่งซื้อ**):

- **ทำความสะอาดและจัดเตรียมข้อมูล:** คัดกรองรายการที่ไม่ใช่สินค้าจริง (ค่าขนส่ง ค่าธรรมเนียม ส่วนลด รายการปรับปรุงบัญชี) และแถวที่ราคา/จำนวนผิดปกติ พร้อมยุบข้อมูลเป็นระดับใบสั่งซื้อ
- **วิเคราะห์พฤติกรรมการยกเลิก (EDA):** วิเคราะห์แนวโน้มตามขนาดตะกร้า ช่วงเวลา และวันในสัปดาห์ พบอัตราการยกเลิกรวม **14.75%** (สูงสุดวันพฤหัสบดี **17.5%** และช่วงเย็น 16:00–20:00 น.)
- **สร้างและประเมินโมเดลแบบปลอด Data Leakage:** สร้างฟีเจอร์ประวัติลูกค้าย้อนหลังตามเวลา (`Prev_Orders`, `Prev_Cancel_Rate`) และทดสอบโมเดล Random Forest ด้วยการแบ่งข้อมูลตามช่วงเวลา 80/20 ได้ **ROC-AUC = 0.962**, **PR-AUC = 0.824**, **Recall บิลยกเลิก = 89.6%**

## เครื่องมือที่ใช้

- **ภาษาโปรแกรม:** Python
- **การจัดการข้อมูล:** `pandas`, `numpy`
- **Machine Learning:** `scikit-learn` (Random Forest, Chronological Split, ROC-AUC / PR-AUC)
- **การแสดงผลข้อมูล (Visualization):** `matplotlib`, `seaborn`
- **สภาพแวดล้อมการพัฒนา:** Jupyter Notebook

## ผู้จัดทำ

ปิ่นปินัทธ์ เข็มทอง 
