# Order and inventory automation (n8n)

An n8n workflow that turns a Tally order form submission into a logged order with a confirmation email, raises a low-stock alert when an ordered product is running out, and sends a pickup reminder for orders due today.

The workflow file in this repository is `My workflow (2).json`. Import that file into n8n; it is the only workflow in the repo.

## What it does

The workflow has two independent entry points.

**1. Order intake.** A new Tally submission starts the first path.

```text
Tally Trigger ──▶ Edit Fields ──▶ Append row in sheet ──┬──▶ Send a message ──▶ Update row in sheet
                                                       └──▶ Get row(s) in sheet1 ──▶ If1 ──▶ Send a message2
```

**2. Daily pickup reminders.** A schedule starts the second path.

```text
Schedule Trigger (10:00) ──▶ Get row(s) in sheet ──▶ If ──▶ Send a message1 ──▶ Update row in sheet1
```

## Nodes

| Node | Type | Role |
| :--- | :--- | :--- |
| `Tally Trigger` | `n8n-nodes-tallyforms.tallyTrigger` v2 | Fires on each submission to the Tally form `formId: yXYjYW`. This is the Tally trigger node, not a generic webhook node. |
| `Edit Fields` | `n8n-nodes-base.set` v3.5 | Re-declares six raw Tally question values so the next node can reference them by name. |
| `Append row in sheet` | Google Sheets v4.7 | Appends the order to `Sheet1`, generating the order ID and normalising the phone number. |
| `Send a message` | Gmail v2.2 | Sends the order confirmation to the customer. |
| `Update row in sheet` | Google Sheets v4.7 | Sets `Confirmation_Sent` on the matching `Order_ID`. |
| `Get row(s) in sheet1` | Google Sheets v4.7 | Reads `Sheet2` for the ordered product, filtered on `Product`. |
| `If1` | If v2.4 | Compares the product's `Stock_Quantity` with 5. |
| `Send a message2` | Gmail v2.2 | Sends the low-stock alert to store management. |
| `Schedule Trigger` | `n8n-nodes-base.scheduleTrigger` v1.4 | Runs daily at 10:00 in the n8n instance's timezone. |
| `Get row(s) in sheet` | Google Sheets v4.7 | Reads every row of `Sheet1`. |
| `If` | If v2.4 | Compares `Pickup_Date` with today's date. |
| `Send a message1` | Gmail v2.2 | Sends the pickup reminder to the customer. |
| `Update row in sheet1` | Google Sheets v4.7 | Sets `Reminder_Sent` on the matching `Order_ID`. |

## What the `Edit Fields` node actually does

It only re-declares six raw Tally question values, with the same names and the same values it received. There is no renaming, no formatting and no calculated field in it:

| Assignment name | Value |
| :--- | :--- |
| `question_j5MLx6.value` | `{{ $json.question_j5MLx6.value }}` |
| `question_21kLrA.value` | `{{ $json.question_21kLrA.value }}` |
| `question_lKALpp.value` | `{{ $json.question_lKALpp.value }}` |
| `question_ZvVlJa.value` (number) | `{{ $json.question_ZvVlJa.value }}` |
| `question_NMVL0W.value` | `{{ $json.question_NMVL0W.value }}` |
| `question_x4Q2ZJ.value` | `{{ $json.question_x4Q2ZJ.value }}` |

The order fields are produced later, inside the append node:

- `Order_ID` is generated there: `'ORD-' + $now.toFormat('yyyyMMdd') + '-' + Math.floor(100 + Math.random() * 900)`, giving values such as `ORD-20261213-417`.
- `Phone` is normalised there: `String($json.question_lKALpp.value).replace('+', '')`.
- `Confirmation_Sent` and `Reminder_Sent` are written as `0`.

## Google Sheets schema

**`Sheet1` (orders)** holds the nine columns the append node writes:

`Order_ID` | `Customer_Name` | `Email` | `Phone` | `Product` | `Quantity` | `Pickup_Date` | `Confirmation_Sent` | `Reminder_Sent`

`Pickup_Date` must be stored as `yyyy-MM-dd`, because the daily `If` node compares it with `$now.toFormat('yyyy-MM-dd')` as a string equality.

**`Sheet2` (inventory)** is read for two columns only: `Product` and `Stock_Quantity`. The lookup filters `Sheet2` on `Product` matching the ordered product. The threshold is not read from the sheet: `If1` compares `Number($json.Stock_Quantity)` with a hardcoded `5`. Columns such as `Low_Stock_Threshold` and `Unit` are never used by the workflow.

## Order ID, phone and flags

- **Confirmation flag.** `Update row in sheet` matches on `Order_ID` and writes `Confirmation_Sent = 1` only if the Gmail node returned a message id, otherwise `0`.
- **Reminder flag.** `Update row in sheet1` matches on `Order_ID` and writes `Reminder_Sent = 1` under the same condition after the reminder email.

## Setup

1. **Import the workflow.** In n8n, open the workflow menu and choose **Import from File**, then select `My workflow (2).json`.
2. **Relink every credential.** All five Google Sheets nodes and all three Gmail nodes need your own credentials, and the Tally trigger needs a Tally API credential. The exported file only carries credential references, so each node has to be opened and pointed at an account in your instance.
3. **Set the spreadsheet.** The nodes currently point at the author's `Data of Supermarket` document. Replace the document ID in all five Google Sheets nodes with your own, and check that the tabs are named `Sheet1` (`gid=0`) and `Sheet2`.
4. **Set the alert recipient.** `Send a message2` has a hardcoded personal Gmail address in `sendTo`. Replace it with the address that should receive low-stock alerts.
5. **Check the form field IDs.** The `Edit Fields` node and the append node reference Tally question IDs (`question_j5MLx6`, `question_21kLrA`, and so on). These come from the author's form `yXYjYW`; a different form will have different IDs.
6. **Activate the workflow** so the Tally trigger listens and the daily schedule runs.

## Behaviour and limits

- **No retry and no error branch.** None of the nodes has `retryOnFail` or `continueOnFail` set, and no error workflow is attached. A failing Sheets or Gmail call ends that execution at the failing node.
- **The reminder has no sent check.** `Reminder_Sent` is written by `Update row in sheet1`, but no node reads it and there is no condition on it. The only condition in the reminder path is `Pickup_Date` equalling today, so a second run on the same day sends the reminder again.
- **Unconnected branches.** Only the true output of `If` and of `If1` is wired. The false outputs lead nowhere, and `Update row in sheet` has no outgoing connection.
- **Order IDs are not guaranteed unique.** The suffix is a random three-digit number, so two orders on the same day can receive the same `Order_ID`.
- **No duplicate check on intake.** Each Tally submission appends a new row.
