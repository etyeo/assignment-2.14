# assignment-2.14
## 1️⃣ Does SNS guarantee exactly-once delivery to subscribers?

**Amazon SNS (Simple Notification Service)** provides **at-least-once delivery**, not exactly-once.

This means:
- A message is **guaranteed to be delivered** to each subscribed endpoint **at least one time**, but **it may be delivered more than once** (due to retries or transient errors).
- **Ordering is not guaranteed** for **Standard SNS topics**, but **FIFO SNS topics** provide both **ordering and deduplication**.

> 💡 **Best practice:** Design subscribers (Lambda, SQS consumers, etc.) to be **idempotent**, so repeated messages don’t cause duplicate processing.

**Example:**
If an SNS topic triggers an order-processing Lambda, ensure it checks whether an order ID has already been processed before executing the logic again.

---

## 2️⃣ What is the purpose of a Dead-letter Queue (DLQ)?

A **Dead-letter Queue (DLQ)** is used to **capture messages that fail to process successfully** after multiple retries.

- **SQS DLQ:** Messages that exceed `maxReceiveCount` move to the DLQ.  
- **SNS DLQ:** Attached to a subscription; undelivered messages after retries go to the DLQ.  
- **EventBridge DLQ:** Captures failed event deliveries to targets.

**Purpose:**
- Prevent message loss.  
- Isolate problematic (“poison”) messages for analysis.  
- Allow debugging and manual reprocessing.  
- Improve overall reliability and fault tolerance in message-driven systems.

---

## 3️⃣ How to enable email notifications when messages are added to a DLQ

You can use **CloudWatch** + **SNS** to receive email alerts when messages appear in a DLQ.

### Steps:
1. Open **CloudWatch → Alarms → Create Alarm**.  
2. Select the DLQ’s metric: `ApproximateNumberOfMessagesVisible`.  
3. Set condition: `>= 1` message for `1` evaluation period.  
4. **Add an action:**
   - Choose an **SNS topic** (e.g., `DLQ-Alerts`) for notifications.  
   - Create it if necessary.  
5. **Subscribe your email** to that SNS topic and confirm the subscription.  
6. When a message lands in the DLQ, CloudWatch triggers the alarm → SNS sends an **email alert**.

> 🔔 **Alternative:** Use a Lambda function triggered by the DLQ to publish a customized alert to an SNS topic or send emails programmatically.

---

## ✅ Summary

| Concept | Description |
|----------|--------------|
| **SNS Delivery** | At-least-once; duplicates possible |
| **DLQ Purpose** | Captures undeliverable messages for analysis |
| **Email Alerts** | CloudWatch Alarm + SNS Topic subscription |

---

### 📘 Example Repository Setup

```bash
mkdir sns-dlq-email-alerts && cd $_
git init
echo "# SNS DLQ Email Alerts" > README.md
git add README.md
git commit -m "Add SNS DLQ delivery and email alert documentation"
git remote add origin https://github.com/<your-username>/sns-dlq-email-alerts.git
git branch -M main
git push -u origin main
