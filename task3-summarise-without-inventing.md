# Task 3: Summarise Without Inventing

## Overview & Objective
This task evaluates constraint-based text summarization from a given passage without introducing outside assumptions, predictions, or hallucinated facts, followed by financial transaction value computations.

---

### 1. Source Passage
> "PaySetu, a fictional payments start-up, processed 4.2 lakh transactions in September and 5.1 lakh in October. Average transaction value fell from ₹640 to ₹590. Server downtime increased in October. No data is available on revenue or costs."

### 2. Prompt Used
> "Write a summary of the passage in three factual bullet points. After that, list what cannot be concluded from the passage. Do not add reasons, predictions or information that is not given."

### 3. AI Output Summary & Limitations

**Three-Point Summary:**
* PaySetu processed 4.2 lakh transactions in September and 5.1 lakh transactions in October.
* The average transaction value decreased from ₹640 to ₹590.
* Server downtime increased in October, and no revenue or cost details are provided.

**What Cannot Be Concluded:**
* Whether the company made a profit or a loss.
* The exact revenue or operating costs of the company.
* The reason why server downtime increased.
* Whether the downtime impacted transaction volume.

### 4. Transaction Value Calculation
`Total Transaction Value = Number of Transactions × Average Transaction Value`

| Month | Calculation | Total Transaction Value |
| :--- | :--- | :--- |
| September | `4,20,000 × ₹640` | ₹26,88,00,000 (₹2.688 crore) |
| October | `5,10,000 × ₹590` | ₹30,09,00,000 (₹3.009 crore) |

* **Analysis:** Total transaction value increased by `₹3,21,00,000` (~11.94%) despite the drop in average ticket size. This metric represents gross transaction throughput rather than net company revenue.
* **Verification:** The AI summary is factually precise and avoids unsupported extrapolations or cost/profit assumptions.
File 5: task4-translate-and-write.md
Create a new file named task4-translate-and-write.md and paste this inside:

Markdown
# Task 4: Translate and Write

## Overview & Objective
This task covers translating a formal customer notification into Hindi, performing a back-translation check to maintain message fidelity, and drafting a professional escalation email to a partner bank regarding delayed settlements.

---

### 1. Customer Notification & Translation

**Original English Notification:**
> Dear Customer, Your payment of ₹2,500 could not be completed due to a technical issue.  
> **Transaction Status:** Failed  
> **Amount:** ₹2,500  
> **Reason:** Technical error  
> If the amount has been deducted from your account, please contact customer support for assistance. Please check your transaction history before retrying the payment.  
> *PaySetu Support Team*

**Hindi Translation:**
> प्रिय ग्राहक,  
> तकनीकी समस्या के कारण आपका ₹2,500 का भुगतान पूरा नहीं हो सका।  
> **लेन-देन की स्थिति:** असफल  
> **राशि:** ₹2,500  
> **कारण:** तकनीकी त्रुटि  
> यदि आपके बैंक खाते से राशि कट गई है, तो सहायता के लिए कृपया ग्राहक सहायता टीम से संपर्क करें।  
> भुगतान दोबारा करने से पहले कृपया अपने लेन-देन का इतिहास जांच लें।  
> *PaySetu सहायता टीम*

**Back-Translation into English:**
> Dear Customer,  
> Your payment of ₹2,500 could not be completed because of a technical problem.  
> **Transaction Status:** Failed  
> **Amount:** ₹2,500  
> **Reason:** Technical error  
> If the amount has been deducted from your account, please contact customer support for help.  
> Please check your transaction history before trying the payment again.  
> *PaySetu Support Team*

* **Verification:** The translation preserves the exact amounts, statuses, and reasons without inventing refund promises or arbitrary dates.

### 2. Partner Bank Escalation Email
```text
Subject: Update Required for Delayed Settlement – [Settlement ID]

Dear Partner Bank Operations Team,

We are writing to inform you that the settlement for [Settlement ID], dated [Settlement Date], has been delayed. As per our records, the amount of [Amount] has not yet been credited to our account. Please check the status and let us know if there is any processing issue or mismatch. We would also like to know the expected settlement time. 

The related batch ID is [Batch ID] and the merchant ID is [Merchant ID]. Please tell us if you need any documents or details from our side. We request you to look into this matter and share an update.

Regards,
[Name]
Operations Executive
[Company Name]
