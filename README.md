# Automated Order & Inventory Management Workflow (n8n)

An end-to-end order processing, inventory monitoring, and customer notification workflow built with **n8n**, integrating **Tally**, **Google Sheets**, and **Gmail**.

## Key Features

### 1. Real-Time Order Processing & Confirmation
- **Webhook Trigger (`Tally Trigger`):** Captures incoming customer orders submitted via a Tally form.
- **Data Structuring (`Edit Fields`):** Extracts and formats `Order_ID`, `Customer_Name`, `Email`, `Phone`, `Product`, `Quantity`, and `Pickup_Date`.
- **Order Logging (`Google Sheets`):** Appends each new order to `Sheet1` with initial tracking flags (`Confirmation_Sent = 0`, `Reminder_Sent = 0`).
- **Automated Customer Email (`Gmail`):** Sends a formatted HTML order confirmation email and updates `Confirmation_Sent` to `1`.

### 2. Low-Stock Inventory Monitoring
- **Stock Lookup (`Google Sheets`):** Queries `Sheet2` (Inventory) for the ordered product's current `Stock_Quantity`.
- **Threshold Check (`IF`):** Evaluates whether `Stock_Quantity < 5`.
- **Management Alert (`Gmail`):** Sends an HTML low-stock alert email to store management with product, stock level, order, and customer details.

### 3. Scheduled Daily Pickup Reminders
- **Daily Schedule (`Schedule Trigger`):** Runs automatically on a set schedule to check orders due for pickup.
- **Duplicate Prevention (`IF` + `Google Sheets`):** Filters orders where `Reminder_Sent = 0`, sends a pickup reminder email to the customer, and updates `Reminder_Sent` to `1`.

## Google Sheets Schema

- **`Sheet1` (Orders):** `Order_ID` | `Customer_Name` | `Email` | `Phone` | `Product` | `Quantity` | `Pickup_Date` | `Confirmation_Sent` | `Reminder_Sent`
- **`Sheet2` (Inventory):** `Product` | `Stock_Quantity` | `Low_Stock_Threshold` | `Unit`

## Setup & Import
1. Download `fresh-market-order-automation.json` from this repository.
2. Open your **n8n** workspace, create a new workflow, click the **`...`** menu, and select **Import from File**.
3. Configure your **Tally**, **Google Sheets**, and **Gmail** credentials and update the Spreadsheet IDs.
