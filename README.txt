PostHire — Complete Deployment Package
========================================

FILES INCLUDED:
  index.html        → Landing Page (homepage)
  dashboard.html    → User Dashboard (founders + creators)
  admin.html        → Admin Panel (restricted access)
  firestore.rules   → Firestore security rules
  vercel.json       → Vercel clean URL config
  README.txt        → This file

═══════════════════════════════════════
STEP 1 — FIREBASE SETUP
═══════════════════════════════════════

1. Go to Firebase Console → https://console.firebase.google.com
2. Select your project: posthire-81b69

── Enable Authentication ──
3. Firebase Console → Authentication → Sign-in method
4. Enable: Email/Password → Save

── Enable Firestore ──
5. Firebase Console → Firestore Database → Create database
6. Choose: "Start in production mode" → select region → Done

── Apply Firestore Rules ──
7. Firebase Console → Firestore Database → Rules tab
8. Delete existing rules, paste contents of firestore.rules → Publish
   (Rules secure your data — do NOT skip this step)

── Create Admin User ──
9. Firebase Console → Authentication → Users → Add user
   Email: admin@posthire.in  (or your own email)
   Password: (set a strong password)

10. If you use a different admin email, update it in:
    → admin.html:    const ADMIN_EMAILS = ['your@email.com']
    → firestore.rules: request.auth.token.email in ['your@email.com']
    → dashboard.html: const ADMIN_EMAILS = ['your@email.com']

═══════════════════════════════════════
STEP 2 — DEPLOY TO VERCEL
═══════════════════════════════════════

Option A — Drag & Drop (easiest):
1. Go to vercel.com → Log in → New Project
2. Click "Browse" → select this entire folder
3. No build settings needed → Deploy

Option B — GitHub:
1. Create a GitHub repo → upload these files
2. vercel.com → New Project → Import Git Repository
3. Deploy

URLs after deploy:
  yourdomain.vercel.app/           → Landing Page
  yourdomain.vercel.app/dashboard  → User Dashboard
  yourdomain.vercel.app/admin      → Admin Panel

═══════════════════════════════════════
PAGES OVERVIEW
═══════════════════════════════════════

index.html (Landing Page)
  • Public homepage with features, pricing, testimonials
  • Sign up / Sign in modal → redirects to dashboard
  • Already logged-in users see "Go to Dashboard →" button

dashboard.html (User Dashboard)
  • Requires Firebase login — redirects to index if not logged in
  • Founders: find creators, send collab requests, manage profile
  • Creators: manage profile, view/accept/decline received requests
  • Sections: Home, Requests, Find Creators, Profile, Plans & Pricing
  • Plan tiers: Free / Starter ₹299 / Pro ₹599 (connect Razorpay for payments)

admin.html (Admin Panel)
  • Restricted to ADMIN_EMAILS list only
  • Overview: KPIs, revenue, recent signups, recent requests
  • Analytics: niche distribution, acceptance rate, audience sizes
  • Users: view, edit, change plan, delete any user
  • Creators: toggle Featured/Top Search, edit all fields
  • Requests: view all, accept/decline/delete
  • Plans & Revenue: MRR breakdown, upgrade candidates
  • Featured Control: manage featured and top-search creators
  • Broadcast: send messages to user segments (saved to Firestore)
  • Settings: platform toggles, export data, danger zone

═══════════════════════════════════════
BUG FIX APPLIED
═══════════════════════════════════════

dashboard.html — Fixed the "redirect to landing page within 5 seconds" bug.

Root cause: Firebase onAuthStateChanged fires null first on page load
before the actual logged-in user is confirmed. The old code treated
this null as "not logged in" and immediately redirected.

Fix: A 2-second timer is used for the null state. If the real user
arrives (cancels the timer), the dashboard loads normally. Only if
no user arrives after 2 seconds does it redirect to landing.

Also added: if user exists in Firebase Auth but not in Firestore
(e.g. incomplete signup), a fallback user doc is auto-created instead
of redirecting — preventing permanent login loops.

═══════════════════════════════════════
FIRESTORE DATA STRUCTURE
═══════════════════════════════════════

/users/{uid}
  uid, email, name, whatsapp, userType (founder/creator),
  plan (free/starter/pro), profileComplete, createdAt

/creators/{uid}
  userId, name, bio, niches[], audienceSize, engagementRate,
  pricing, instagram, youtube, linkedin, whatsapp,
  featured, topSearch, pastCollabs[], createdAt

/founders/{uid}
  userId, name, email, whatsapp, startupName, description,
  industry, website, budget, collabType, lookingFor, createdAt

/requests/{auto-id}
  founderId, founderName, founderWhatsapp, startupName,
  creatorId, creatorName, collabType, budget,
  status (pending/accepted/declined), createdAt

/admin_broadcasts/{auto-id}
  title, body, target, type, sentAt, sentBy

/admin_settings/{doc}
  maintenance, allowSignups, freeRequests, freeLimit

/_meta/seeded
  at (timestamp) — prevents demo creators from re-seeding

═══════════════════════════════════════
PAYMENTS (Production)
═══════════════════════════════════════

To accept real payments for Starter/Pro plans:
1. Sign up at razorpay.com (Indian payments)
2. Get your API key
3. In dashboard.html → find selectPlan() function
4. Replace the direct plan update with Razorpay checkout
5. Use a Firebase Cloud Function or backend to verify payment
   and then update the user's plan in Firestore

═══════════════════════════════════════
SUPPORT
═══════════════════════════════════════

Firebase Docs: https://firebase.google.com/docs
Vercel Docs:   https://vercel.com/docs
Firestore:     https://firebase.google.com/docs/firestore
