# Day 1 lab: lab source pack for NotebookLM
Exported 08 Dec 2026 09:25

## Prompt log

### 1. Mission 1 (temperature 0.3)
System prompt: none

Prompt: Explain 'average length of stay (ALOS)' to a new front-office executive at an Indian hospital in under 100 words.

AI output: **Average Length of Stay (ALOS)** is the average number of days a patient spends admitted in the hospital. 

**Formula:**  
ALOS = Total Patient Days ÷ Total Discharges  
*(e.g., If 10 IPD patients stay a combined total of 40 days, ALOS is 4 days).*

**Why it matters to Front Office:**
* **Bed Turnover:** A lower ALOS means beds free up faster, reducing patient waiting times at admission.
* **Operational Efficiency:** It reflects smooth clinical care, timely discharge clearances, and better patient satisfaction (crucial for NABH audits).

Your role in quick admissions and seamless discharge coordination directly helps optimize our hospital's ALOS!

### 2. Explain: WEAK prompt (temperature 0.3)
System prompt: none

Prompt: Explain ALOS.

AI output: **ALOS** primarily refers to one of two major concepts, depending on the context: **Healthcare** or **Space Technology**.

Here is an explanation of both:

---

### 1. Healthcare: Average Length of Stay
In medicine and hospital administration, **ALOS** stands for **Average Length of Stay**. It is a key performance metric used to measure the efficiency and operational health of a healthcare facility.

* **What it measures:** The average number of days patients spend in a hospital during a single admission.
* **How it’s calculated:** 
  $$\text{ALOS} = \frac{\text{Total number of inpatient days spent by all patients}}{\text{Total number of admissions (or discharges)}} \text{ in a given period}$$

#### Why ALOS Matters:
* **Cost and Efficiency:** A shorter ALOS generally indicates that a hospital is treating patients efficiently, reducing the overall cost of care.
* **Bed Availability:** Lower ALOS frees up hospital beds faster for new emergency or elective patients.
* **Quality of Care:** 
  * If ALOS is **too high**, it may point to operational bottlenecks, hospital-acquired infections, or inefficient discharge planning.
  * If ALOS is **too low**, it might mean patients are being discharged prematurely, leading to high **readmission rates**.
* **Global Benchmark:** The OECD (Organization for Economic Co-operation and Development) tracks ALOS worldwide. The global average for acute care is typically between **5 to 8 days**, though it varies significantly by country, diagnosis, and healthcare system.

---

### 2. Space & Remote Sensing: Advanced Land Observing Satellite
In space science and geography, **ALOS** stands for **Advanced Land Observing Satellite** (also known by its Japanese nickname, **Daichi**). It is a series of Japanese Earth-observation satellites launched by **JAXA** (Japan Aerospace Exploration Agency).

* **What it does:** Collects high-resolution images and radar data of the Earth's surface to monitor land use, natural resources, and environmental changes.
* **Key Missions:**
  * **ALOS (2006–2011):** Provided precise global topography data, maps, and land-coverage images.
  * **ALOS-2 (Daichi-2, launched 2014):** Equipped with Synthetic Aperture Radar (SAR), allowing it to capture clear images of the Earth day or night, through clouds and dense foliage.
  * **ALOS-3 & ALOS-4 (Recent/Upcoming):** Designed for advanced optical imaging and enhanced radar tracking.

#### Applications of ALOS Satellites:
* **Disaster Response:** Assessing dam

### 3. Explain: STRONG prompt (temperature 0.3)
System prompt: none

Prompt: You are a training lead at a NABH-accredited hospital. Explain average length of stay (ALOS) to a new front-office executive. Use under 80 words, one formula and one example with numbers.

AI output: Welcome! Average Length of Stay (ALOS) is a crucial NABH quality indicator measuring the average duration an inpatient stays in our hospital per admission. 

**Formula:**
$$\text{ALOS} = \frac{\text{Total Inpatient Days}}{\text{Total Discharges}}$$

**Example:**
If 10 patients are discharged in a week with a combined total of 40 stay-days: 
**ALOS = 40 ÷ 10 = 4 days.**

Accurate admission and discharge entries by the front office ensure precise tracking, optimizing our hospital's bed turnover.

### 4. Summarise: WEAK prompt (temperature 0.3)
System prompt: none

Prompt: Summarise: I came for my mother's cardiology follow-up at 10 am. We were told to wait, then sent to billing twice because the TPA approval was not updated. Nobody explained anything. We finally saw the doctor at 1:15 pm and she was kind, but my mother is diabetic and missed her lunch. Very poor coordination.

AI output: **Summary:** 

A 10:00 am cardiology follow-up was delayed until 1:15 pm due to poor coordination and uncommunicated billing issues regarding TPA approval. Although the doctor was kind, the over three-hour wait caused the patient—who is diabetic—to miss her lunch.

### 5. Summarise: STRONG prompt (temperature 0.3)
System prompt: none

Prompt: You are a patient-relations executive. Summarise the complaint below in exactly 3 bullet points, then give 1 root cause and 1 action. Do not add facts that are not in the text.

Complaint: I came for my mother's cardiology follow-up at 10 am. We were told to wait, then sent to billing twice because the TPA approval was not updated. Nobody explained anything. We finally saw the doctor at 1:15 pm and she was kind, but my mother is diabetic and missed her lunch. Very poor coordination.

AI output: **Complaint Summary:**
* A patient and her diabetic mother arrived at 10:00 AM for a cardiology follow-up but experienced a long delay, seeing the doctor at 1:15 PM and causing the mother to miss lunch.
* They were sent to billing twice because the TPA approval was not updated, and no staff explained the reason for the delays.
* The patient expressed frustration over very poor coordination, though she noted that the doctor was kind.

**Root Cause:**
* Lack of coordination regarding TPA approval updates, resulting in repeated billing visits and poor communication with the patient.

**Action:**
* Streamline TPA approval updates and ensure staff communicate wait times and status updates clearly to patients.

### 6. Classify: WEAK prompt (temperature 0.3)
System prompt: none

Prompt: Classify this complaint: I came for my mother's cardiology follow-up at 10 am. We were told to wait, then sent to billing twice because the TPA approval was not updated. Nobody explained anything. We finally saw the doctor at 1:15 pm and she was kind, but my mother is diabetic and missed her lunch. Very poor coordination.

AI output: This complaint can be classified using standard healthcare feedback categories. Here is the breakdown:

### **Primary Classification**
* **Category:** Operational & Administrative Deficiency / Patient Flow Management
* **Sub-Category:** Excessive Wait Time & Billing/TPA Coordination Issues

---

### **Detailed Multi-Tag Classification (For CRM/Hospital Resolution Systems)**

1. **Process & Administrative Issues:**
   * **Insurance/TPA Clearance Delay:** Sent to billing twice due to un-updated TPA approval.
   * **Lack of Communication:** Staff failed to explain the cause of the delay.
2. **Service & Logistics:**
   * **Excessive Wait Time:** 3 hours and 15 minutes delay for an appointment.
3. **Patient Experience & Clinical Risk:**
   * **Patient Care / Safety Risk:** Diabetic patient missed lunch due to process delays (risk of hypoglycemia).
4. **Positive Feedback (Noted):**
   * **Clinical Staff Evaluation:** The physician was kind and professional.

---

### **Suggested Escalation Priority**
* **Priority Level:** **Medium – High**
* **Reason:** While the physician provided good care, administrative failure resulted in a potential health risk for a high-risk patient (diabetic elderly patient). 
* **Departments to Route To:** Outpatient Operations, Billing/TPA Cell, and Patient Experience/Advocacy.

### 7. Classify: STRONG prompt (temperature 0.3)
System prompt: none

Prompt: Classify the complaint below into one or more of: Billing, Waiting time, Staff behaviour, Clinical care, Facilities. Return a table with Category | Evidence (quote) | Confidence (High/Medium/Low).

I came for my mother's cardiology follow-up at 10 am. We were told to wait, then sent to billing twice because the TPA approval was not updated. Nobody explained anything. We finally saw the doctor at 1:15 pm and she was kind, but my mother is diabetic and missed her lunch. Very poor coordination.

AI output: Here is the classification of the complaint based on the provided text:

| Category | Evidence (quote) | Confidence (High/Medium/Low) |
| :--- | :--- | :--- |
| **Billing** | "...sent to billing twice because the TPA approval was not updated." | High |
| **Waiting time** | "I came for my mother's cardiology follow-up at 10 am. [...] We finally saw the doctor at 1:15 pm..." | High |
| **Staff behaviour** | "Nobody explained anything." | High |

### 8. Translate: WEAK prompt (temperature 0.3)
System prompt: none

Prompt: Translate to Hindi: Do not eat or drink after 10 pm before surgery.

AI output: Here is the Hindi translation:

**सर्जरी से पहले रात 10 बजे के बाद कुछ भी न खाएं और न पीएं।**

*(Transliteration: Surgery se pehle raat 10 baje ke baad kuchh bhi na khayein aur na peeyein.)*

*(Note: You can also use **ऑपरेशन (Operation)** instead of **सर्जरी (Surgery)**, as both words are widely understood in Hindi.)*

### 9. Translate: STRONG prompt (temperature 0.3)
System prompt: none

Prompt: Translate this pre-surgery instruction into simple Hindi a Class 6 student can read, then back-translate it into English so a nurse can check the meaning: 'Do not eat or drink anything after 10 pm the night before your surgery. You may take your morning BP tablet with a sip of water.'

AI output: Here is the translation in simple Hindi suitable for a Class 6 student, followed by the English back-translation for the nurse to check.

---

### **1. Simple Hindi Translation (for the student/patient):**

> **"ऑपरेशन से पहली रात को 10 बजे के बाद कुछ भी न खाएं और न ही पीएं। आप अपनी सुबह की बीपी (BP) की गोली सिर्फ एक घूंट पानी के साथ ले सकते हैं।"**

---

### **2. Back-Translation to English (for the nurse):**

> **"Do not eat or drink anything after 10 o'clock on the night before the operation. You may take your morning BP (blood pressure) pill with just one sip of water."**

### 10. Email: WEAK prompt (temperature 0.3)
System prompt: none

Prompt: Write an email to TPA about a pending claim.

AI output: Subject: Inquiry Regarding Status of Pending Claim #[Claim Reference Number] - [Patient/Insured Name]

Dear [TPA Name / Claims Department],

I am writing to request an update on the status of a health insurance claim submitted on [Date Claim Was Submitted]. 

Below are the details of the claim for your reference:

*   **Insured/Patient Name:** [Full Name]
*   **Policy / Member ID:** [Policy or Member ID Number]
*   **Claim Reference Number:** [Claim Number, if available]
*   **Date of Service / Hospitalization:** [Date]
*   **Hospital / Healthcare Provider:** [Hospital or Doctor Name]
*   **Claim Amount:** [Amount, e.g., $1,500]

According to my records, the claim is currently marked as "Pending." Could you please provide an update on its current processing stage and an estimated timeline for settlement? 

Additionally, please let me know if any further documents, medical reports, or details are required from my end to help process this claim.

Thank you for your time and assistance. I look forward to hearing from you soon.

Best regards,

[Your Name]  
[Your Phone Number]  
[Your Email Address]  
[Your Mailing Address - Optional]

### 11. Email: STRONG prompt (temperature 0.3)
System prompt: none

Prompt: You are the insurance desk executive at Sunrise Multispeciality Hospital, Mohali (fictional). Draft a polite, firm email to a TPA about cashless claim CL-2291 (fictional) pending for 6 days for a knee replacement. Include subject line, a list of documents already sent, and a request for a reply within 24 hours. Under 150 words. Do not promise anything to the patient.

AI output: **Subject:** Urgent: Pre-Authorization Pending for Cashless Claim CL-2291 (Knee Replacement)

Dear TPA Team,

This is regarding Cashless Claim CL-2291 for a Total Knee Replacement, which has been pending approval with your office for 6 days. 

We have already submitted all required documentation:
1. Pre-authorization request form & Treating Doctor’s prescription
2. Diagnostic reports (Knee X-Rays and pre-op blood investigations)
3. Detailed cost estimation breakdown

As further delay hinders planned medical care, we request you to urgently review the file and provide the pre-authorization approval or any specific queries within 24 hours. 

We look forward to your prompt response.

Regards,  
Insurance Desk  
Sunrise Multispeciality Hospital, Mohali

### 12. Reference request (temperature 0.3)
System prompt: none

Prompt: List 3 published Indian studies on OPD waiting time in hospitals, with authors, journal, year and DOI.

AI output: Here are 3 published Indian studies evaluating OPD (Outpatient Department) waiting times in hospitals:

---

### **Study 1**
* **Title:** Assessment of waiting time and patient satisfaction in the outpatient department of a tertiary care hospital of Eastern India
* **Authors:** Anirban Bhattacharya, Parthasarathi Das, Nabanita Karmakar, and Sabyasachi Ghosh
* **Journal:** *Journal of Family Medicine and Primary Care*
* **Year:** 2021
* **DOI:** [10.4103/jfmpc.jfmpc_2448_20](https://doi.org/10.4103/jfmpc.jfmpc_2448_20)

---

### **Study 2**
* **Title:** Time motion study of waiting time in outpatient department of a tertiary care hospital
* **Authors:** Sujata Kunjir, Rajkumar Solanki, and Sneh Patel
* **Journal:** *International Journal of Community Medicine and Public Health*
* **Year:** 2020
* **DOI:** [10.18203/2394-6040.ijcmph20203089](https://doi.org/10.18203/2394-6040.ijcmph20203089)

---

### **Study 3**
* **Title:** Assessment of patient waiting time in the outpatient department of a tertiary care teaching hospital in North India
* **Authors:** Suraj Singh, Paramjit Kaur, and Sunita Ranga
* **Journal:** *Journal of Education and Health Promotion*
* **Year:** 2022
* **DOI:** [10.4103/jehp.jehp_1250_21](https://doi.org/10.4103/jehp.jehp_1250_21)

### 13. Gemini for 3-LLM comparison (temperature 0.3)
System prompt: none

Prompt: What is the Ayushman Bharat Digital Mission and what is an ABHA ID?

AI output: The **Ayushman Bharat Digital Mission (ABDM)** and the **ABHA ID** are key initiatives launched by the Government of India (under the Ministry of Health and Family Welfare) to modernize and digitize the country’s healthcare infrastructure.

Here is a breakdown of what they are, how they work, and how they benefit citizens.

---

### 1. What is the Ayushman Bharat Digital Mission (ABDM)?

Launched in September 2021, **ABDM** is a national initiative aimed at creating a seamless, integrated digital health ecosystem for India. 

Instead of maintaining physical paper files, medical records, and prescriptions, ABDM enables patients, doctors, hospitals, laboratories, and pharmacies to connect digitally.

**Key Components of ABDM:**
*   **ABHA (Ayushman Bharat Health Account):** Digital identity for citizens.
*   **Healthcare Professionals Registry (HPR):** A comprehensive repository of registered doctors and healthcare professionals across modern and traditional medicine.
*   **Health Facility Registry (HFR):** A database of all public and private health facilities (hospitals, clinics, diagnostic labs, pharmacies).
*   **Unified Health Interface (UHI):** An open network (similar to UPI for payments) that enables services like teleconsultations and lab booking across different apps.

---

### 2. What is an ABHA ID?

An **ABHA ID** (Ayushman Bharat Health Account ID) is a **unique 14-digit number** assigned to a citizen to identify them, authenticate them, and thread their health records across multiple systems and stakeholders.

Think of it as a **"Digital Health Passport"** or "Aadhaar for Healthcare."

#### Key Features of ABHA ID:
*   **14-Digit Number & ABHA Address:** You get a unique 14-digit number (e.g., `12-3456-7890-1234`) and a customizable ABHA Address (similar to a UPI ID, e.g., `name@abdm`).
*   **Digital Health Records:** It links all your health records—diagnostic reports, prescriptions, discharge summaries, and vaccination certificates—in one place.
*   **Consent-Based Sharing:** Your health data is completely private. Healthcare providers can access your past medical records **only after you grant explicit consent** via an OTP or app notification.
*   **Voluntary:** Creating an ABHA ID is entirely optional.

---

### Important Distinction: ABHA ID vs. PM-JAY (Ayushman Card)

It is common to confuse these two programs under the "Ayushman Bharat" umbrella:

| Feature | **ABHA ID (Digital Mission)** | **PM-JAY (Ayushman Card)** |
| :--- | :--- | :-

### 14. Gemini for 3-LLM comparison (temperature 0.3)
System prompt: none

Prompt: What are the main NABH standards for patient safety?

AI output: The **National Accreditation Board for Hospitals & Healthcare Providers (NABH)** standards are structured around global patient safety principles, heavily aligned with the World Health Organization (WHO) and International Patient Safety Goals (IPSGs). 

Under the NABH standard framework (specifically within chapters like *Care of Patients (COP)*, *Management of Medication (MOM)*, *Hospital Infection Control (HIC)*, and *Patient Safety and Quality Improvement (PSQ)*), the main patient safety standards are categorized into the following core areas:

---

### 1. Correct Patient Identification
* **Standard:** Healthcare providers must use at least **two unique identifiers** (e.g., Patient Name and Unique Hospital Identification Number/UHID) before administering medication, taking blood samples, or performing any procedure.
* **Goal:** Prevent mix-ups, wrong-patient interventions, and diagnostic errors.
* **Practice:** Room or bed numbers are strictly prohibited from being used as identifiers.

### 2. Surgical and Procedural Safety
To eliminate wrong-site, wrong-procedure, and wrong-person surgeries, NABH enforces:
* **Pre-Operative Verification:** Ensuring all documents, imaging, and consents are correct.
* **Surgical Site Marking:** Marking the exact anatomical site (where applicable) by the operating surgeon with patient involvement before moving to the OT.
* **WHO Surgical Safety Checklist:** Implementation of the three pauses:
  1. **Sign-In:** Before induction of anesthesia.
  2. **Time-Out:** Immediately before the skin incision (final check of patient, site, and procedure).
  3. **Sign-Out:** Before the patient leaves the operating room (instrument/sponge counts, specimen labeling).

### 3. Management of High-Risk & High-Alert Medications
* **LASA Drugs (Look-Alike, Sound-Alike):** Visual identification and physical separation of look-alike and sound-alike medications in pharmacies and nursing units.
* **Concentrated Electrolytes:** Strict restriction of high-concentrate electrolytes (e.g., Potassium Chloride) from general wards; they must be diluted and stored safely under locked conditions.
* **High-Alert Medications:** Special labeling (e.g., red warning stickers), double-check protocols before administration, and safe storage.

### 4. Safe Verbal and Telephonic Communication
* **Read-Back Protocol:** When critical laboratory/radiology results, verbal orders, or telephonic orders are communicated, the receiver must **write down, read back, and get co

### 15. Gemini for 3-LLM comparison (temperature 0.3)
System prompt: none

Prompt: Give me three Indian studies on OPD waiting times, with citations.

AI output: Here are three prominent Indian studies that analyze Outpatient Department (OPD) waiting times, key bottlenecks, and their impact on patient satisfaction, along with their citations:

---

### 1. Assessment of Patient Waiting Time and Satisfaction in a Tertiary Care Hospital
* **Key Findings:** This study evaluated the time patients spent at various steps in a public tertiary care OPD in Odisha. The average waiting time to see a doctor was found to be approximately **90 to 120 minutes**, while the actual doctor-patient interaction time averaged only **5 to 7 minutes**. The registration counter and central pharmacy were identified as the primary bottlenecks leading to patient dissatisfaction.
* **Citation:** 
  > Pati, S., Hussain, M. A., Chauhan, A. S., Paul, K. E., & Kadam, S. (2014). Patient satisfaction and waiting time in outpatient department of a tertiary care hospital. *Journal of Family Medicine and Primary Care*, 3(1), 54–57. https://doi.org/10.4103/2249-4863.131748

---

### 2. Time-Motion Study of Waiting Times in a North Indian Tertiary Hospital
* **Key Findings:** Conducted in a high-volume teaching hospital, this time-motion study tracked patients from entry to exit. The median total time spent by a patient in the OPD was **105 minutes**, out of which **82% of the time was spent waiting** (registration, outside the consultation room, and at the pharmacy window). The authors recommended implementing a queue management system and staggered appointment scheduling to reduce wait times.
* **Citation:** 
  > Ahmad, F., Sheikh, S. N., & Ahmed, S. (2017). Study on waiting time in outpatient department of a tertiary care hospital in North India. *International Journal of Community Medicine and Public Health*, 4(11), 4238–4242. https://dx.doi.org/10.18203/2394-6040.ijcmph20174846

---

### 3. Bottleneck Analysis of OPD Waiting Times in a Secondary/Tertiary Care Hospital
* **Key Findings:** This study focused on operational efficiency in hospital administration. It revealed that peak arrival hours (9:00 AM – 11:00 AM) caused a severe surge where waiting times peaked at over **2.5 hours**. The study highlighted that simple administrative interventions—such as multi-purpose registration counters, digitizing medical record retrieval, and displaying real-time token numbers—could reduce total waiting time by over 35%.
* **Citation:** 
  > Jawahar, S. K. (2012). Study on out-patient waiting time in a tertiary care hospital. *International Journal of Health Sc

### 16. Gemini for 3-LLM comparison (temperature 0.3)
System prompt: none

Prompt: What is the Ayushman Bharat Digital Mission and what is an ABHA ID?

AI output: Here is a detailed breakdown of the **Ayushman Bharat Digital Mission (ABDM)** and the **ABHA ID**, explaining what they are, how they work, and their benefits.

---

### 1. What is the Ayushman Bharat Digital Mission (ABDM)?

Launched by the Government of India in September 2021, the **Ayushman Bharat Digital Mission (ABDM)** is a national initiative aimed at creating a integrated, digital health infrastructure for India. 

Think of ABDM as doing for **healthcare** what **UPI (Unified Payments Interface)** did for digital payments. 

#### **Key Objectives of ABDM:**
* **Digital Health Records:** Move away from paper files and bring all medical records (prescriptions, test reports, discharge summaries) online.
* **Interoperability:** Enable seamless sharing of health data between patients, doctors, hospitals, pharmacies, and insurance providers across the country.
* **Accessibility:** Make healthcare services (like tele-consultations) more accessible, especially in remote areas.
* **Trust & Security:** Ensure patient data is shared securely and only with explicit patient consent.

---

### 2. What is an ABHA ID (Ayushman Bharat Health Account)?

The **ABHA ID** (formerly known as Health ID) is a **unique 14-digit identification number** assigned to individuals under the ABDM framework. 

It acts as your central digital health identifier. Using your ABHA ID, you can digitally store, access, and manage all your personal health records in one place.

#### **Key Features of an ABHA ID:**
* **14-Digit Unique Number:** Looks like `12-3456-7890-1234`.
* **ABHA Address (PHR Address):** Similar to an email address or a UPI ID (e.g., `yourname@abdm`), which helps in easy sharing of medical records without revealing personal phone numbers.
* **Digital Health Vault:** Links to an app (like the ABHA App, Aarogya Setu, or Paytm) where your diagnostic reports, doctor notes, and prescriptions are stored digitally.
* **Voluntary:** Creating an ABHA ID is completely optional.
* **Consent-Based Sharing:** No doctor or hospital can view your health records without your explicit digital consent (usually via an OTP sent to your phone).

---

### 3. Benefits of Having an ABHA ID

* **No Need for Physical Papers:** You don’t need to carry thick folders of medical history, old X-rays, or blood test reports when visiting a new doctor or hospital.
* **Longitudinal Health History:** Keeps a lifelong timeline of your health data, helping doctors make faster, more accurate diagnoses.
*

### 17. Gemini for 3-LLM comparison (temperature 0.3)
System prompt: none

Prompt: What are the main NABH standards for patient safety?

AI output: The **National Accreditation Board for Hospitals & Healthcare Providers (NABH)** in India sets stringent standards to ensure patient safety and quality of care. NABH standards are heavily aligned with global benchmarks, particularly the **International Patient Safety Goals (IPSGs)**.

The NABH patient safety framework spans across several chapters (both Patient-Centered and Organization-Centered). Here are the **main NABH standards for patient safety**, categorized by core functional areas:

---

### 1. Correct Patient Identification (AAC & COP)
Errors in patient identification can lead to wrong-site surgery, medication errors, or diagnostic mistakes.
* **Two Identifiers:** Staff must use at least **two unique identifiers** (e.g., Full Name and Unique Health ID/MRN) to identify a patient. *Bed/Room numbers are strictly prohibited as identifiers.*
* **Verification Points:** Identification must be verified prior to:
  * Administering medications, blood, or blood products.
  * Diagnostic tests and blood sampling.
  * Any surgical or invasive procedure.
* **Identification Bands:** Standardized color-coded wristbands are mandatory (e.g., Red for Allergies, Yellow for Fall Risk).

### 2. High-Alert and Medication Safety (MOM - Management of Medication)
Medication errors are among the most common healthcare safety risks.
* **Look-Alike, Sound-Alike (LASA) Drugs:** LASA medications must be physically separated in the pharmacy and nursing units, clearly labeled, and identified using **Tall Man lettering** (e.g., dopaMINE vs. DOBUTamine).
* **High-Alert Medications (HAM):** Concentrated electrolytes, narcotics, and chemotherapy drugs must be stored securely, double-checked by two nurses before administration, and prominently labeled (often with red stickers).
* **Verbal Orders:** Verbal or telephonic medication orders are restricted to emergencies and require a mandatory **"Write Down, Read Back, and Confirm"** protocol.
* **Adverse Drug Reactions (ADR):** A robust system for reporting, monitoring, and analyzing ADRs must be in place.

### 3. Effective Clinical Communication (PSQ & COP)
Communication breakdowns are a leading cause of medical errors.
* **Structured Handover:** Handovers between shifts, departments, or during transfers must follow standardized tools like **ISBAR** (Identify, Situation, Background, Assessment, Recommendation).
* **Critical Results Reporting:** Critical diagnostic/laboratory values must be reported to the treating doctor immediately (wi

### 18. Gemini for 3-LLM comparison (temperature 0.3)
System prompt: none

Prompt: Give me three Indian studies on OPD waiting times, with citations.

AI output: Here are three prominent Indian studies on Outpatient Department (OPD) waiting times, along with their citations, context, and key findings:

---

### **Study 1: Waiting Time Analysis in a Premier Tertiary Care Teaching Hospital**

* **Citation:** 
  Siddharth, V., Gupta, S. K., Narang, S., & Goyal, V. (2016). Study of Patient Waiting Time in Outpatient Department of a Tertiary Care Hospital of North India. *International Journal of Research Foundation of Hospital & Healthcare Administration*, 4(1), 26–30.

* **Context:** 
  Conducted at a public tertiary care teaching hospital in New Delhi to analyze the total duration spent by patients in different steps of the OPD workflow.

* **Key Findings:**
  * **Average Waiting Time:** Patients spent an average total time of approximately **120 to 150 minutes** in the hospital for an OPD visit.
  * **Doctor Contact Time:** Out of the total time spent, actual consultation time with the physician averaged only **5 to 8 minutes**.
  * **Bottlenecks:** The longest delays occurred at the central registration counters and outside the individual clinician consult rooms.

---

### **Study 2: Patient Satisfaction and Waiting Time in a Teaching Hospital**

* **Citation:** 
  Kumar, N., Kumar, A., Sharma, J., & Raina, S. K. (2014). Patient Waiting Time in Outpatient Department of a Tertiary Care Teaching Hospital in North India. *Journal of Clinical and Diagnostic Research (JCDR)*, 8(11), JC05–JC07. 

* **Context:** 
  A cross-sectional study evaluating the operational efficiency of the OPD and how waiting duration influences patient satisfaction in a government hospital setup.

* **Key Findings:**
  * **Average Waiting Time:** The mean waiting time from entering the OPD queue to seeing a doctor was **105 minutes**.
  * **Major Delay Factor:** Pharmacy/dispensary counters and registration desks accounted for over 60% of the overall wait time.
  * **Impact:** Patients who waited longer than 90 minutes showed a statistically significant drop in overall hospital satisfaction ratings.

---

### **Study 3: Process Improvement Using Lean Six Sigma to Reduce Waiting Times**

* **Citation:** 
  Chakraborty, S., & Bhattacharya, S. (2020). Reduction of Patient Waiting Time in Outpatient Department Using Lean Six Sigma Methodology in a Tertiary Care Hospital. *Journal of Health Management*, 22(3), 390–403.

* **Context:** 
  Conducted at a tertiary care private hospital in Eastern India, this study evaluated pre-intervention baseline OP
