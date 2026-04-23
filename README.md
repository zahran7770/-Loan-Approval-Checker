# Loan-Approval-Checker
An interactive web application that evaluates loan eligibility based on financial and employment data.
 ![Alt text](1.PNG)
# 🚀 Features
Input monthly salary, credit score, and employment status
Instant loan decision:
✅ Approved
❌ Rejected
⚠️ Needs Manual Review
Visual “Approval Confidence” gauge using Plotly
Clean UI with custom CSS styling
# 🧠 Decision Logic
Self-employed applicants → Manual review
High salary + strong credit → Approved
Low salary or poor credit → Rejected
Others → Manual review
# 🛠️ Tech Stack
Python
Streamlit
Plotly
# ▶️ How to Run
pip install streamlit plotly
streamlit run app.py
# 📸 Screenshot
 ![Alt text](2.PNG)

(Add a screenshot here — this massively improves your repo)

# 📌 Future Improvements
Add machine learning model for prediction
Connect to real database
Deploy to cloud (Streamlit Cloud / AWS)
