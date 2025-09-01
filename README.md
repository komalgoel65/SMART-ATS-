# 📄 Smart ATS – AI-Powered Resume Screening Tool
Smart ATS is an AI-driven Application Tracking System built with **Streamlit** and **Google Gemini API**. It evaluates resumes against job descriptions, highlights missing keywords, and provides a match score with actionable insights for job seekers.  

## ✨ Features  
- 📂 **Upload Resume (PDF)** – Extracts text from resumes using PyPDF2  
- 📝 **Paste Job Description** – Enter the JD you want to match against  
- 🤖 **AI Evaluation** – Uses Google Gemini (Generative AI) for ATS-style analysis  
- 📊 **Detailed Feedback** – Provides:  
  - JD Match Percentage  
  - Missing Keywords  
  - Profile Summary & Suggestions  
- ⚡ **Streamlit UI** – Simple, interactive web app interface
- 
## 🛠️ Tech Stack  
- **Python** (Streamlit, PyPDF2, dotenv)  
- **Google Generative AI (Gemini API)**  
- **Streamlit** for front-end  
- **dotenv** for API key management
- 
## 🚀 How It Works  
1. Upload your resume (PDF)  
2. Paste the job description  
3. Click **Submit**  
4. Get instant feedback:  
   - ✅ JD Match Percentage  
   - ✅ Missing Keywords  
   - ✅ Profile Summary & Suggestions  

## 📸 Screenshot
<img width="650" height="428" alt="smart1" src="https://github.com/user-attachments/assets/997f5c43-aafa-4db7-9da4-2fe533e31412" />
<img width="634" height="433" alt="smart2" src="https://github.com/user-attachments/assets/d7456eec-705d-4640-af88-6cabaad61977" />

**Install dependencies** - pip install -r requirements.txt
-- Create a .env file in the root directory and add your Google API key: GOOGLE_API_KEY=your_api_key_here
-- Run the app - streamlit run app.py




 



## ⚙️ Installation  

### 1. Clone the repository  
```bash
git clone https://github.com/your-username/smart-ats.git
cd smart-ats
