# 📧 WackyFlip-Newsletter

**Email Campaign & Subscription Management for Wacky Flip**

`WackyFlip-Newsletter` is the system behind **email subscriptions**, **campaign launches**, and **early access signups** for [wackyflip.com](https://wackyflip.com). It allows the Wacky Flip team to design, schedule, and send marketing updates, tournament announcements, and exclusive invites directly to player inboxes.

---

## 🎯 Features

| Feature                         | Description                                                              |
| ------------------------------- | ------------------------------------------------------------------------ |
| 📨 Subscription Management      | Players can easily subscribe/unsubscribe to Wacky Flip emails            |
| 📅 Campaign Scheduling          | Launch marketing emails and newsletters at specific dates/times          |
| 🏆 Early Access Signup          | Collect and manage beta/preview program signups                          |
| 🎨 Template System              | Reusable HTML email templates with localization support                  |
| 📊 Analytics                    | Track open rates, click-throughs, and campaign performance               |
| 🔐 GDPR & Privacy Compliance    | Fully compliant with email marketing regulations                         |
| 🌍 Multi-Language Support       | Works with `WackyFlip-Locale` for localized email content                |
| 🔗 Integration with Game Events | Sync announcements with `WackyFlip-Newsfeed` and `WackyFlip-Tournaments` |

---

## 🛠 Tech Stack

* **Backend:** Node.js + Express
* **Frontend:** React (Next.js) + TailwindCSS
* **Database:** PostgreSQL / MongoDB (subscriber storage)
* **Email Service:** SendGrid / Amazon SES / Mailgun
* **Auth:** JWT or OAuth2 for admin panel
* **Integrations:** `WackyFlip-CMS`, `WackyFlip-Locale`, `WackyFlip-Newsfeed`

---

## 📁 Repository Structure

```
WackyFlip-Newsletter/
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── services/emailService.js
├── frontend/
│   ├── components/
│   │   ├── SubscribeForm.tsx
│   │   ├── CampaignEditor.tsx
│   │   └── AnalyticsDashboard.tsx
│   ├── pages/
│   └── styles/
├── templates/
│   ├── default.html
│   ├── tournament-update.html
│   └── early-access.html
└── README.md
```

---

## 🚀 Getting Started

1. Clone the repository:

```bash
git clone https://github.com/wackyflipgame/WackyFlip-Newsletter.git
cd WackyFlip-Newsletter
npm install
```

2. Configure environment variables in `.env`:

```
DATABASE_URL=your-database-uri
EMAIL_API_KEY=your-email-service-api-key
FRONTEND_URL=https://wackyflip.com
```

3. Run in development mode:

```bash
npm run dev
```

4. Example subscription form usage:

```tsx
import SubscribeForm from '@/components/SubscribeForm';

<SubscribeForm topic="tournaments" />
```

---

## 📬 Contribution Guidelines

* Use **responsive HTML email design** for all templates
* Test campaigns in multiple email clients (Gmail, Outlook, mobile)
* Avoid spam-triggering keywords in subject lines
* Always honor unsubscribe requests instantly

---

## 🔗 Related Repositories

* [`WackyFlip-Newsfeed`](https://github.com/wackyflipgame/WackyFlip-Newsfeed) – Dynamic homepage updates and announcements
* [`WackyFlip-CMS`](https://github.com/wackyflipgame/WackyFlip-CMS) – Manages featured content and promotional banners
* [`WackyFlip-Locale`](https://github.com/wackyflipgame/WackyFlip-Locale) – Localization for email templates

---

## 📜 License

MIT © 2025 Wacky Flip Studios
