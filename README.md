# Local Barbershop: Booking App

A phone app for a small barbershop. Customers book appointments or join the walk-in line, barbers run their day from a live queue, and the owner sees how the shop is doing.

> **Status:** working practice demo, not yet used by real customers. Deposits are simulated, so no real money moves. The shop name here is generic, and all customer data is made up.
>
> **Code available on request.**

## Summary

**The problem.** A small shop has to juggle booked appointments, walk-ins and no-shows, often with a phone and a notebook. Customers don't know how long they'll wait, and a missed appointment costs the barber money.

**The solution.** One app with three views:

| Who | What they can do |
| --- | --- |
| **Customers** | Book a barber, or join the walk-in line and see their place. No account needed. |
| **Barbers** | Sign in to see the shared queue and appointments, and update them. |
| **Owner** | Everything barbers can do, plus a private dashboard for money, services and staff. |

## Features

**For customers**
- Book in a few steps: barber, service, add-ons, date and time, details, confirm
- Only open times are shown, and the same slot can't be booked twice
- A 50% deposit step (simulated in the demo) with a clear cancellation rule
- Walk-in line with a live place ("You are #3") and an estimated wait
- Confirmation email after booking

**For barbers**
- Shared queue that updates across phones
- Start, Done and No-show buttons for each walk-in
- Appointments that are due soon appear at the top, so walk-ins don't block them
- Mark a booking completed, no-show or cancelled, with undo
- Email alerts for new and cancelled bookings

**For the owner**
- Today's appointments and walk-in totals
- Expected deposits, kept deposits and estimated revenue per barber
- Add, edit or hide services and prices
- Add barbers and turn them on or off

## Screenshots

<!-- After adding each picture to the screenshots folder, remove the arrows around this table so it shows.

| Book a time | Walk-in line | Barber queue |
| --- | --- | --- |
| ![Choosing an appointment time](screenshots/01-choose-time.png) | ![Place in the walk-in line](screenshots/03-walk-in-status.png) | ![Barber queue](screenshots/04-queue.png) |

| Booking summary | Owner dashboard | Edit services |
| --- | --- | --- |
| ![Booking summary with deposit](screenshots/02-booking-summary.png) | ![Owner dashboard](screenshots/05-dashboard.png) | ![Editing services and prices](screenshots/06-services.png) |

-->

_Screenshots coming soon._

## Tech stack

| Part | Tool |
| --- | --- |
| Phone app | React Native with Expo and Expo Router |
| Language | TypeScript |
| Shared data, logins and live updates | Supabase |
| Booking alerts | A small cloud function |
| Email | Resend |
| Push alerts | Expo Notifications (built, not yet tested on a real phone) |
| Development | Claude Code |

## Architecture

```mermaid
flowchart LR
    C["Customer"] --> A["Phone app"]
    B["Barber"] --> A
    O["Owner"] --> A
    A <--> S["Security checks"]
    S <--> D["Shared cloud data"]
    D -->|"Booking made or cancelled"| F["Alert function"]
    F --> E["Email"]
    F --> P["Push alert"]
```

**How it works**
1. Everyone uses the same app. What they can see depends on who they are.
2. Every request passes security checks in the cloud. Hiding a button in the app is not treated as security.
3. A new or cancelled booking triggers the alert function, which sends the messages.
4. If an alert fails, the booking is still saved.

## How I built it

I built this with **Claude Code**, an AI coding tool. I decided what the app should do, set the rules, connected the cloud services and tested on my own phone. Claude Code wrote the code from my instructions.

**The spec came first.** A file called `CLAUDE.md` describes the shop, booking rules, payment rules, who can see what, and how the work should be done. Claude Code reads it at the start of each session, so I didn't have to repeat myself. When the plan changed, I updated the spec, then built.

**One feature at a time.** Each feature followed the same loop:

1. Write the feature in plain English and add it to the spec.
2. Build only that feature.
3. Run automatic checks, then try it in the app.
4. Fix what broke before moving on.

For the first booking feature, I used three AI helpers with separate jobs: one to plan, one to build and one to test.

## What I learned

- **A clear spec saves time.** Exact rules, such as what happens to a deposit when someone cancels late, led to better results than broad requests.
- **Security belongs in the cloud, not only on the screen.** The rules about who sees what are enforced where the data lives.
- **Keep secrets out of the app.** Private keys stay with the cloud service, never in the code.
- **Logs show what really happened.** My first booking alert was refused because two passwords didn't match. The log showed the cause right away.
- **Test on a real phone.** I spotted a layout problem on my iPhone that needed fixing.

## Roadmap

- [x] Booking with add-ons
- [x] Walk-in line and barber queue
- [x] Barber logins and owner dashboard
- [x] Booking and cancellation emails
- [ ] Let customers view, reschedule or cancel their own bookings
- [ ] Real deposits and refunds with Stripe
- [ ] Reminders before appointments
- [ ] Text message alerts
- [ ] Customer reviews

## Code

The code is private. **Code available on request:** please contact me through my GitHub profile.

© All rights reserved.
