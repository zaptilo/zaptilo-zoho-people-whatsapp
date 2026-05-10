# Zaptilo WhatsApp for Zoho People

> Send WhatsApp Business messages from Zoho People — leave approvals, attendance reminders, payslip notifications, onboarding messages, birthday / anniversary wishes. Free extension for Zoho Marketplace; pay-as-you-go INR pricing via Zaptilo.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zaptilo](https://img.shields.io/badge/powered_by-Zaptilo.ai-d97706)](https://zaptilo.ai)
[![Zoho Marketplace](https://img.shields.io/badge/Zoho-Marketplace-c8202f)](https://marketplace.zoho.com/)

## What it does

| Feature | Where |
|---|---|
| **Send WhatsApp** button | On Employee / Leave Request / Attendance records |
| **Conversation history** widget | On Employee detail pages |
| **Settings** widget | One-time API token setup |
| **Dashboard** widget | 30-day stats: sent / delivered / failed |
| **Custom Deluge functions** | `sendWhatsAppMessage` and `sendWhatsAppTemplate` callable from any Zoho People workflow |

## Use cases

- Leave Approved / Rejected → WhatsApp the employee instantly
- Daily attendance reminder for employees who haven't checked in
- Payslip notification at month-end with download link
- Onboarding sequence for new joiners (day 1, day 7, day 30)
- Birthday / work-anniversary auto-greeting on the day
- HR announcements pushed to all employees

## Install

### From Zoho Marketplace

1. Visit [Zoho Marketplace](https://marketplace.zoho.com/) → search "Zaptilo WhatsApp for People"
2. Click Install → choose your Zoho People org
3. Open Settings widget → paste your Zaptilo API token (free signup at [web.zaptilo.ai](https://web.zaptilo.ai))

### Manual install

```bash
git clone https://github.com/zaptilo/zaptilo-zoho-people-whatsapp.git
cd zaptilo-zoho-people-whatsapp
zet validate && zet pack
```

## Pricing

**Free** extension. You pay Zaptilo for messages sent (from ₹0.04/msg at volume, INR with GST invoice).

## Sister extensions

- [Zoho CRM](https://github.com/zaptilo/zaptilo-zoho-crm-whatsapp)
- [Zoho Books](https://github.com/zaptilo/zaptilo-zoho-books-whatsapp)
- [Zoho Invoice](https://github.com/zaptilo/zaptilo-zoho-invoice-whatsapp)
- [Zoho Desk](https://github.com/zaptilo/zaptilo-zoho-desk-whatsapp)
- [Zoho Recruit](https://github.com/zaptilo/zaptilo-zoho-recruit-whatsapp)

## Support

- Zaptilo: <https://zaptilo.ai>
- Email: connect@zaptilo.ai

## License

MIT — see [LICENSE](./LICENSE).
