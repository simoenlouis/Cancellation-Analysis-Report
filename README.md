# Cancellation-Analysis-Report
https://www.kaggle.com/datasets/ahsan81/hotel-reservations-classification-dataset

Here is the complete, professional, and business-ready translation of your report. The tone is tailored for both executive review and technical justification, incorporating the critical metrics and the precise numbers you provided.

---

# 📊 Customer Behavior Analysis & Reservation Cancellation Prediction Report

## 📌 I. Key Feature Insights (SHAP Analysis)

Based on statistical model outputs and **SHAP** (SHapley Additive exPlanations) value analysis, we identified the most critical features driving a customer’s decision to cancel a reservation:

### 1. Lead Time (`lead_time`) — *The Strongest Predictor*

* **Impact Direction:** **Strong Positive Correlation (+)**
* **Analysis:** The data proves that the time elapsed between the booking date and the actual arrival date is the single most decisive factor in the model. **As lead time increases, the probability of cancellation escalates exponentially.** Longer lead times grant customers the flexibility to change their plans, encounter unforeseen circumstances, or continue shopping for better alternatives.

### 2. Number of Special Requests (`no_of_special_requests`)

* **Impact Direction:** **Clear Negative Correlation (-)**
* **Analysis:** The model reveals that **an increase in the number of special requests significantly reduces the likelihood of cancellation.** A customer who specifies precise preferences (e.g., bed type, room view, early check-in) demonstrates a higher psychological commitment and a greater intent to stay.

### 3. Average Price Per Room (`avg_price_per_room`)

* **Impact Direction:** **Positive Correlation (+)**
* **Analysis:** Room pricing is directly proportional to cancellation rates. **Higher room rates correlate with an increased probability of cancellation.** Customers booking expensive rooms are more price-sensitive, frequently canceling if they find a more economical option or experience buyer's remorse regarding the high cost.

### 4. Online Booking/Cancellation Option (`online option`)

* **Impact Direction:** **Positive Correlation (+) / Risk Multiplier**
* **Analysis:** The convenience of frictionless, single-click online cancellation options makes it effortless for customers to back out without any personal accountability or friction. This ease of cancellation noticeably inflates the cancellation rates within the digital segment.

### 5. Availability of Car Parking Spaces (`car_parking_space`)

* **Impact Direction:** **Negative Correlation (-)**
* **Analysis:** Nuzla (guest) behavior shows that **reservations requesting or securing a garage/parking space have a lower probability of cancellation.** Guaranteeing a parking space offers substantial peace of mind, especially for road-trippers and traveling professionals, thereby locking in their reservation.
<img width="801" height="940" alt="image" src="https://github.com/user-attachments/assets/a124ec1b-accb-4816-8a46-382cd8710b0d" />
<img width="919" height="568" alt="image" src="https://github.com/user-attachments/assets/871f78fc-bf87-47f2-9f0a-6c20f22d8540" />

---

## 🎯 II. Strategic Business Recommendations

To minimize revenue leakage and curb escalating cancellation rates, we recommend implementing the following targeted operational strategies:

### 1. Active Management of Lead Time (`lead_time`)

* **Proactive Engagement Campaigns:** Establish an automated, intelligent communication system (SMS, WhatsApp, or email) to periodically engage guests with long-lead bookings. Forcing proactive micro-confirmations helps secure intent early on.
* **Online Booking Window Thresholds:** Implement a rolling cap on standard online bookings so they **cannot exceed 2 months (60 days) prior to the arrival date** for unverified channels, effectively cutting off high-risk, ultra-long lead times.

### 2. Optimization of Online Cancellation Policies

* **Partial Refund Architecture:** Transition away from free cancellation. Introduce a structured online cancellation fee where a fixed percentage of the deposit is non-refundable upon booking.
* **Strict Non-Refundable Deadlines:** Implement a tight window (e.g., 7 days post-booking) during which the deposit is fully refundable. Once this milestone passes, the booking automatically transitions into a strictly non-refundable status.

### 3. Upselling and Incentivizing Special Requests

* **Strategic UI/UX Interventions:** Redesign the digital booking engine to dynamically showcase and prompt "Special Requests" (e.g., dietary preferences, pillow menus, or room positioning). Guiding the user to customize their stay increases their cognitive buy-in and drastically drops their likelihood of canceling.

### 4. Dynamic Price Optimization (`Price Optimization`)

* **Price Elasticity Modeling:** Review and recalibrate room rate structures continuously against hyper-local competitor data. Offering subtle perks or value-adds instead of rigid flat rates prevents customers from dumping the booking due to perceived overpricing.

### 5. Leveraging Parking Space Constraints as an Anchor

* **Parking Space Guarantee Options:** Monetize or highlight parking capacity. Explicitly marketing a "Guaranteed Free/Secure Parking Slot" as an explicit line item during online checkout serves as a powerful anchor to retain drive-in guests.

---

## 📈 III. Model Evaluation & Justification

To align with our core strategic mandate—**minimizing financial losses from empty inventory and maximizing room occupancy**—we conducted a rigorous comparative analysis between our top-performing individual models and their combined output via a **Soft Voting Classifier**.

The audited test performance yielded the following metrics:

| Metric | LightGBM | XGBoost | Voting Classifier (Ensemble) |
| --- | --- | --- | --- |
| **Accuracy** | 90.00% | 88.33% | **89.71%** |
| **Precision** | 87.44% | 80.58% | **84.92%** |
| **Recall** | 81.15% | 84.85% | **83.42%** |
| **F1-Score** | 84.18% | 82.66% | **84.16%** |
| **ROC AUC** | 95.87% | 94.94% | **95.64%** |
| **Log Loss** | 0.2352 | 0.2909 | **0.2547** |
| **Cohen's Kappa** | 0.7689 | 0.7388 | **0.7655** |

---

### 📊 Statistical and Financial Analysis of Model Performance:

#### 1. The Individual Model Dilemma (The Precision-Recall Trade-off)

Evaluating our baseline algorithmic leaders (`LightGBM` and `XGBoost`) revealed an asymmetrical bias in how they handle predictions:

* **LightGBM:** Exhibited exceptional overall accuracy and an elite precision rate (**87.44%**), but suffered from a conservative capture rate, yielding a lower sensitivity to actual cancellations (**Recall = 81.15%**). **Financially, LightGBM completely misses 448 actual cancellations**, leaving massive unmitigated holes in hotel occupancy.
* **XGBoost:** Excellently targeted our primary business pain point by capturing the highest volume of high-risk cancellations (**Recall = 84.85%**). However, it did so at the cost of a high false-alarm rate, degrading its predictive precision down to **80.58%**. This risks alienating reliable, non-canceling guests via aggressive over-validation.

#### 2. The Ensemble Synergy (Breaking the Precision-Recall Frontier)

Deploying the **Voting Classifier (Soft Voting)** successfully shattered this statistical bottleneck, capturing the aggressive sensitivity of one model and the sharp discretion of the other:

* **Achieving Robust Balance:** The ensemble model optimized the performance frontier, driving **Recall up to 83.42%** (saving critical revenue compared to LightGBM) while anchoring a powerful **Precision rate at 84.92%** (significantly minimizing the false-alarm risks of XGBoost).
* **The Bottom-Line Financial Impact:** Mathematically, the Voting Classifier reduces missed cancellations significantly. **It misses only 394 cancellations compared to LightGBM's 448—reclaiming 54 unmitigated rooms directly back into active inventory management.**
* **Commercial Translation:** Operationally, this means the hotel can now **successfully flag 83.4% of all cancellations before they happen** (enabling proactive re-booking or policy enforcement). Concurrently, when the model flags a booking as a cancellation risk, **there is an 85% certainty that the prediction is correct**, allowing management to act decisively without the fear of penalizing loyal customers.

#### 3. Preservation of Model Stability

Crucially, this structural integration caused zero degradation to the global health or intelligence profiles of our data pipeline:

* The holistic **F1-Score** remains rock-solid and stable at **84.16%** (virtually matching LightGBM's peak while outperforming XGBoost).
* The model retains an elite discriminative capacity with an **ROC AUC of 95.64%**, while keeping predictive error (**Log Loss**) tightly bounded at a highly stable **0.2547**.
* **Cohen's Kappa (0.7655)** confirms that the model’s alignment with real-world target outcomes is substantial, robust, and completely free of statistical randomness.

### 🎯 Technical Conclusion:

The **Voting Classifier** is formally selected as the production-grade architecture for this project. It functions as a fail-safe engineering solution—neutralizing the individual operational weaknesses of LightGBM and XGBoost to hand management an optimized, dual-engine framework that maximizes occupancy protection (Recall) while maintaining elite forecasting precision.
<img width="548" height="455" alt="image" src="https://github.com/user-attachments/assets/2f017807-6574-497e-9641-bea1dc32c3ef" />
<img width="548" height="455" alt="image" src="https://github.com/user-attachments/assets/1bca8d63-b1a8-42d5-a673-e041bf590f4f" />
<img width="548" height="455" alt="image" src="https://github.com/user-attachments/assets/5767f422-3642-4a08-b7f3-f9cdfd22c3e8" />


