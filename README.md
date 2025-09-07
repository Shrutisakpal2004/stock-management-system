

This is a **web-based stock management system** built using **PHP, MySQL, Bootstrap, and AdminLTE**. It provides an automated platform for businesses to manage:

* **Purchase Orders (PO)**
* **Receiving Orders**
* **Back Orders (BO)**
* **Returns**
* **Sales Records**

### Key Features

* **User Roles**:

  * **Admin** – Full access to all modules (items, suppliers, purchase, sales, reports).
  * **Staff** – Limited access for daily operations.
* **Stock Tracking**: Automatically updates stock when items are received, sold, returned, or back-ordered.
* **Print Support**: Generate printable PO, BO, Receiving, and Sales records.
* **UI**: Built with **Bootstrap + AdminLTE** for a responsive and user-friendly interface.

---

## AWS Deployment Guide

### 1. **EC2 (Web Hosting)**

* Launch an **EC2 instance** (Amazon Linux or Ubuntu).
* Install **Apache, PHP, and required extensions**.
* Clone or upload the project to `/var/www/html/`.
* Configure **Security Groups** (allow HTTP/HTTPS + SSH).

### 2. **RDS (Database Hosting)**

* Create an **Amazon RDS MySQL instance**.
* Import your SQL dump into the RDS database.
* Update the project’s **`connection.php`** file with RDS endpoint, username, and password.

### 3. **Lambda (Automation)**

* Create **AWS Lambda functions** to automate tasks such as:

  * Sending daily/weekly stock reports.
  * Triggering alerts for low inventory.
* Use **CloudWatch Events** to schedule these Lambda executions.

### 4. **SNS (Notifications)**

* Configure **Amazon SNS** to send email/SMS alerts for:

  * Low stock items.
  * Pending purchase orders or back orders.
* Integrate Lambda with SNS to push notifications automatically.

![alt text](Picture1.png)
![alt text](Picture2-1.png)
![alt text](Picture3.png) 
![alt text](Picture4.png) 
![alt text](Picture5.png) 
![alt text](Picture6.png) 
![alt text](Picture7.png)
