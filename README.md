# SAP Business One Ticket System

A support desk for teams that use SAP Business One across multiple companies and departments. Each ticket keeps the original request, discussion and support tasks together. The application stores support records in MongoDB and runs independently of an SAP installation.

## A purchasing issue from report to resolution

A buyer sees an error while recording a goods receipt. Here is how the support team can handle it.

1. **Report the issue.** The buyer creates a ticket titled “Goods receipt error”, selects **Purchasing** and sets the priority to **High**. The ticket inherits the buyer’s company and department.
2. **Triage the request.** The server classifies the ticket as a **Bug** and creates five tasks. The first asks the agent to acknowledge the issue immediately.
3. **Investigate.** The support agent filters the queue by company and department, asks for the steps that produced the error, and tracks the investigation in the task list.
4. **Confirm the outcome.** The agent records the proposed fix in a comment. The buyer can reply on the same ticket after testing the goods receipt again.

### Example ticket comment

Synthetic example for Purchasing. The buyer selected a closed order line while recording a receipt. On a test order, select an open line and check the warehouse and remaining quantity. Expect one receipt against that line. Ask the buyer to record the outcome here before closing the ticket. The support desk stores this discussion separately from SAP.

## What each role sees

| Role | In the application |
| --- | --- |
| Customer | Submit requests, review personal tickets and add comments. |
| Support agent | Review the shared queue, filter it by status, company or department, and manage tasks. |
| Administrator | Use the support tools and manage user accounts. |

Ticket statuses are **New**, **Open**, **In-Progress**, **Resolved** and **Closed**. Tasks have a separate status so an agent can mark a single investigation step **Blocked** while the ticket stays open.

## Architecture

```mermaid
flowchart TD
    UI["React and TypeScript"] -->|REST| API["Express API"]
    API -->|Mongoose| DB[(MongoDB)]
    API -->|New ticket| Rules["Classification and task templates"]
    API -->|Optional alerts| Notify["Email and Telegram"]
```

- [Web client](src/App.tsx) — React, TypeScript, Vite and Tailwind CSS. The [API client](src/lib/api.ts) sends authenticated requests.
- [API server](backend/server.js) — Node.js and Express serve tickets, tasks, comments, users and companies. [Mongoose models](backend/models) define how these records relate.
- [Ticket creation](backend/routes/tickets.js) — [Local keyword rules](backend/services/aiService.js) use the title and description to suggest a category and infer a module when the requester leaves it blank. Four standard tasks cover assessment, investigation, solution and customer communication. High and Critical tickets add an immediate response task. No external AI service is required.
- [Notifications](backend/services/notificationService.js) — New tickets can trigger SMTP email and Telegram messages. Both channels are optional.

The current form passes attachment names and counts to the ticket service. It does not upload the file contents. SAP transactions and corrections remain in SAP Business One.

## Run a local demo

Use Node.js with npm and a running MongoDB instance. Start in the repository root.

### 1. Install dependencies

```sh
npm ci
npm ci --prefix backend
```

### 2. Configure the API

Create `backend/.env` with the following settings. Replace the placeholder for `JWT_SECRET` with a unique, randomly generated value. Keep this file out of version control.

```dotenv
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/sapb1_support_demo
JWT_SECRET=replace_with_a_random_local_secret
JWT_EXPIRE=8h
CLIENT_URL=http://127.0.0.1:5173
EMAIL_ENABLED=false
TELEGRAM_ENABLED=false
```

### 3. Start the API and web client

> **Use a disposable database for the demo.** The [seed script](backend/seed.js) deletes existing users and companies in the selected database before inserting sample records. Run it only for initial setup or an intentional reset.

In the first terminal, start the API after loading the sample accounts.

```sh
cd backend
npm run seed
npm run dev
```

In a second terminal, start the web client from the repository root.

```sh
npm run dev -- --host 127.0.0.1
```

Open [the web client](http://127.0.0.1:5173) and use the demo accounts shown on the login page. The client defaults to `http://localhost:5000/api`. To change it, set `VITE_API_URL` in a root `.env.local` file and restart Vite.

### 4. Check the workflow

- Visit the [API health endpoint](http://localhost:5000/api/health) and look for `"success": true`.
- As a customer, create the purchasing example above.
- As a support agent, open the ticket, check for **Immediate Response Required**, update one task and post a comment.
- Sign back in as the customer and confirm the reply appears.

## Optional notifications

Set these values in `backend/.env` only for the channels you intend to use. Restart the API after changing them.

| Channel | Enable with | Additional settings |
| --- | --- | --- |
| Email | `EMAIL_ENABLED=true` | `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_USER`, `EMAIL_PASS`, `SUPPORT_EMAIL` |
| Telegram | `TELEGRAM_ENABLED=true` | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` |

Use sample data for demonstrations. Keep account credentials, tokens and customer information out of public issues and commits.

---

## About the author

**Mohammed Jawoad | ERP Consultant**

I lead ERP implementations across manufacturing, distribution and finance. On SAP Business One, I led functional and technical teams from process design through migration, acceptance testing and go-live. I contributed four months as a functional consultant on an SAP S/4HANA manufacturing rollout. I now work as a supply chain consultant on an Oracle Fusion Cloud SCM project in oil and gas.

**محمد جواد | استشاري أنظمة تخطيط موارد المؤسسة (ERP)**

أقود تطبيق أنظمة ERP في التصنيع والتوزيع والمالية. قدتُ الفرق الوظيفية والتقنية في تطبيق SAP Business One من تصميم الإجراءات إلى ترحيل البيانات واختبارات القبول والتشغيل الفعلي. شاركتُ أربعة أشهر بصفة استشاري وظيفي في تطبيق SAP S/4HANA بمصنع عطور، وأعمل حالياً استشاري سلاسل الإمداد ضمن مشروع Oracle Fusion Cloud SCM في قطاع النفط والغاز.

هذا التطبيق مخصّص لمتابعة طلبات الدعم لدى فرق SAP Business One. تُحفظ الطلبات في قاعدة بيانات مستقلة، ويمكن للمستخدم تأكيد النتيجة بعد اختبار الحل المقترح.

[Portfolio](https://mohammedjawoad.me/) · [الموقع بالعربية](https://mohammedjawoad.me/ar/) · [English CV](https://mohammedjawoad.me/cv/) · [السيرة الذاتية بالعربية](https://mohammedjawoad.me/ar/cv/) · [LinkedIn](https://www.linkedin.com/in/mohammedjawoad/) · [SAP Business One case studies](https://github.com/mohammedjawoad-sketch/erp-case-studies)
