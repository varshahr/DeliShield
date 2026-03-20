# DeliShield

### AI-Powered Income Protection for Delivery Workers

---

## Project Overview

DeliShield is an AI-powered parametric insurance platform designed to protect delivery workers from income loss caused by external disruptions such as extreme weather, pollution, or sudden curfews. Delivery partners in the gig economy rely on daily deliveries for their earnings, but uncontrollable events can prevent them from working.

DeliShield uses AI to assess risk, monitor disruption data such as weather or environmental conditions, and automatically trigger compensation when predefined conditions are met. The platform follows a weekly premium model tailored to the earning cycle of gig workers.

---

## Problem Statement

Delivery workers form a crucial part of India’s gig economy, working for platforms such as Zomato, Swiggy, Amazon, and Zepto. Their earnings depend on the number of deliveries they complete each day. However, external disruptions like heavy rain, extreme heat, severe pollution, or local restrictions can prevent them from working.

When these disruptions occur, delivery workers lose their income for that period and currently have no protection or safety net against such losses. There is a need for a system that can identify these disruptions and provide financial protection for the income lost during those events.

---

## Proposed Solution

DeliShield provides an AI-enabled parametric insurance platform that monitors external environmental and social disruptions that affect delivery workers. Instead of relying on manual claims, the system automatically detects disruption events such as extreme weather or severe pollution.

When predefined trigger conditions are met, the system initiates a claim and compensates the worker for the income lost during that period. The platform operates on a weekly premium model to match the earning cycle of gig workers.

---

## AI Usage

Artificial Intelligence plays a key role in the DeliShield platform. AI models analyze historical weather data, environmental conditions, and location-based risk factors to determine the likelihood of disruptions in different areas.

The AI system dynamically calculates weekly premiums based on risk levels and helps detect fraudulent claims by identifying abnormal claim patterns, duplicate submissions, or mismatched location data.

---

##  Adversarial Defense & Anti-Spoofing Strategy

To address advanced fraud scenarios such as coordinated GPS spoofing attacks, DeliShield introduces a **behavior-based verification layer** instead of relying only on GPS-based triggers.

### 1. Differentiation: Real vs Spoofed Users

DeliShield does not trigger payouts based solely on GPS presence in a disruption zone. It verifies whether the user’s real-world behavior aligns with their claimed location.

- Sensor-based validation (accelerometer, gyroscope) ensures realistic movement patterns  
- Route validation checks if movement follows actual road networks  
- Environmental verification confirms the disruption exists in that location  
- Device checks detect mock location apps, emulator usage, or developer mode  

**Even if GPS is spoofed, lack of real behavioral signals prevents fraudulent payouts.**

---

### 2. Data: Multi-Source Fraud Detection

The system analyzes multiple data points beyond GPS:

- Behavioral Data: movement patterns, speed, activity levels  
- Environmental Data: weather conditions, pollution levels, nearby user consistency  
- Device Data: sensor inputs, mock location detection  
- Network Data: IP vs GPS mismatch, abnormal location jumps  

AI models also detect **coordinated fraud groups**, where multiple users attempt to exploit the system with similar patterns.

---

### 3. UX Balance: Fairness for Genuine Users

DeliShield ensures that honest users are not penalized:

- Low-risk claims → instant payout  
- Medium-risk claims → quick verification (selfie/video)  
- High-risk claims → temporary hold with appeal option  

Additional safeguards include:
- Tolerance for network issues during bad weather  
- Grace buffer for minor inconsistencies  
- Clear communication when claims are flagged  

---

## System Workflow

1. A delivery worker registers on the DeliShield platform.  
2. The system collects location and activity data to create a risk profile.  
3. AI models analyze environmental and historical data to calculate the weekly premium.  
4. The platform continuously monitors external data sources such as weather and pollution levels.  
5. If a disruption exceeds the predefined threshold, the system triggers a claim and validates it using behavioral and environmental checks.  
6. The worker receives compensation for the income lost during the disruption period.  

---

## Tech Stack

### Frontend
- React.js  
- HTML  
- CSS  
- JavaScript  

### Backend
- Spring Boot (Java)  

### Database
- MySQL  

### AI / ML
- Python  
- Machine Learning models for risk analysis and fraud detection  

### External APIs
- Weather API  
- Pollution Data API  
- Payment Gateway API  

---

## Team

- D.Sri HimaVarsha  
- D.Sree Pooja  
- B.Likhitha  

---

## Final Insight

DeliShield moves beyond simple location-based validation and adopts a **behavior-based trust model**, ensuring resilience against modern fraud techniques like GPS spoofing and coordinated attacks.