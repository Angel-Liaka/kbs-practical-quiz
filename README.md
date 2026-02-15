# 📘 Mini Rule-Based Knowledge-Based System (KBS)

## 👤 Student Information
Name: Angel Wesonga  
Registration Number: 672296  
Course: Knowledge-Based Systems  

---

## 🧠 Project Description
This project demonstrates a simple rule-based Knowledge-Based System that determines whether a student is allowed to enter campus.  
The system uses forward chaining to infer new facts from existing facts and rules, leading to a final access decision.

---

## 🧩 Facts Used
- has_id  
- is_registered_student  
- has_paid_fees  
- has_mask  

---

## 📐 Rules Used
- IF has_id THEN identity_verified  
- IF has_mask THEN health_compliant  
- IF identity_verified AND is_registered_student THEN student_verified  
- IF student_verified AND has_paid_fees THEN allowed_entry  
- IF allowed_entry AND health_compliant THEN entry_granted  

---

## 🔄 Inference & Decision Logic
The system applies forward chaining to evaluate all rules based on the given facts.  
New facts are inferred and added to the knowledge base until no more rules apply.  
If the fact **entry_granted** exists after inference, campus entry is approved.

---

## ▶️ How to Run
Open `kbs_quiz.ipynb` in VS Code  
Restart the kernel  
Run all cells from top to bottom  
Confirm outputs are visible  

---

## ⚠ Originality
I used my own fact names and added an extra health compliance rule to make the decision logic unique.