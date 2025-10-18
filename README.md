# Handwritten Digit Recognition (CNN)

A production-style project that trains a **Convolutional Neural Network** to classify MNIST-like handwritten digits from Kaggle-style CSVs (`Train.csv` with labels, `test.csv` without). It includes training, evaluation (confusion matrix + report), model saving/loading, and batch prediction to CSV.

## Demo (results)
<img width="485" height="488" alt="Screenshot 2025-10-18 142151" src="https://github.com/user-attachments/assets/bc493327-1baa-461e-950a-8248eebcf074" />
<img width="455" height="487" alt="Screenshot 2025-10-18 142202" src="https://github.com/user-attachments/assets/62091abb-15e7-4181-a37d-72ac8f96c662" />
<img width="579" height="341" alt="Screenshot 2025-10-18 142218" src="https://github.com/user-attachments/assets/e3297245-2d51-43d3-bba2-6b944d96a190" />

- Val accuracy: ~**99%** (with the default CNN & 10–12 epochs)
## 📊 Results

**Overall accuracy:** **99.46%** (on 8,400 validation images)


**Macro avg / Weighted avg f1-score:** **0.9946**

> Confusion is minimal and mostly occurs among visually similar digits (e.g., 3↔8, 5↔6). The model is robust across classes.

---

## 💼 Business Impact

- **Automates data entry at scale**  
  Digitizes handwritten forms, invoices, bank slips, and logistics labels—reducing manual keying and the associated error rate.

- **Cuts processing time & cost**  
  Example: For **100k forms/day**, at 6–8 seconds per manual entry, automation with 99.46% accuracy saves **~170–220 hours/day**, translating to **$15k–$30k/month** in ops savings (assumes $12–$20/hr).

- **Improves downstream quality**  
  Fewer input errors → fewer downstream corrections and rejections (claims, KYC, compliance), improving SLA adherence and customer experience.

- **Easy to deploy**  
  Lightweight CNN with <1MB weights; runs on CPU. Batch mode produces `submission.csv` for back-office ingestion; interactive mode supports live UI.

> TL;DR: **~99.5% accuracy** + **CPU-friendly inference** = **significant cost/time savings** for any workflow that still receives handwritten numerics.
 

