#  AI-Powered Income Protection for Delivery Workers

## Team Members:
Sushmasri (2300032754) , B.Likitha (2300032061) , MD Lathif (2300030433)

##  Problem
Delivery workers depend on daily earnings, but disruptions such as heavy rain, extreme heat, pollution, or curfews can prevent them from working. This leads to direct income loss, with no structured financial protection.

---

##  Solution
An AI-powered parametric insurance platform that provides automatic payouts when real-world disruptions affect a delivery worker’s ability to work.
The system combines environmental intelligence, behavioural verification, and biometric validation to ensure fast payouts while preventing fraud.

---

##  Target Users
Delivery partners (Swiggy/Zomato riders) who rely on daily income and are vulnerable to environmental disruptions.

##  System Workflow
1. User registers and subscribes to a weekly insurance plan  
2. System monitors activity, location, and environmental data  
3. External disruption (e.g., heavy rain) is detected  
4. AI verifies user authenticity using multi-layer validation  
5. Claim is automatically triggered  
6. Payout is credited  

---

##  AI Capabilities
- Risk prediction using weather/environmental data  
- Dynamic premium calculation  
- Fraud detection using behavioural and biometric signals  
- Trust score-based adaptive verification  

---

##  Weekly Pricing Model
- ₹50/week premium (example)  
- Coverage: up to ₹500/week  
- Dynamically adjusted based on risk level  

---

##  Trust-Based Verification Model

Each user is assigned a dynamic Trust Score:

### 🔹 High Trust (>80)
- Instant payouts  
- No additional verification  

### 🔹 Medium Trust (50–80)
- Multi-check validation:
  - GPS + Network  
  - Movement patterns  
  - Lactate + cell tower mapping  

### 🔹 Low Trust (<50)
- Strict validation:
  - Continuous monitoring  
  - Behavioral anomaly detection  
  - Possible manual/physical verification  

---

##  Advanced Fraud Detection System

The system uses multi-layer verification instead of relying only on GPS.

###  Multi-Source Verification
- GPS + IP/network location cross-verification  
- Movement pattern tracking (active vs static behavior)  
- Claim timing and behavior analysis  
- Detection of coordinated or repeated fraud  


##  Lactate + Cell Tower Verification (New Upgrade )

To enhance fraud detection—even when GPS is OFF—the system introduces a hybrid verification model:

### 🔹 Lactate-Based Effort Detection
- Measures physical exertion levels using wearable/sensor data  
- Confirms whether the user was actually performing delivery activity  
- Detects fake inactivity claims  

### 🔹 Cell Tower Location Mapping
- Lactate/device data is mapped to the nearest cell tower  
- Verifies whether the registered phone number exists in that area  
- Works independently of GPS status (ON/OFF)  

### 🔹 Central Server Integration
A dedicated backend service acts as a verification engine:
- Connects with telecom/network data  
- Validates device presence in a region  
- Cross-checks lactate + movement + timing  
- Ensures real-time fraud detection  


##  Note
- Even if GPS is OFF → user can still be verified  
- Fake users cannot bypass the system using spoofing  

---

##  Phone Status-Based Fraud Logic

###  Phone Switched OFF During Claim
- Automatically flagged as high-risk / potential fraud  
- Claim is temporarily blocked  
- User marked for investigation  

###  Genuine Cases (Edge Scenario)
If the phone is genuinely switched off:
- System triggers manual enquiry process  
- Cross-checks:
  - Past behavior  
  - Trust score  
  - Activity history  
- Claim may be approved after validation  


##  Note
This balances:
- Strict fraud prevention  
- Fairness for genuine users  

---

##  Prototype
Frontend prototype demonstrates:
- User onboarding  
- Plan selection  
- Trust & risk score  
- Fraud detection flow  
- Automated claim simulation  

---

## Youtube Video : 
https://youtu.be/CiMu9Ii37Xw?si=ZRMUI_tzmBFQt9_H

---

##  Conclusion
This system provides a robust financial safety net for delivery workers by combining:
- AI-based disruption detection  
- Automated payouts  
- Multi-layer fraud prevention  
- Lactate + telecom-based verification (innovative layer)  
It ensures fast, fair, and secure insurance, making it highly scalable for the gig economy.
