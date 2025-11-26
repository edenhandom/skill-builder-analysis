# skill-builder-analysis
# Skill Builder Analysis

This project explores student learning data from the ASSISTments Skill Builder dataset. The goal is to predict whether students will answer the next problem correctly and suggest personalized next-step skills to help them learn effectively.

---

## Project Overview

- **Mastery Prediction**: Uses features like time-on-task, hint usage, and skill difficulty to predict if a student will answer the next problem correctly.  
- **Next-Step Recommendations**: Combines skill transition patterns and predicted mastery to suggest the top 3 skills a student should work on next.  
- **Visualizations**: Includes charts for skill difficulty, student learning curves, transition patterns, and recommended skills.

---

## Files in this Repository

- `skill_builder_analysis.ipynb` – Main notebook with the code and analysis  
- `skill_builder_data.csv` – Sample dataset (optional)  
- `models/` – Folder for saved model files (if any)  
- `README.md` – This file

---

## How to Use

1. Open the notebook in **Google Colab**.  
2. Upload the dataset if needed.  
3. Run the notebook to:
   - Train the mastery model
   - Generate next-step skill recommendations
   - Produce visualizations of learning patterns

---

## What’s Included

- Mastery prediction using a Random Forest classifier  
- Sequence-based skill transition analysis  
- Top-3 recommended skills per student  
- Plots for skill difficulty, learning curves, and recommendations

---

## Next Steps

- Add categorical features like tutor mode or answer type  
- Try sequence-aware models (RNNs) for predicting mastery  
- Build an interactive dashboard for exploring student learning
- Integrate Gen AI to provide recommendations and see how they compare with traditional ML methods.
