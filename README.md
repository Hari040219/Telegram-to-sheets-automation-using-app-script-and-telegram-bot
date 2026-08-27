# 📊 Telegram to Google Sheets Automation via Google Apps Script

A serverless, real-time data collection pipeline that parses structured messages sent to a **Telegram Bot** and automatically appends them into a **Google Sheet** using **Google Apps Script** webhooks.

---

## 🚀 Features

- ⚡ **Real-time Data Entry**: Instant message parsing and row insertion into Google Sheets.
- 🛡️ **Field Validation & Error Handling**: Verifies all required fields and notifies the sender immediately if any key-value pairs are missing.
- 🔒 **Secure Token Storage**: Utilizes Google Apps Script `PropertiesService` (Script Properties) to safely store bot tokens rather than hardcoding sensitive credentials.
- ☁️ **100% Serverless & Zero Maintenance**: Runs on Google infrastructure with no external servers, hosting costs, or third-party paid middleware needed.
- 📱 **Field-Friendly**: Designed for Field Officers (FO) and operations teams to submit reports directly from the Telegram mobile app.

---

## 🛠️ Architecture Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Field Officer
    participant Telegram as Telegram Bot API
    participant AppsScript as Google Apps Script (doPost Webhook)
    participant Sheet as Google Sheets

    User->>Telegram: Send structured message
    Telegram->>AppsScript: Forward update via Webhook (JSON)
    AppsScript->>AppsScript: Parse lines into Label:Value pairs
    alt Missing Required Fields
        AppsScript->>Telegram: Send alert with list of missing fields
        Telegram->>User: "Missing fields: ... Please resend."
    else All Fields Present
        AppsScript->>Sheet: appendRow([Date, City, IC Name, ...])
        AppsScript->>Telegram: Send confirmation message
        Telegram->>User: "✅ Entry logged successfully."
    end
```

---

## 📋 Required Fields & Sheet Column Order

The script parses messages by splitting each line at `:` and mapping case-insensitive labels. Ensure your Google Sheet has headers configured in this exact order:

| Column | Header / Field Label | Example |
| :--- | :--- | :--- |
| **A** | `Date` | `2026-08-27` |
| **B** | `City` | `Bangalore` |
| **C** | `IC Name` | `John Doe` |
| **D** | `RIG IC Number` | `RIC-4501` |
| **E** | `RIG Number` | `RIG-12` |
| **F** | `FO Name` | `Alex Smith` |
| **G** | `RIG Check by FO - Link` | `https://drive.google.com/...` |
| **H** | `Business ID` | `BIZ-8821` |
| **I** | `Business Name` | `Acme Logistics` |
| **J** | `Google Map Link` | `https://maps.google.com/?q=...` |
| **K** | `RIG Status` | `Active` |
| **L** | `Total Hours Recorded` | `8.5` |

---

## 📥 Sample Message Format

Copy and paste the template below into your Telegram bot:

```text
Date: 2026-08-27
City: Bangalore
IC Name: John Doe
RIG IC Number: RIC-4501
RIG Number: RIG-12
FO Name: Alex Smith
RIG Check by FO - Link: https://drive.google.com/open?id=example
Business ID: BIZ-8821
Business Name: Acme Logistics
Google Map Link: https://maps.google.com/?q=12.9716,77.5946
RIG Status: Completed
Total Hours Recorded: 8.5
```

> [!NOTE]
> - Labels are case-insensitive (`date`, `Date`, and `DATE` are treated the same).
> - Every line must contain a colon (`:`) separating label and value.

---

## ⚙️ Step-by-Step Setup Guide

### Step 1: Create a Telegram Bot
1. Open Telegram and search for [@BotFather](https://t.me/BotFather).
2. Send `/newbot` and follow the prompts to name your bot and pick a username.
3. Save the **HTTP API Token** provided by BotFather (e.g., `123456789:ABCdefGhIJKlmNoPQRsTUVwxyZ`).

---

### Step 2: Set Up Google Sheet & Apps Script
1. Create a new [Google Sheet](https://sheets.new).
2. Add your column headers in Row 1 matching the order listed above.
3. Go to **Extensions** > **Apps Script**.
4. Replace any default code in the editor with the code from [`appscript`](./appscript).

---

### Step 3: Configure Your Telegram Bot Token
1. In the Apps Script editor, locate the `setup()` function:
   ```javascript
   function setup() {
       PropertiesService.getScriptProperties().setProperty('TELEGRAM_TOKEN', 'YOUR_TELEGRAM_BOT_TOKEN_HERE');
   }
   ```
2. Replace `'YOUR_TELEGRAM_BOT_TOKEN_HERE'` with your real token from Step 1.
3. Select `setup` in the function dropdown at the top toolbar and click **Run**.
4. Grant the required permissions when prompted.

---

### Step 4: Deploy as a Web App
1. Click **Deploy** (top right) > **New deployment**.
2. Click the gear icon ⚙️ next to *Select type* and choose **Web app**.
3. Fill in the deployment configuration:
   - **Description**: `Telegram to Sheets Webhook`
   - **Execute as**: `Me (your_email@gmail.com)`
   - **Who has access**: `Anyone` *(Crucial: Telegram servers need access without Google sign-in)*
4. Click **Deploy**.
5. Copy the generated **Web App URL** (e.g., `https://script.google.com/macros/s/AKfycbx.../exec`).

---

### Step 5: Register the Telegram Webhook
To connect your Telegram bot to Google Apps Script, register your Web App URL as a webhook. 

Open your web browser and navigate to the following URL (replace `<YOUR_BOT_TOKEN>` and `<YOUR_WEB_APP_URL>`):

```text
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=<YOUR_WEB_APP_URL>
```

**Expected Response**:
```json
{
  "ok": true,
  "result": true,
  "description": "Webhook was set"
}
```

---

## 🧪 Testing & Verification

1. Open your Telegram bot and start a conversation (`/start`).
2. Send the sample report message provided above.
3. Verify that:
   - The bot replies with: `✅ Entry logged successfully.`
   - A new row appears in your Google Sheet with all 12 columns populated.
4. Try sending an incomplete message (e.g., omitting `RIG Status:`) and verify that the bot alerts you with missing fields.

---

## 🔍 Troubleshooting & FAQs

<details>
<summary><b>1. The bot is not replying or logging rows</b></summary>

- **Check Webhook Status**: Open `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getWebhookInfo` in your browser. Look for errors or `has_custom_certificate` issues.
- **Check Apps Script Logs**: In the Apps Script sidebar, click **Executions** to view incoming requests, run history, and any error logs.
- **Verify Web App Access**: Make sure the Web App deployment has **"Who has access"** set to **"Anyone"**.
</details>

<details>
<summary><b>2. How to update the Apps Script code?</b></summary>

Whenever you modify the code in Google Apps Script, you must create a new version:
1. Click **Deploy** > **Manage deployments**.
2. Click the pencil edit icon ✏️ on the active deployment.
3. Under **Version**, select **New version**.
4. Click **Deploy**.
</details>

<details>
<summary><b>3. How to add or modify fields?</b></summary>

1. Update the `required` array in `doPost(e)` to include your new field label in lowercase.
2. Add the corresponding header to your Google Sheet.
3. Update the `sheet.appendRow([...])` array to place `fields['your_new_label']` into the desired column index.
4. Redeploy a **New version** of the Web App.
</details>

---

## 📂 Project Structure

```
.
├── appscript    # Google Apps Script code (Webhook, parser, validation, Telegram API caller)
└── README.md    # Documentation and setup instructions
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
