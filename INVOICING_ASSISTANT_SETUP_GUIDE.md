# Armor Mobile Invoicing Assistant - Setup Guide

## Overview
The **Armor Mobile Invoicing Assistant** fully automates invoice generation, QuickBooks synchronization, payment tracking, and automated reminders for overdue accounts.

---

## 🎯 What This System Does

### Automatic Invoice Generation
- Triggers when job marked "completed"
- Creates professional HTML invoices with line items
- Calculates subtotal, tax, and total automatically
- Generates unique invoice numbers

### QuickBooks Integration
- Syncs invoices to QuickBooks Online instantly
- Creates matching invoice entries with all line items
- Updates payment status when paid
- Maintains accurate books without manual entry

### Customer Notifications
- Sends invoice via email (HTML formatted)
- Sends SMS with payment link (if phone available)
- Professional branding and design
- One-click payment option

### Payment Processing
- Tracks payments automatically
- Supports full and partial payments
- Updates invoice status in real-time
- Sends payment confirmations

### Smart Reminders
- **Day 3**: Friendly reminder
- **Day 7**: Firmer but polite
- **Day 14**: Urgent notice
- Stops automatically when paid

---

## 📦 Prerequisites

### Required Services

1. **Supabase** (Database)
   - Stores jobs, invoices, payments, reminders
   - Free tier available

2. **QuickBooks Online** (Accounting)
   - For automatic bookkeeping
   - Standard subscription needed

3. **Twilio** (SMS)
   - Send invoice notifications and reminders
   - ~$0.0079 per message

4. **Gmail** (Email)
   - Send HTML invoices
   - Free to use

5. **n8n** (Automation Platform)
   - Self-hosted or cloud
   - Free self-hosted option

### Database Schema

Run this SQL in Supabase:

```sql
-- Jobs table (tracks completed work)
CREATE TABLE jobs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  job_number VARCHAR(50) UNIQUE NOT NULL,
  customer_id UUID REFERENCES leads(id),
  service_type VARCHAR(100),
  description TEXT,
  start_date DATE,
  completion_date DATE,
  status VARCHAR(50), -- 'in_progress', 'completed', etc.
  total_amount DECIMAL(10,2),
  tax_rate DECIMAL(5,4) DEFAULT 0.0875,
  tax_amount DECIMAL(10,2),
  subtotal DECIMAL(10,2),
  notes TEXT,
  invoiced BOOLEAN DEFAULT false,
  invoice_number VARCHAR(50),
  invoice_sent_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Job line items (detailed services)
CREATE TABLE job_line_items (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  job_id UUID REFERENCES jobs(id),
  description TEXT,
  quantity DECIMAL(10,2),
  unit_price DECIMAL(10,2),
  amount DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Invoices table
CREATE TABLE invoices (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  invoice_number VARCHAR(50) UNIQUE NOT NULL,
  job_id UUID REFERENCES jobs(id),
  customer_id UUID REFERENCES leads(id),
  invoice_date TIMESTAMP,
  due_date TIMESTAMP,
  subtotal DECIMAL(10,2),
  tax_rate DECIMAL(5,4),
  tax_amount DECIMAL(10,2),
  total_amount DECIMAL(10,2),
  amount_paid DECIMAL(10,2) DEFAULT 0,
  amount_due DECIMAL(10,2),
  payment_status VARCHAR(50), -- 'pending', 'partial', 'paid'
  line_items JSONB,
  html_content TEXT,
  payment_link VARCHAR(500),
  sent_at TIMESTAMP,
  last_payment_date TIMESTAMP,
  reminder_count INTEGER DEFAULT 0,
  last_reminder_sent TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Payments table
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  invoice_id UUID REFERENCES invoices(id),
  invoice_number VARCHAR(50),
  amount DECIMAL(10,2),
  payment_method VARCHAR(50), -- 'credit_card', 'bank_transfer', 'check', etc.
  payment_reference VARCHAR(100),
  payment_date TIMESTAMP,
  notes TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Reminder log
CREATE TABLE reminder_log (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  invoice_id UUID REFERENCES invoices(id),
  invoice_number VARCHAR(50),
  reminder_number INTEGER,
  days_overdue INTEGER,
  amount_due DECIMAL(10,2),
  sent_via VARCHAR(50), -- 'sms', 'email', 'sms_and_email'
  sent_at TIMESTAMP,
  urgency VARCHAR(20), -- 'polite', 'firm', 'urgent'
  created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_jobs_status ON jobs(status);
CREATE INDEX idx_jobs_invoiced ON jobs(invoiced);
CREATE INDEX idx_invoices_status ON invoices(payment_status);
CREATE INDEX idx_invoices_due_date ON invoices(due_date);
CREATE INDEX idx_invoices_number ON invoices(invoice_number);
CREATE INDEX idx_payments_invoice ON payments(invoice_id);
```

---

## 🚀 Installation Steps

### Step 1: Import Workflow

1. Open your n8n instance
2. Click **Workflows** → **Import**
3. Select `armor_mobile_invoicing_assistant.json`
4. Click **Import**

### Step 2: Configure Credentials

#### Supabase
1. **Settings** → **Credentials** → **New**
2. Select **Supabase**
3. Name: `Supabase - Armor Mobile`
4. Host: `https://xxxxx.supabase.co`
5. Service Role Key: From Supabase Project Settings → API

#### QuickBooks Online
1. **Settings** → **Credentials** → **New**
2. Select **QuickBooks OAuth2 API**
3. Name: `QuickBooks - Armor Mobile`
4. Follow OAuth flow to authorize
5. Grant read/write permissions for invoices

#### Twilio
1. **Settings** → **Credentials** → **New**
2. Select **Twilio API**
3. Name: `Twilio - Armor Mobile`
4. Account SID: From Twilio Console
5. Auth Token: From Twilio Console

#### Gmail
1. **Settings** → **Credentials** → **New**
2. Select **Gmail OAuth2**
3. Name: `Gmail - Armor Mobile`
4. Follow OAuth flow to authorize

### Step 3: Set Environment Variables

In n8n **Settings** → **Variables**:

```
TWILIO_PHONE_NUMBER = +1234567890
SENDER_EMAIL = youremail@armormobile.com
```

### Step 4: Configure Webhooks

#### Job Completed Webhook
1. Find **Webhook - Job Completed** node
2. Copy **Production URL**: `https://your-n8n.com/webhook/job-completed`
3. Use this URL when marking jobs complete in your system

#### Payment Received Webhook
1. Find **Webhook - Payment Received** node
2. Copy **Production URL**: `https://your-n8n.com/webhook/payment-received`
3. Configure in your payment processor (Stripe, Square, etc.)

### Step 5: Customize Invoice Template

In the **Generate HTML Invoice** node, update:

```javascript
// Your business address
Make checks payable to: Armor Mobile
[Your Business Address]

// Payment link domain
const paymentLink = `https://armormobile.com/pay/${invoice.invoice_number}`;
```

### Step 6: Activate Workflow

1. Click the **Inactive** toggle → **Active**
2. The workflow is now running!

---

## 🧪 Testing

### Test 1: Create Invoice

POST to job-completed webhook:

```bash
curl -X POST https://your-n8n.com/webhook/job-completed \
  -H "Content-Type: application/json" \
  -d '{
    "job_id": "your-job-uuid"
  }'
```

Expected: Invoice created, saved to DB, synced to QuickBooks, sent to customer

### Test 2: Process Payment

POST to payment-received webhook:

```bash
curl -X POST https://your-n8n.com/webhook/payment-received \
  -H "Content-Type: application/json" \
  -d '{
    "invoice_number": "INV-20251109-1234",
    "amount": "850.00",
    "payment_method": "credit_card",
    "transaction_id": "txn_abc123"
  }'
```

Expected: Payment logged, invoice updated, confirmation sent

### Test 3: Check Reminders

Wait for 9am or manually trigger **Daily Reminder Check**

Expected: Overdue invoices found, reminders sent

---

## 📊 How to Use

### When Job is Completed

1. Mark job as `status = 'completed'` in your database
2. Call the job-completed webhook with `job_id`
3. System automatically:
   - Generates invoice
   - Syncs to QuickBooks
   - Emails/texts customer
   - Updates job as invoiced

### When Payment is Received

Your payment processor should automatically call the webhook with:
- `invoice_number`
- `amount`
- `payment_method`
- `transaction_id`

System updates everything automatically.

### Monitoring Overdue Invoices

Check database for overdue invoices:

```sql
SELECT 
  invoice_number,
  customer_id,
  amount_due,
  due_date,
  EXTRACT(DAY FROM (NOW() - due_date)) as days_overdue,
  reminder_count
FROM invoices
WHERE payment_status IN ('pending', 'partial')
  AND due_date < NOW()
ORDER BY due_date ASC;
```

---

## 🎨 Customization

### Change Tax Rate

In **Generate Invoice Data** node:

```javascript
const taxRate = parseFloat(item.tax_rate || 0.0875); // Change 0.0875 to your rate
```

### Modify Payment Terms

In **Generate Invoice Data** node:

```javascript
const dueDate = new Date(now);
dueDate.setDate(dueDate.getDate() + 30); // Change 30 to your terms
```

### Adjust Reminder Schedule

In **Find Overdue Invoices** query, change:
- `>= 3` (first reminder at 3 days)
- `>= 7` (second reminder at 7 days)
- `>= 14` (third reminder at 14 days)

### Customize Messages

In **Generate Reminder Message** node, edit the SMS/email templates

---

## 📈 Reporting & Analytics

### Key Metrics Query

```sql
-- Invoice performance
SELECT 
  COUNT(*) as total_invoices,
  SUM(total_amount) as total_billed,
  SUM(amount_paid) as total_collected,
  SUM(amount_due) as outstanding,
  AVG(EXTRACT(DAY FROM (last_payment_date - invoice_date))) as avg_days_to_payment
FROM invoices
WHERE invoice_date >= NOW() - INTERVAL '30 days';

-- Reminder effectiveness
SELECT 
  reminder_number,
  COUNT(*) as sent,
  urgency,
  AVG(days_overdue) as avg_days_overdue
FROM reminder_log
WHERE sent_at >= NOW() - INTERVAL '30 days'
GROUP BY reminder_number, urgency
ORDER BY reminder_number;

-- Payment methods
SELECT 
  payment_method,
  COUNT(*) as transactions,
  SUM(amount) as total_amount
FROM payments
WHERE payment_date >= NOW() - INTERVAL '30 days'
GROUP BY payment_method;
```

---

## 🔧 Troubleshooting

### Invoice Not Sent

**Check:**
- Job has `status = 'completed'` and `invoiced = false`
- Customer has valid email or phone
- Webhook was called with correct `job_id`
- Gmail/Twilio credentials are valid

### QuickBooks Not Syncing

**Check:**
- QuickBooks OAuth token hasn't expired (refresh if needed)
- Customer exists in QuickBooks
- Invoice number is unique
- Line items are properly formatted

### Reminders Not Sending

**Check:**
- Schedule trigger is active (9am daily)
- Invoices are actually overdue
- `reminder_count` is incrementing correctly
- SMS/Email credentials are valid

### Payment Not Recording

**Check:**
- Webhook payload includes all required fields
- `invoice_number` matches exactly
- Amount is a valid number
- Payment processor webhook is configured correctly

---

## 💡 Best Practices

1. **Test thoroughly** before going live
2. **Monitor first week** of invoices daily
3. **Review QuickBooks** sync weekly for accuracy
4. **Update customer info** regularly
5. **Archive old data** to keep database fast
6. **Back up database** before major changes
7. **Track metrics** to measure ROI

---

## 📞 Support

**Email**: n.c.carter05@gmail.com  
**Phone**: 913-242-9762

---

## ✅ Success Checklist

- [ ] Supabase database created with all tables
- [ ] n8n workflow imported
- [ ] All credentials configured
- [ ] Environment variables set
- [ ] Invoice template customized
- [ ] Webhooks configured
- [ ] Test invoice sent successfully
- [ ] Test payment processed
- [ ] QuickBooks sync verified
- [ ] Reminder system tested
- [ ] Workflow activated

---

**You're ready to automate your invoicing! 🚀**
