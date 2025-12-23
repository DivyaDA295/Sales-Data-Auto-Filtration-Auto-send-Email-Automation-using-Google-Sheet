# Sales-Data-Auto-Filtration-Auto-send-Email-Automation-using-Google-Sheet
#Photos
![Photos](https://github.com/DivyaDA295/Sales-Data-Auto-Filtration-Auto-send-Email-Automation-using-Google-Sheet/blob/main/Project%202025-12-23%20171817.png)
![Photos](https://github.com/DivyaDA295/Sales-Data-Auto-Filtration-Auto-send-Email-Automation-using-Google-Sheet/blob/main/Project%2022_12_2025.png)
![Photos](https://github.com/DivyaDA295/Sales-Data-Auto-Filtration-Auto-send-Email-Automation-using-Google-Sheet/blob/main/Screenshot%202025-12-23%20%20mail.png)
![Photos](https://github.com/DivyaDA295/Sales-Data-Auto-Filtration-Auto-send-Email-Automation-using-Google-Sheet/blob/main/Screenshot%20google%20sheet2%202025-12-23%20172404%20.png)
![Photos](https://github.com/DivyaDA295/Sales-Data-Auto-Filtration-Auto-send-Email-Automation-using-Google-Sheet/blob/main/Screenshot%20sheet1%202025-12-23%20172451.png)

📊 Google Sheets Salesman-wise Report Automation

This project automates the process of generating salesman-wise sales reports from Google Sheets using Google Apps Script.

It filters sales data based on salesman names, creates temporary Google Sheets for each salesman, shares them via email, and automatically deletes the temporary files after sending.

🚀 Features

Filters sales data salesman-wise from a master sales sheet

Generates a separate Google Sheet for each salesman

Shares the report with the correct email automatically

Sends email notifications with report access

Deletes temporary Google Sheets after email delivery

Can be triggered using a button inside Google Sheets

Fully serverless using Google Apps Script

📁 Project Structure
Google-Sheets-Sales-Report/
│
├── Sheet1 – Sales Data
├── Sheet2 – Salesman Master Data
└── Apps Script – Automation Logic

📄 Google Sheet Details
🔹 Sheet1 – Sales Data

Contains all sales transactions.

Required Columns:

Sale Date

Region

State

City

Product

Quantity

Salesman

Age

Price per Unit

Sales Amount

⚠️ Column name Salesman must match exactly.

🔹 Sheet2 – Salesman Master

Contains salesman details used for report generation.

Required Columns:

Sr. No.

Salesman Name

Email Id

Optional Columns:

Due Amount

Due Date

🔄 Workflow

Read sales data from Sheet1

Read salesman details from Sheet2

Match salesman names between both sheets

Filter sales records for each salesman

Create a temporary Google Sheet per salesman

Share the sheet with the respective email

Send email notification with report link

Automatically delete the temporary sheet

🔘 Triggering the Automation

The automation can be triggered by:

Clicking a custom button inside Google Sheets

Running the script manually from Apps Script

(Optional) Scheduling using time-based triggers

📧 Email Notification

Each salesman receives:

A personalized email

Access only to their own sales data

A link to the generated Google Sheet

🔐 Security & Privacy

Temporary reports are deleted automatically

Salesmen cannot access others’ data

No data is shared publicly

Runs securely within Google Workspace

📌 Use Cases

Sales performance reporting

Monthly or weekly sales summaries

Automated report distribution

Internal sales analytics

🧩 Future Enhancements

Export reports as PDF

Add charts and dashboards

CC managers or finance team

Include due amounts in email body

Schedule automatic report delivery

🤝 Contributing

Contributions, feature requests, and bug reports are welcome.

Fork the repository

Create a feature branch

Commit your changes

Open a pull request
