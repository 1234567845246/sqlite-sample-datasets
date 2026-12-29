# sqlite-sample-datasets

A collection of 4 large-scale synthetic SQLite 3 databases (**~391,256 total rows**, **~33.74 MB** uncompressed) covering E-commerce, HR Management, Finance, and IoT Telemetry scenarios. All databases come with realistic relational schemas and pre-built indexes on frequently queried columns.

## 📦 Database Overview

| File Name | Scenario | Tables | Total Rows | Uncompressed Size |
| :--- | :--- | :---: | :---: | :---: |
| `ecommerce_analytics_large.sqlite` | E-commerce & User Behavior | 5 | 139,748 | 13.84 MB |
| `hr_management.sqlite` | HR & Payroll Management | 4 | 66,008 | 4.49 MB |
| `finance_transactions.sqlite` | Banking & Transactions | 3 | 95,000 | 7.77 MB |
| `iot_telemetry.sqlite` | IoT Sensors & Alerts | 3 | 90,500 | 7.64 MB |

---

## 🗂️ Schema & Table Descriptions

### 1. `ecommerce_analytics_large.sqlite`
E-commerce order fulfillment and web/app event tracking database.
* **`users`** (5,000 rows, 10 cols): User profiles including `user_id`, `username`, `email`, `gender`, `age`, `country`, `city`, `registration_date`, `vip_level`, and `is_active`.
* **`products`** (1,000 rows, 11 cols): Product catalog containing `product_id`, `sku`, `product_name`, `category`, `sub_category`, `brand`, `cost_price`, `unit_price`, `stock_quantity`, `supplier_country`, and `rating`.
* **`orders`** (30,000 rows, 12 cols): Order headers with `order_id`, `order_no`, `user_id` (FK), `order_date`, `status`, `payment_method`, `shipping_method`, `shipping_country`, `shipping_fee`, `discount_amount`, `total_amount`, and `currency`.
* **`order_items`** (53,748 rows, 8 cols): Order line items storing `item_id`, `order_id` (FK), `product_id` (FK), `quantity`, `unit_price`, `discount`, `subtotal`, and `warehouse`.
* **`event_logs`** (50,000 rows, 11 cols): User clickstream logs with `log_id`, `user_id`, `session_id`, `event_type`, `page_url`, `device_type`, `os_name`, `browser`, `ip_address`, `duration_sec`, and `created_at`.

### 2. `hr_management.sqlite`
Enterprise human resources, attendance, and payroll records.
* **`departments`** (8 rows, 5 cols): Company departments with `dept_id`, `dept_name`, `location`, `budget`, and `manager_id`.
* **`employees`** (2,000 rows, 11 cols): Employee directory including `emp_id`, `name`, `gender`, `age`, `dept_id`, `role`, `hire_date`, `base_salary`, `bonus_pct`, `status`, and `email`.
* **`attendance`** (40,000 rows, 8 cols): Daily check-in logs with `att_id`, `emp_id`, `work_date`, `check_in`, `check_out`, `work_hours`, `overtime_hours`, and `status`.
* **`payroll`** (24,000 rows, 9 cols): Monthly payslips containing `pay_id`, `emp_id`, `pay_month`, `base_pay`, `bonus`, `deductions`, `tax`, `net_pay`, and `payment_status`.

### 3. `finance_transactions.sqlite`
Retail banking customer, account, and transaction ledger database.
* **`customers`** (5,000 rows, 7 cols): Client profiles with `customer_id`, `full_name`, `segment`, `country`, `credit_score`, `kyc_status`, and `joined_date`.
* **`accounts`** (10,000 rows, 8 cols): Bank accounts storing `account_id`, `customer_id`, `account_no`, `account_type`, `currency`, `balance`, `status`, and `opened_date`.
* **`transactions`** (80,000 rows, 9 cols): Account transaction logs with `tx_id`, `account_id`, `tx_type`, `amount`, `currency`, `merchant_category`, `channel`, `status`, and `tx_time`.

### 4. `iot_telemetry.sqlite`
IoT device inventory, time-series sensor metrics, and system alerts.
* **`devices`** (500 rows, 7 cols): Registered hardware devices including `device_id`, `device_sn`, `device_type`, `location`, `firmware_ver`, `status`, and `installed_date`.
* **`sensor_readings`** (80,000 rows, 9 cols): High-frequency telemetry data with `reading_id`, `device_id`, `temperature`, `humidity`, `pressure`, `voltage`, `battery_pct`, `signal_dbm`, and `recorded_at`.
* **`alerts`** (10,000 rows, 7 cols): Threshold and fault alerts with `alert_id`, `device_id`, `severity`, `alert_code`, `message`, `resolved`, and `created_at`.

---

## 📝 Disclaimer
All data in these databases is synthetically generated for testing, learning, and development purposes only. No real personal or commercial information is included.
