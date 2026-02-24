# Jira Service Management - English Dialogue Scripts

A collection of English conversation scripts and templates for Jira Service Management conversational ticketing, virtual agents, and support workflows.

---

## Best Practices for Virtual Agent Messages

- **Keep messages short**: Include only essential information
- **Be considerate and neutral**: Avoid overly enthusiastic tones
- **Offer clear choices**: Present options that cover all customer needs

---

## 1. Ticket Creation Flow

### Opening Greeting
```
Hi! How can I help you today?
```

### Acknowledging Request
```
Thanks! I've raised a request for you. One of our agents will help you as soon as they can.
```

### Requesting More Information
```
Could you provide a few more details about your issue? This will help us resolve it faster.
```

### Confirming Ticket Creation
```
I've created a ticket for you. Your request number is [TICKET-ID]. You can track its status in the portal.
```

---

## 2. Common Service Request Scenarios

### Software Access Request
**Agent**: What software or application do you need access to?

**Customer**: I need access to [application name].

**Agent**: I've submitted your access request. The IT team will review it within 1-2 business days. You'll receive an email when access is granted.

### Password Reset
**Agent**: I can help you reset your password. Please confirm your email address on file.

**Customer**: [provides email]

**Agent**: I've sent a password reset link to your email. Please check your inbox and follow the instructions. The link expires in 24 hours.

### Hardware Request
**Agent**: What type of hardware do you need? (e.g., laptop, monitor, keyboard)

**Customer**: [specifies item]

**Agent**: I've created a hardware request for you. Our procurement team will contact you within 3 business days regarding availability and delivery.

### Incident Report
**Agent**: Can you describe what happened? Please include when it occurred and any error messages you saw.

**Customer**: [describes incident]

**Agent**: Thank you for reporting this. I've logged an incident ticket. Our team will investigate and update you on the resolution.

---

## 3. Status Update Conversations

### Checking Status
**Customer**: What's the status of my ticket?

**Agent**: Let me check that for you. [Ticket-ID] is currently [In Progress / Waiting for approval / Resolved]. [Additional context if available]

### Escalation
**Agent**: I've escalated your request to our senior support team. They will reach out to you within 4 hours.

### Resolution Confirmation
**Agent**: Your issue has been resolved. Please let us know if you need any further assistance. You can reopen this ticket within 7 days if the issue persists.

---

## 4. Intent Recognition Training Phrases

Use these phrases to train virtual agent intent flows:

### Access Request Intent
- "I need access to..."
- "Can I get permission for..."
- "I'd like to request access to..."
- "How do I get access to..."

### Password Reset Intent
- "I forgot my password"
- "I need to reset my password"
- "I'm locked out of my account"
- "Password reset please"

### Hardware Request Intent
- "I need a new laptop"
- "Can I get a monitor?"
- "Requesting equipment"
- "I need hardware"

### Incident Report Intent
- "Something is broken"
- "I'm getting an error"
- "The system is down"
- "I need to report an issue"

---

## 5. Closing Phrases

### Successful Resolution
```
Is there anything else I can help you with today?
```

### Pending Resolution
```
We're working on your request. You'll receive an update soon. Thank you for your patience.
```

### Transfer to Human Agent
```
I'm connecting you with one of our agents who can better assist you. Please hold for a moment.
```

### End of Conversation
```
Thank you for contacting us. Have a great day!
```

---

## 6. Error Handling Responses

### Unclear Request
```
I didn't quite understand that. Could you rephrase or choose from the options below?
```

### Out of Scope
```
I can help with [list of supported topics]. Would you like to speak with a human agent for other requests?
```

### System Issue
```
I'm having trouble processing your request right now. Please try again in a few minutes or contact support directly.
```

---

*For more information, see [Atlassian Jira Service Management documentation](https://support.atlassian.com/jira-service-management-cloud/).*
