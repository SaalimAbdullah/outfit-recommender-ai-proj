# Outfit Recommendation System

An AI-based outfit recommender that suggests complete outfits based on **weather**, **event type**, and a **user-selected wardrobe**, using constraint reasoning, heuristic search, and fuzzy logic.

---

## Group Members
- **Syed Ghayur Hussain** — ID: 231570  
- **Saalim Abdullah Muhammad** — ID: 231585   

---

## Project Overview
Choosing an outfit involves multiple constraints (weather, occasion, compatibility) and subjective preferences. As wardrobe size grows, the number of possible combinations increases rapidly.

This project models outfit selection as a **Constraint Satisfaction Problem (CSP)** and applies **Beam Search** to efficiently explore the solution space. A **Fuzzy Logic System** is used to rank outfits in a human-like manner by handling imprecise concepts such as “casual,” “warm enough,” and “color harmony.”

---

## Key Features
- Weather-aware and event-aware recommendations
- User-controlled wardrobe selection
- Efficient outfit generation using beam search
- Human-like outfit ranking using fuzzy logic
- Performance evaluation (execution time & solution quality)

---

## AI Techniques Used

### 1. Constraint Satisfaction Problem (CSP)
- Clothing categories are treated as variables.
- Available clothing items form the domain.
- Hard constraints ensure:
  - All mandatory categories (top, bottom, shoes) are selected.
  - Items are suitable for the chosen weather.
  - Optional categories (e.g., outerwear) may be skipped.

**Why CSP?**  
Ensures all generated outfits are valid and wearable before evaluation.

---

### 2. Beam Search (Heuristic Search)
- Outfits are built incrementally category-by-category.
- At each step, only the top-k partial outfits are retained.
- Poor candidates are pruned early.

**Why Beam Search?**  
Reduces combinational explosion while maintaining high-quality recommendations.

---

### 3. Fuzzy Logic System
- Discrete attributes (warmth, style, formality, color harmony) are fuzzified into values between 0 and 1.
- Fuzzy operators combine these values.
- Results are defuzzified into a final suitability score.

**Why Fuzzy Logic?**  
Fashion decisions are subjective and imprecise. Fuzzy logic models gradual preferences rather than strict rules.

---

## Evaluation Metrics
- **Execution Time:** Time taken to generate and rank outfits.
- **Solution Quality:** Best outfit score and average score of top-k results.

Performance is analyzed across different weather and event scenarios using tables and graphs.

---

## Setup & Run Instructions

### Prerequisites
- Node.js (v16+)
- npm or yarn

### Installation And Running
```bash
git clone https://github.com/your-username/outfit-recommender.git
cd outfit-recommender
npm install
npm run


