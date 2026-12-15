# Salesforce Consumption Cards Tracker

Salesforce components for the Consumption Cards Tracker, in Salesforce DX source format.

The tracker is a scheduled flow that reads Digital Wallet consumption cards 4 times a day (every 6 hours), stores daily, weekly and monthly consumption on a custom setting, and sends email alerts:

| Email | Sent when | Re-armed (sent flag cleared) when |
|---|---|---|
| **Daily Consumption Report** | A day closes (once a day, no sent flag) | Not applicable |
| **Consumption Threshold Alert** (Daily / Weekly / Monthly) | Every run while consumption is above the card's threshold and the sent flag is unticked | New day (Daily), new week or month (Weekly), new month (Monthly), or entitlement renewal |
| **Total Entitlement Threshold Alert** | Every run while total usage is at or above `Total_Threshold_Percent__c` and the sent flag is unticked | Usage drops more than 3 points below the threshold, or entitlement renewal |

Threshold alerts **repeat every 6 hours** until you tick the matching `*_Email_Sent__c` checkbox on the tracker record. The flow never ticks these boxes; it only clears them.

## Components

| Type | Name |
|---|---|
| Flow | `Consumption_Tracker`, `Generic_String_Splitter` |
| Custom Setting | `Card_Consumption_Tracker__c` |
| Custom Labels | `Credit_Daily_Consumption_Tracker_Email_Recipients`, `Credit_Consumption_Threshold_Alert_Recipients`, `Credit_Consumption_Tracker_Test_Mode` |
| Permission Set | `Credit_Consumption_Tracker_Access` |

Key fields on `Card_Consumption_Tracker__c`:

- **Identity:** `Card_API_Name__c`, `Card_Name__c`, `Is_Active__c`, `Is_Test__c`, `Is_Point_In_Time__c`
- **Thresholds:** `Daily_Threshold__c`, `Weekly_Threshold__c`, `Monthly_Threshold__c` (blank or 0 means no limit), `Total_Threshold_Percent__c` (blank or 0 disables the Total alert)
- **Email switches:** `Daily_Email_Enabled__c`, `Weekly_Email_Enabled__c`, `Monthly_Email_Enabled__c`, `Total_Email_Enabled__c`
- **Sent flags (ticked by you to stop an alert):** `Daily_Email_Sent__c`, `Weekly_Email_Sent__c`, `Monthly_Email_Sent__c`, `Total_Email_Sent__c`
- **Managed by the flow:** `*_Consumed__c`, `*_Baseline__c`, `Last_Snapshot__c`, `Day_Start__c`, `Week_Start__c`, `Month_Start__c`

> `Total_Threshold_Percent__c` must have enough precision to hold a value such as `85` (for example Number(5,2) or Percent). A Number(3,2) field only holds values up to 9.99.

## 1. Pull and deploy from Git

```bash
git clone https://github.com/Jashuva-P/Salesforce-Consumption-Cards-Tracker.git
cd Salesforce-Consumption-Cards-Tracker
sf org login web --alias <alias>
```

Deploy the source folder:

```bash
sf project deploy start --source-dir force-app --target-org <alias>
```

`Consumption_Tracker` is deployed with status **Draft**. It does nothing until you complete the setup below and activate it.

## 2. Salesforce setup and configuration

Complete these steps in the target org after the deployment.

1. **Check the email settings**
   - The flow sends all emails from the **Default Workflow User** (see step 7). Make sure that user has a valid email address.
   - Go to Setup → **Deliverability** and check that **Access level** is **All email**.

2. **Set the custom label values**
   - Go to Setup → **Custom Labels**.
   - `Credit_Daily_Consumption_Tracker_Email_Recipients`: comma-separated recipients of the daily report.
   - `Credit_Consumption_Threshold_Alert_Recipients`: comma-separated recipients of both threshold alert emails.
   - `Credit_Consumption_Tracker_Test_Mode`: set to `false` for normal operation. **The label is deployed as `true`**, so you must change it.

3. **Open Developer Console**
   - Click the Gear icon (Setup) at the top-right corner of the page, then click **Developer Console**. It opens in a new window.

4. **Open the Execute Anonymous window**
   - In the Developer Console menu bar, click **Debug**, then **Open Execute Anonymous Window** (or press **Ctrl + E** on Windows / **Cmd + E** on Mac).

5. **Copy and paste the Apex code**
   - Open the Google Doc containing the script: [Code for Creating Custom Setting Records For Credit Consumption Tracker](https://docs.google.com/document/d/1K63XbiQLd3SpBpp-7IeHZnpNJA8Uqsi9Cd7dhK7CONY/edit?usp=sharing).
   - Copy the Apex code and paste it into the **Enter Apex Code** window. Clear any existing code first.
   - The script creates, for every card returned by the Digital Wallet action:
     - one **real** record (`Is_Test__c = false`) and one **test** record (`Is_Test__c = true`, named `<CardApiName>_TEST`)
     - both **active**, with all four email switches on, `Total_Threshold_Percent__c = 85` and all sent flags off
     - `Is_Point_In_Time__c = true` for `DataStorageCard` only
     - display names: Customer Experience Intelligence, Data Storage Card, Einstein AI - Einstein 1, Flex Credits, Platform Services Card
   - Daily, Weekly and Monthly thresholds are left blank. You set them in step 9.

6. **Run the script**
   - **Dry run first:** make sure `DRY_RUN` is `true` (`Boolean DRY_RUN = true;`), then click **Execute** (or select only the script and click **Execute Highlighted** if the window contains other code). Open the log in the **Logs** tab, select **Debug Only**, and verify there are no errors and the expected record count is printed (2 records per card).
   - **Live run:** open the Execute Anonymous window again, change `DRY_RUN` to `false` and execute. Confirm in the log that every record shows `CREATED`.

7. **Identify the Default Workflow User**
   - Go to Setup → **Process Automation Settings**.
   - Note the user in the **Default Workflow User** field. The scheduled flow runs as this user.

8. **Assign the permission set**
   - Go to Setup → **Permission Sets** and open **Credit_Consumption_Tracker_Access**.
   - Confirm that **Custom Setting Definitions** includes `Card_Consumption_Tracker__c`.
   - Click **Manage Assignments** → **Add Assignment**, select the Default Workflow User from step 7, click **Next**, then **Assign**.
   - Anyone who will tick the sent flags needs access to manage the custom setting records.

9. **Calculate averages and set the thresholds**
   - Click the App Launcher (9-dots icon), search for **Consumption Cards** and open it.
   - For each card, review the usage data and calculate the average daily, weekly and monthly consumption.
   - Go to Setup → **Custom Settings** → **Card Consumption Tracker** → **Manage**.
   - Click **Edit** next to each card record and set **Daily Threshold**, **Weekly Threshold** and **Monthly Threshold** from those averages.
   - Optionally adjust **Total Threshold Percent** (default 85) and turn individual email switches off for cards that should not alert.
   - Leave all **Email Sent** boxes unticked.
   - Click **Save**. Do this for the real records. The test records are covered under **Test mode**.

10. **Verify and activate the flows**
    - Go to Setup → **Flows**.
    - Check that **Generic_String_Splitter** is **Active**. Activate it if it is not.
    - Open **Consumption_Tracker** and click **Activate**.
    - If you are replacing an older version, delete its paused interviews (Setup → **Paused Flow Interviews**). They keep running the old logic.

## 3. How alerts behave

- The flow starts at 06:00 UTC and runs 4 times, 6 hours apart. The first run waits 1 minute so the callout runs in a new transaction.
- **Daily, Weekly and Monthly alerts** need the card to be active, its email switch on, a threshold above 0, consumption above the threshold, and the matching sent flag unticked. Point-in-time cards never get these alerts.
- One email row per card is sent even if several periods are exceeded. The row names only the periods that are exceeded and not yet ticked.
- **Total alert** needs the card to be active, `Total_Email_Enabled__c` on, `Total_Threshold_Percent__c` above 0, total usage at or above it, and `Total_Email_Sent__c` unticked. It is sent as a separate email.
- **To stop an alert**, edit the card's record and tick the matching sent flag. It takes effect from the next run. Ticking one flag does not stop the other alerts.
- **Sent flags are cleared by the flow:**
  - `Daily_Email_Sent__c`: new day, new week, new month, or entitlement renewal
  - `Weekly_Email_Sent__c`: new week, new month, or entitlement renewal
  - `Monthly_Email_Sent__c`: new month, or entitlement renewal
  - `Total_Email_Sent__c`: usage drops more than 3 points below the threshold, or entitlement renewal
- A new month also restarts the weekly count, even mid-week.
- A period alert stops when its period closes, even if the flag was never ticked. A limit crossed after the 18:00 UTC run and before the day changes is not alerted by email.
- Period rollovers are detected on the first run after the date changes, using the Default Workflow User's time zone.

## 4. Test mode

Test mode changes only which records the flow reads: with `Credit_Consumption_Tracker_Test_Mode` set to `true` the flow uses the records with `Is_Test__c = true` instead of the real ones, and email subjects get a `[TEST]` prefix. Everything else behaves exactly as in a real run, including the 6-hour waits, the repeating alerts and the sent flags. **Test emails go to the same recipients as real emails.**

To test:

1. Set the test records' thresholds low enough for a breach, and untick their `*_Email_Sent__c` flags.
2. Set the recipient labels to your own address.
3. Set `Credit_Consumption_Tracker_Test_Mode` to `true`.
4. Run the flow and check the `[TEST]` emails. A full run takes about 18 hours. Each breach should be emailed again on the next run.
5. Tick a sent flag and check that its alert is not included in the following run.
6. Restore the recipient labels and set the test mode label back to `false`.
