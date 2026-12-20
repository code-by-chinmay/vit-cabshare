# Project Memo: VIT Airport Cab-Sharing Matcher

**Date:** December 20, 2026  
**Prepared by:** Chinmay Prabhu  

- **What it is:** A lightweight, web-based carpool and cab-sharing matching platform built exclusively for VIT Vellore students traveling between campus and Chennai Airport (MAA) or Bengaluru Airport (BLR).
- **Who is it for:** VIT Vellore students (freshers, hostellers, and out-of-state travelers) commuting for vacations, exam breaks (CATs/FATs), or long weekends.
- **What it is not:**
  - Not a cab-booking service or Uber/Ola competitor.
  - Not a payment processor (students split fares directly).
  - Not open to non-VIT users or outsiders.
  - Not a full real-time chat app (v1 hands off confirmed matches to WhatsApp).
- **What does done look like:** A live, mobile-friendly web app where any `@vitstudent.ac.in` user can sign in, post a trip or browse time-window overlapping rides, safely connect via WhatsApp, and mark their cab as full.
- **Smallest version that proves it (MVP):**
  1. `@vitstudent.ac.in` Google OAuth login.
  2. Form to post a trip (Route, Direction, Date, Time Window, Seats/Luggage).
  3. Filterable feed showing overlapping trips.
  4. "Request to Connect" button that reveals a pre-filled WhatsApp link after mutual acceptance.
- **Key Features:**
  - **Core (v1):** Time-window overlap matching (±1.5 hrs), luggage capacity tracking, gender-preference filter, fare-split estimator, PII masking, and "Mark Group Full" toggle.
  - **Security:** Rate limiting on trip posts and a Report/Block flag.
  - **Future (v2):** Flight number entry, verified local cab driver ratings, and Katpadi Railway Station support.
