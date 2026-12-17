# AROGYAM – Beyond Connectivity, Into Care 
An Offline-Ready Maternal & Newborn Healthcare Platform
**Team Name:** Khurafati

## 1. About the Project
Arogyam is an offline-ready maternal and newborn healthcare platform developed to improve healthcare accessibility and emergency referral coordination in rural and underserved areas.
It connects ASHA workers with hospitals through a digital platform that enables early identification of health risks, appropriate hospital referrals, and emergency communication. It aims to reduce delays in medical assistance and improve continuity of maternal and newborn healthcare, especially in areas with poor internet connectivity.

## 2. Problem Statement
Rural maternal and newborn healthcare faces several challenges:
- Manual tracking of health parameters makes early risk detection difficult.
- Poor internet connectivity interrupts healthcare reporting and communication.
- Patients are sometimes referred to healthcare centres that lack essential medical facilities.
- Hospitals often do not receive advance information about incoming emergency patients.
- Lack of awareness about danger signs and free healthcare services can delay medical assistance.

## 3. Proposed Solution
Arogyam provides an integrated platform with two major components:
**ASHA Mobile Application:**
- Supports ANC (Antenatal Care) and HBNC (Home-Based Newborn Care) checkups.
- Records important maternal and newborn health parameters.
- Performs instant rule-based risk assessment.
- Identifies Routine, High Risk, and Critical cases.
- Stores pending referrals during connectivity interruptions.
- Provides Hindi and English voice assistance.
- Offers JSSK-based family counselling through audio guidance.
**Hospital Triage & RCH Dashboard:**
- Displays incoming emergency pre-alerts.
- Shows patient vitals and identified risk factors.
- Allows hospital staff to acknowledge referrals.
- Displays bed preparation status in the demonstration.
- Maintains digital patient visit records.
- Supports CSV export for RCH review.

## 4. Key Features
**Rule-Based Risk Detection:** Evaluates Hb, BP, maternal age, birth weight, temperature, and danger signs using predefined reference thresholds.
**Offline-Ready Referral Queue:** Stores pending referral information locally when internet connectivity is unavailable.
**Capability-Based Hospital Routing:** Recommends appropriately equipped healthcare facilities based on requirements such as blood availability, MgSO₄, and SNCU facilities.
**Emergency Pre-Alerts:** Shares patient details and risk information with the receiving hospital dashboard.
**Two-Way Alert Status:** Tracks referral status from Awaiting Acknowledgement to Acknowledged.
**Bilingual Voice Assistance:** Provides Hindi and English read-aloud prompts using browser speech technology.
**JSSK Family Counselling:** Provides audio information about free delivery, C-section, medicines, blood, tests, and 102/108 ambulance services.
**Digital Health Records:** Maintains visit information and allows CSV export.

## 5. System Workflow
1. ASHA workers select ANC or HBNC and enter patient health information.
2. The system checks the entered parameters using predefined risk assessment rules.
3. The patient is categorized as Routine, High Risk, or Critical.
4. The application recommends an appropriately equipped healthcare facility.
5. Emergency referral information is sent online or stored in the local queue.
6. Hospital staff receive the pre-alert and acknowledge the referral.
7. Patient visit information is maintained and can be exported as a CSV record.

## 6. Technology Stack
**HTML5:** Used to develop the application structure and interface.
**CSS3:** Used for styling and responsive layouts.
**Vanilla JavaScript:** Handles application logic and functionality.
**Browser localStorage:** Maintains shared application state across views.
**Web Speech API:** Provides Hindi and English read-aloud assistance through SpeechSynthesis.
**Inline SVG:** Used for interface icons.
**CSV Export:** Enables downloading digital visit records.
**Client-Side Threshold Rules:** Used for maternal and newborn risk assessment.

## 8. Future Scope
- Integration with a secure cloud-based backend.
- Real-time SMS-based emergency notifications.
- Automatic data synchronization after internet connectivity is restored.
- GPS-enabled ambulance coordination.
- Integration with verified hospital facilities and bed availability information.
- Support for additional regional languages.
- Integration with existing public healthcare systems.

## 9. Team Members

**Team Leader:**
- Saurav Kumar

**Team Members:**
- Shrejal Pandey
- Shashwat Guha
- Sachin Patel
- Sakshi Kumari
- Om Satyaranjan Mardi

## 10. Our Mission
Our mission is to make maternal and newborn emergency healthcare more accessible, coordinated, and reliable for rural communities by connecting healthcare workers, hospitals, and families through a unified digital platform.
**Arogyam – Beyond Connectivity, Into Care.**

**Note:** The current version is a browser-based prototype. Offline referral queuing and SMS fallback formatting are demonstrated in the application. Actual SMS transmission, live backend synchronization, and real-time hospital or ambulance integration are future development requirements. The platform is intended to support healthcare coordination and not replace professional medical diagnosis.
