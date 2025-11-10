# Armor Mobile Gap Filler - n8n Workflow Setup Guide

## Overview
The **Armor Mobile Gap Filler** is an intelligent automation that detects canceled or rescheduled appointments in Google Calendar and automatically fills open slots by reaching out to qualified leads via SMS or email. When a lead replies "YES," it books the appointment automatically.

## Features
✅ **Real-time Calendar Monitoring** - Detects cancellations instantly  
✅ **Smart Lead Qualification** - Finds the best leads based on service type, status, and contact history  
✅ **Quiet Hours Respect** - Won't send messages between 8pm-8am  
✅ **Personalized Outreach** - Custom SMS/email messages with booking links  
✅ **Auto-Booking** - Books the slot when leads reply "YES"  
✅ **Two-Wave Strategy** - Sends to more leads after 45 minutes if no response  
✅ **Complete Analytics** - Logs all outreach, replies, and bookings  

---

## Prerequisites

### 1. Required Services & Credentials
You'll need accounts and credentials for:

- **Google Calendar** (OAuth2)
- **Supabase** (Database for leads, outreach logs, bookings)
- **Twilio** (SMS messaging)
- **Gmail** (Email messaging - OAuth2)

### 2. Database Schema
Before importing the workflow, create these tables in Supabase:

```sql
-- Leads table
CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(255),
  phone VARCHAR(20),
  service_interest VARCHAR(100), -- 'epoxy', 'painting', 'flooring', 'coating', etc.
  city VARCHAR(100),
  state VARCHAR(50),
  zip_code VARCHAR(10),
  status VARCHAR(50), -- 'warm', 'customer', 'quoted', 'follow_up', 'cold'
  last_contact_date TIMESTAMP,
  last_contact_method VARCHAR(50),
  last_contact_message TEXT,
  do_not_contact BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Outreach log table
CREATE TABLE outreach_log (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  lead_id UUID REFERENCES leads(id),
  gap_id VARCHAR(255), -- Google Calendar Event ID
  method VARCHAR(20), -- 'sms' or 'email'
  message TEXT,
  sent_at TIMESTAMP,
  wave INTEGER, -- 1 or 2
  status VARCHAR(50), -- 'sent', 'booked', 'no_response'
  reply_received_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Bookings table
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  lead_id UUID REFERENCES leads(id),
  calendar_event_id VARCHAR(255),
  booked_at TIMESTAMP,
  booking_method VARCHAR(50), -- 'gap_filler_auto', 'manual', etc.
  start_time TIMESTAMP,
  end_time TIMESTAMP,
  status VARCHAR(50), -- 'confirmed', 'completed', 'canceled'
  created_at TIMESTAMP DEFAULT NOW()
);

-- Analytics table
CREATE TABLE gap_filler_analytics (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  gap_id VARCHAR(255),
  start_time TIMESTAMP,
  service_type VARCHAR(100),
  leads_contacted_wave_1 INTEGER,
  leads_contacted_wave_2 INTEGER,
  total_leads_contacted INTEGER,
  booked BOOLEAN,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_leads_service ON leads(service_interest);
CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_leads_last_contact ON leads(last_contact_date);
CREATE INDEX idx_outreach_gap ON outreach_log(gap_id);
CREATE INDEX idx_outreach_lead ON outreach_log(lead_id);
```

---

## Installation Steps

### Step 1: Import the Workflow
1. Open your n8n instance
2. Click **Workflows** → **Import**
3. Select the `armor_mobile_gap_filler.json` file
4. Click **Import**

### Step 2: Configure Credentials

#### Google Calendar (OAuth2)
1. Go to **Settings** → **Credentials** → **New**
2. Select **Google Calendar OAuth2 API**
3. Name it: `Google Calendar - Armor Mobile`
4. Follow OAuth flow to authorize
5. Ensure calendar has read/write permissions

#### Supabase
1. Go to **Settings** → **Credentials** → **New**
2. Select **Supabase**
3. Name it: `Supabase - Armor Mobile`
4. Enter:
   - **Host**: Your Supabase project URL (e.g., `https://xxxxx.supabase.co`)
   - **Service Role Key**: Found in Supabase Project Settings → API

#### Twilio
1. Go to **Settings** → **Credentials** → **New**
2. Select **Twilio API**
3. Name it: `Twilio - Armor Mobile`
4. Enter:
   - **Account SID**: From Twilio Console
   - **Auth Token**: From Twilio Console

#### Gmail (OAuth2)
1. Go to **Settings** → **Credentials** → **New**
2. Select **Gmail OAuth2**
3. Name it: `Gmail - Armor Mobile`
4. Follow OAuth flow to authorize

### Step 3: Set Environment Variables
In n8n, go to **Settings** → **Variables** and add:

```
TWILIO_PHONE_NUMBER = +1234567890  (your Twilio number)
SENDER_EMAIL = youremail@armormobile.com
```

### Step 4: Configure Webhook URLs

#### For Reply Listener
1. Open the workflow
2. Find the **Webhook - Reply Listener** node
3. Copy the **Production URL**
4. Configure in Twilio:
   - Go to Twilio Console → Phone Numbers → Your Number
   - Set **Messaging Webhook** to the copied URL
   - Method: HTTP POST

5. For Gmail replies, set up forwarding or use Gmail API webhook (advanced)

### Step 5: Customize Booking Link
In the **Generate Personalized Message** node, update this line:
```javascript
const bookingLink = `https://armormobile.com/book?gap=${gap.gapId}&lead=${lead.id}`;
```
Replace with your actual booking page URL.

---

## How It Works

### 1. **Calendar Monitoring**
- Checks Google Calendar every minute for changes
- Detects when events are canceled (status = 'cancelled')

### 2. **Gap Validation**
- Ensures gap is in the future
- Checks gap is at least 60 minutes long
- Extracts service type from event summary/description

### 3. **Lead Selection (Wave 1)**
- Queries database for qualified leads:
  - Matches service type (epoxy, painting, etc.)
  - Status is warm, customer, quoted, or follow_up
  - Not contacted in last 14 days
  - Has valid phone or email
  - Not on do-not-contact list
- Prioritizes past customers
- Selects up to 10 leads

### 4. **Quiet Hours Check**
- If current time is 8pm-8am, delays until 8am
- Otherwise proceeds immediately

### 5. **Personalized Outreach**
- Generates custom message:
  > "Hey {{first_name}} — this is Armor Mobile. A spot just opened {{slot_window}} for {{service_hint}}. Want it? Reply YES or book here: {{booking_link}}"
- Sends via SMS (if phone available) or Email
- Logs all outreach to database

### 6. **Reply Detection**
- Webhook listens for replies
- Detects "YES" or variations (Y, 1, BOOK)
- Finds matching outreach from last 2 hours

### 7. **Auto-Booking**
- Retrieves calendar event
- Updates event with customer name
- Marks as "BOOKED via Gap Filler"
- Logs booking to database
- Sends confirmation SMS

### 8. **Wave 2 (45 Minutes Later)**
- Waits 45 minutes
- Checks if gap is still open
- If yes, contacts next 10 qualified leads
- Same process repeats

---

## Testing the Workflow

### Test 1: Create a Test Cancellation
1. Create an appointment in Google Calendar
2. Add service type in summary (e.g., "Epoxy Installation")
3. Cancel the appointment
4. Watch workflow execute

### Test 2: Simulate Reply
Send a POST request to the webhook:
```bash
curl -X POST https://your-n8n-instance.com/webhook/armor-gap-reply \
  -H "Content-Type: application/json" \
  -d '{
    "From": "+1234567890",
    "Body": "YES"
  }'
```

### Test 3: Check Database
```sql
-- View outreach log
SELECT * FROM outreach_log ORDER BY sent_at DESC LIMIT 10;

-- View bookings
SELECT * FROM bookings ORDER BY booked_at DESC LIMIT 10;

-- View analytics
SELECT * FROM gap_filler_analytics ORDER BY created_at DESC LIMIT 10;
```

---

## Customization Options

### Adjust Wait Time Between Waves
In the **Wait 45 Minutes for Replies** node:
- Change `amount` from `45` to your preferred minutes

### Change Minimum Gap Duration
In the **Validate Gap & Extract Details** node:
- Find line: `if (durationMinutes < 60)`
- Change `60` to your minimum minutes

### Modify Quiet Hours
In the **Check Quiet Hours (8pm-8am)** node:
- Find: `const isQuietHours = hour >= 20 || hour < 8;`
- Change `20` (8pm) and `8` (8am) to your preferred hours

### Add More Service Types
In the **Validate Gap & Extract Details** node:
- Add more conditions:
```javascript
else if (combinedText.includes('your-service')) serviceType = 'your-service';
```

### Increase Lead Count
In **Find Qualified Leads (Supabase)** and **Find Wave 2 Leads** nodes:
- Change `LIMIT 10` to your desired number

---

## Monitoring & Analytics

### View Workflow Executions
- In n8n: **Workflows** → **Armor Mobile Gap Filler** → **Executions**
- Check for errors or successful runs

### Key Metrics to Track
```sql
-- Conversion rate
SELECT 
  COUNT(DISTINCT gap_id) as total_gaps,
  COUNT(DISTINCT CASE WHEN booked THEN gap_id END) as gaps_filled,
  ROUND(100.0 * COUNT(DISTINCT CASE WHEN booked THEN gap_id END) / COUNT(DISTINCT gap_id), 2) as fill_rate
FROM gap_filler_analytics;

-- Average leads contacted per gap
SELECT AVG(total_leads_contacted) as avg_leads_per_gap
FROM gap_filler_analytics;

-- Response time analysis
SELECT 
  AVG(EXTRACT(EPOCH FROM (reply_received_at - sent_at))/60) as avg_response_minutes
FROM outreach_log
WHERE status = 'booked';
```

---

## Troubleshooting

### Issue: No messages being sent
**Check:**
- Credentials are properly configured
- Leads exist in database with valid contact info
- Quiet hours aren't blocking sends
- Calendar trigger is active

### Issue: Replies not detected
**Check:**
- Webhook URL is correctly configured in Twilio
- Phone number matches exactly (include +1)
- Reply is within 2 hours of outreach

### Issue: Bookings not appearing in calendar
**Check:**
- Google Calendar credentials have write permissions
- Calendar event ID is valid
- Event hasn't been permanently deleted

### Issue: Wave 2 not sending
**Check:**
- Wait node is configured with `resume: true`
- Webhook ID is unique
- Gap wasn't filled in Wave 1

---

## Best Practices

1. **Start Small**: Test with 2-3 leads per wave first
2. **Monitor Daily**: Check executions and analytics daily for first week
3. **Refine Messages**: A/B test message variations
4. **Update Lead Data**: Keep lead service interests and status current
5. **Respect Preferences**: Honor do-not-contact flags immediately
6. **Track ROI**: Measure time saved vs. manual outreach

---

## Support & Updates

For issues or questions:
1. Check n8n execution logs for error details
2. Review Supabase logs for database errors
3. Test individual nodes in isolation
4. Verify all credentials are valid and not expired

---

## License & Credits

Created for Armor Mobile to automate schedule gap filling and maximize lead engagement.

**Version**: 1.0  
**Last Updated**: November 9, 2025  
**Author**: Armor Mobile Development Team
