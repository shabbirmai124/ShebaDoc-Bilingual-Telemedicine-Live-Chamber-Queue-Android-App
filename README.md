# ShebaDoc (সেবাডক) — Academic Telemedicine & Chamber Queue Simulation Prototype

> # ⚠️ **IMPORTANT: THIS IS ONLY AN ACADEMIC / EDUCATIONAL SIMULATION PROTOTYPE. IT IS NOT A REAL MEDICAL SERVICE. NO REAL PATIENT DATA, REAL DOCTOR LICENSES, OR REAL MEDICAL ADVICE IS STORED OR USED. IT MUST NEVER BE USED FOR REAL HEALTHCARE.**
>
> - All doctor profiles, qualifications, hospital/chamber affiliations, license/registration IDs (`DEMO-REG-*`, `DEMO-PENDING-*`), verification badges, patient records, phone numbers, email addresses, e-prescriptions, lab discount vouchers (`DEMO-LAB20`), medicine prices, queue serials, and MFS `TrxID` / escrow refund flows are **100% synthetic, fictional, or simulated data**.
> - **No real doctors' credentials, real patient records, real NIDs, real phone numbers, demo passwords, or hardcoded login credentials exist in this repository.**
> - Simulated badges and audit modals are **NOT connected to any official medical registry (such as BMDC)** and **must not be mistaken for real-world medical verification, clinical advice, prescriptions, or live financial transactions**.
> - **Deployment Notice:** Do **not** deploy publicly as a live healthcare service. Keep any public demo offline unless strictly framed and isolated as an academic UI simulation with zero real user data.

> **Copyright © 2026 Md Shabbir Mia (`mdshabbirmia516@gmail.com`). All Rights Reserved.**  
> **License:** **Proprietary & Confidential (`All Rights Reserved`)** — Exclusive rights belong solely to **Md Shabbir Mia**. Nobody else may use, copy, modify, publish, distribute, sell, or sublicense this code without explicit prior written permission. See [`LICENSE`](LICENSE).

![ShebaDoc Chamber & Telemedicine Hero](readme_images/01_shebadoc_telemedicine_hero.jpg)

**ShebaDoc (`সেবাডক`)** is a bilingual (**বাংলা & English**) Android **academic/educational UI simulation prototype** built with **Kotlin**, **Jetpack Compose (Material 3)**, and **Firebase (Google Sign-In Authentication + Cloud Firestore)**. Designed with a clean architectural **Monochrome (White, Black, and Gray)** high-contrast interface and Material 3 vector iconography, ShebaDoc illustrates design patterns for telemedicine and hospital serial apps using strictly synthetic sample records.

---

## Visual Overview (`readme_images/`)

| Visual | Purpose |
|---|---|
| ![ShebaDoc Monochrome Brand Icon](readme_images/02_shebadoc_monochrome_brand_icon.jpg) | **Monochrome App Brand Identity (`সেবাডক`)** |
| ![Specialist Clinical Credential Profile](readme_images/06_specialist_doctor_credential_profile.jpg) | **Simulated Specialist Registry & Demo Audit Modal (Synthetic Data)** |
| ![Monochrome Clinical Workflow Architecture](readme_images/13_monochrome_clinical_workflow_architecture.jpg) | **End-to-End Clinical & Escrow Workflow** |

---

## 1. Online User Review Analysis & Engineered Solutions

We analyzed common public user review themes reported across telemedicine platforms and hospital chamber portals. Below are the modeled pain points and how the **ShebaDoc prototype** demonstrates solutions (with simulated workflows and synthetic records):

| # | Common Problem Reported by Patients | Root Cause in Legacy Apps | How ShebaDoc Prototype Demonstrates a Fix |
|---|---|---|---|
| **1** | **Doctor No-Show After Payment & 7–14 Day Refund Delays** | Patients pay via bKash/Nagad in advance, the doctor does not join the video call or cancels chamber, and patients wait 5–14 working days for a refund—often losing 20–50 BDT in gateway/cash-out deductions. | **Simulated 1-Tap Instant 0-BDT Deduction Escrow Refund**: Demonstrates an escrow refund workflow in Firestore. Patients can tap **"Doctor No-Show / Delayed → 100% Refund"** in the Live Queue tab to record a simulated full refund with **৳0 deduction** (enforced at the Firestore Security Rules level via `deductionFeeBdt == 0`). |
| **2** | **bKash / Nagad Money Deducted on Network Timeout Without Serial** | Mobile data drops during MFS checkout; money is deducted from the patient's bKash/Nagad wallet, but the app shows no appointment serial. | **Simulated Stuck TrxID Recovery Engine**: Demonstrates entering a sample `TrxID` in the **Stuck TrxID Recovery** modal to record a simulated verification/refund claim in Firestore (no real MFS gateway connected). |
| **3** | **3–4 Hours Blind Waiting in Crowded Hospital Chambers** | Patients book a "6:00 PM" appointment at a busy clinic or hospital, arrive on time, and discover the doctor is in Emergency OT or running 25 serials behind. | **Live Chamber Serial & OT Status Tracker (Demo)**: Real-time token tracking displays simulated **Current Running Serial** (e.g., `#11`), **Your Serial** (`#15`), **Chamber Status** (`IN_CHAMBER`, `ON_TIME`, `DELAYED_20M`, `IN_OT`), and dynamic **Estimated Wait Time (Minutes)**. |
| **4** | **2-Minute Rushed Calls & Video Drops on Weak 3G / Rural Data** | Video consultations freeze on weak mobile data outside Dhaka or inside thick hospital buildings, or doctors end the call in 90 seconds without listening. | **10-Minute SLA Consultation Room & 32kbps Audio Fallback (UI Prototype)**: Built-in **10:00 SLA Timer** plus 1-tap simulated switching between **HD Video**, **32kbps Low-Data Audio**, and **In-Chamber Token** mode. |
| **5** | **Expensive Prescribed Medicine Brands & Unreadable Handwritten Rx** | Doctors prescribe expensive brands or out-of-stock medicines, and patients cannot read handwritten Latin abbreviations (`1+0+1`, `BD`, `PC`). | **Generic Medicine Price Comparator & Sample Bilingual Digital Rx**: Generates a **sample** **Bangla + English Digital E-Prescription** (`১+০+১ খাবার পর`) paired with a synthetic/reference generic price comparator table for UI demonstration (not medical advice). |
| **6** | **Verification Transparency & Pending Profiles** | Patients cannot distinguish between verified and pending/unverified practitioner profiles, and get charged a full new-visit fee just to show lab reports within 7 days. | **Simulated Verification Audit UI + Safety Guard**: Synthetic demo profiles show clearly labeled simulated states (**5 `DEMO: VERIFIED`** vs. **2 `DEMO: PENDING`**, using fictional IDs such as `DEMO-REG-A101` and `DEMO-PENDING-004`) with an informed acknowledgment checkbox in booking, plus a **50% Follow-Up Fee Lock** and **sample coupon (`DEMO-LAB20`)**. |

---

## 2. Core Features Deep-Dive

### A. Guest Preview Explorer + Google Sign-In
- **Guest Mode (Browse Without Login)**: Users can tap **Continue as Guest** on the Sign-In screen to inspect all 7 synthetic demo profiles, simulated verification statuses (`5 DEMO: VERIFIED` vs. `2 DEMO: PENDING`), Smart Symptom Triage, the sample Generic Medicine Price Comparator, and simulated UI workflows—without entering any personal credentials.
- **Google Sign-In (`CredentialManager` / `GetSignInWithGoogleOption`)**: Optional Firebase Authentication with Google Sign-In for testing user-scoped Firestore rules. **No demo passwords, hardcoded credentials, or "1-click sign-in" backdoors are included.**

### B. Simulated Verification Audit & Smart Symptom Triage (Synthetic Data)
- Out of 7 **synthetic demo specialist profiles** in the catalog, **5 are marked `DEMO: VERIFIED`** (`DEMO-REG-A101` through `DEMO-REG-A107`) and **2 are marked `DEMO: PENDING` / `DEMO: UNVERIFIED`** (`DEMO-PENDING-004` and `DEMO-UNVERIFIED-006`).
- Includes a **Simulated Verified Only / Pending Audit** filter bar, interactive **Demo Audit Modal** with prominent prototype disclaimers, and an acknowledgment checkbox inside the booking dialog. No real BMDC API or real practitioner data is used.
- **Smart Symptom Triage** matches sample symptoms (Chest Pain, High Fever, Pregnancy Care, Pediatric Cough, Migraine, Joint Pain) directly to synthetic specialist entries for UI demonstration.

### C. Live Chamber Queue & 10-Min Consultation SLA Room (Tab 1)
- Real-time Firestore listener on `/users/{userId}/appointments/{appointmentId}`.
- Live progress comparison between **Current Running Serial** vs. **Your Serial Token**.
- **10-Minute SLA Consultation Room**: Countdown timer + live mode switching (`VIDEO` / `AUDIO_LOW_DATA` / `CHAMBER`).
- **Pre-Visit Vitals Editor**: Update Blood Pressure (`mmHg`), Temperature (`°F`), and Chief Complaints before entering the chamber or call.
- **1-Tap Doctor No-Show Instant Refund**: Creates an immutable `RefundClaim` record with `deductionFeeBdt = 0`.

### D. Sample Digital E-Prescriptions, Generic Medicine Finder & Review Solutions (Tab 2)
- Bilingual (`বাংলা` & `English`) **sample** E-Prescriptions with structured morning-noon-night (`১+০+১`) dosage formatting examples, sample advice, and a fictional `DEMO-LAB20` coupon string (not valid for real medical use).
- **Generic Medicine Price & Alternative Brand Comparator (Reference UI Demo)**: Illustrates searching by generic name to compare sample unit prices in BDT.

### E. Family Health Profiles & Zero-Deduction MFS Protection Hub (Tab 3)
- Manage multiple family members (**Self, Father, Mother, Child, Spouse**) with blood group, age, and chronic conditions for 1-tap booking.
- **Zero-Deduction Refund & MFS TrxID Audit Log**: Real-time Firestore stream of all instant refunds and recovered bKash/Nagad transactions.

---

## 3. Architecture, Design System & Verification

- **Author & Lead Engineer**: **Md Shabbir Mia**
- **Language & UI**: 100% Kotlin + Jetpack Compose (Material 3) with adaptive responsive containers (`widthIn(max = 680.dp)` / `760.dp`), custom bilingual typography (`Space Grotesk` & `Plus Jakarta Sans`), crisp Material 3 vector iconography, and Edge-to-Edge insets.
- **Strict Monochrome Design System**: Pure White (`#FFFFFF`), Pitch Black (`#09090B`), and Precision Architectural Grays (`#F4F4F5`, `#E4E4E7`, `#D4D4D8`, `#52525B`, `#27272A`, `#18181B`) for high clinical readability in Light and Dark monochrome themes.
- **Bilingual Engine**: Instant runtime switching between **English (`EN`)** and **Bangla (`বাংলা`)**, including automatic Bengali numeral conversion (`০১২৩৪৫৬৭৮৯`) for fees, serial numbers, and wait times.
- **Cloud Backend & Zero-Trust Security Rules**:
  - **Firebase Authentication** + **Cloud Firestore** (`R.string.firestore_database_id`).
  - **Collections**:
    - `/users/{userId}/appointments/{appointmentId}`
    - `/users/{userId}/prescriptions/{prescriptionId}`
    - `/users/{userId}/family_members/{memberId}`
    - `/users/{userId}/refund_claims/{claimId}` (strictly validates `data.deductionFeeBdt == 0` and `data.createdAt <= request.time`).

### Testing & Verification

- **Tier 1 Firestore Rules Tests (`firestore.test.js`)**: Validates schema enforcement, owner isolation, and zero-deduction refund rules against the local Firestore Emulator.
- **Tier 2 Kotlin Robolectric Tests (`ShebaRepositoryRuleTest.kt`)**: Validates end-to-end repository operations (`bookAppointment`, `triggerDoctorNoShowInstantRefund`, `reconcileStuckMfsTransaction`, cross-user `PERMISSION_DENIED`, and unauthenticated access rejection).

---

## 4. Proprietary License & Copyright Notice

```text
Copyright (c) 2026 Md Shabbir Mia <mdshabbirmia516@gmail.com>
All Rights Reserved — Proprietary Software License
```

- **Exclusive Owner:** **Md Shabbir Mia** (`mdshabbirmia516@gmail.com`)
- **Restrictions:** No other individual, team, or organization is permitted to use, copy, modify, merge, publish, distribute, sublicense, sell, or deploy any part of this codebase, Firestore rules, documentation, or design assets without a written commercial license signed by **Md Shabbir Mia**.
- See the full legal text in [`LICENSE`](LICENSE).

