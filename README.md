# Meenu Agarwal

The website of a study-abroad counselor in Ahmedabad, India. Families read about her work, book a session and pay for counseling.

**[meenuagarwal.in](https://www.meenuagarwal.in)**

![The home page](docs/home.png)

## Taking payments safely

Payments go through Razorpay. The browser is never trusted to say that someone has paid:

- **The server sets the price.** The browser can't send an amount, so it can't change one.
- **Every payment is checked twice.** The server verifies Razorpay's signature, then asks Razorpay directly whether the order was paid, for the right amount.
- **Closing the tab is fine.** Razorpay also notifies the server itself, so a payment still counts if the customer leaves the page early.
- **Repeats and late messages do no harm.** Each notification is recorded once, and an order marked paid can never go back to failed.

No card or bank details touch this code. Razorpay handles those.

The code is in [`frontend/api`](frontend/api), with tests beside it.

## Built with

React, Vite, Tailwind CSS, serverless functions on Vercel, PostgreSQL (Neon), Razorpay and Cal.com for bookings.

## Run it

```sh
cd frontend
npm install
npm run dev
npm test
```

Payments also need the keys listed in [`frontend/.env.example`](frontend/.env.example). [`frontend/PAYMENTS_SETUP.md`](frontend/PAYMENTS_SETUP.md) has the full setup.
