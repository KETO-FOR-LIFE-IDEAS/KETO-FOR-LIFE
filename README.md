# keto-for-life-ideas
“Public hub for idea‑validation, market research, and community‑building around the Keto For Life subscription brand.”
# Keto For Life – Idea Validation Hub  

**Public hub for idea‑validation, market research, and community‑building around the Keto For Life subscription brand.**  

---

## 🎯 Goal (Weeks 1‑2)

We want to prove that a keto‑focused subscription service has a hungry market, a price people are willing to pay, and enough early‑interest to justify building the product.

| ✅ Outcome                | Target |
|--------------------------|--------|
| **Leads collected**      | 200+ email sign‑ups via Mailchimp |
| **Price point validated**| Clear “sweet‑spot” from survey + competitor data |
| **Community interest**   | Active discussion thread with ≥ 30 comments |
| **SEO gaps identified**  | At least 5 high‑search‑volume keywords with low competition |

---

## 📂 Repository Structure  
---

## 🗣️ How to Participate  

### 1️⃣ Join the Discussion  
- Go to **Discussions → New discussion**.  
- Choose the pinned **“Idea Validation Poll”**.  
- Vote, comment, or add any thoughts about keto subscriptions, pricing, or features you’d love to see.

### 2️⃣ Fill the Survey  
We’ve built a short Google Form to capture quantitative data.  
[👉 Take the Survey now!](#) *(replace `#` with your actual Google Form link)*  

> **Tip:** After you submit, you’ll automatically be added to the Mailchimp lead list (no extra steps needed).

### 3️⃣ Contribute Code / Data  
- **Fork** the repo, add a new markdown file (e.g., `docs/competitor‑pricing.md`) or improve an existing one, then open a Pull Request.  
- If you’re comfortable with Python, run the **Firecrawl** script locally to pull fresh competitor headings/meta‑descriptions and push the results.

### 4️⃣ Spread the Word  
Share the repo link in keto‑related subreddits, Facebook groups, Discord channels, or any community you belong to. The more eyes, the richer the validation data.

---

## 📊 Data Sources We Use  

| Tool                | What It Does                                            | Free‑Tier Limits |
|---------------------|----------------------------------------------------------|------------------|
| **Google Forms / Typeform** | Survey & price‑point validation                     | Unlimited (Google) |
| **Firecrawl**       | Scrapes competitor sites for pricing tables, headings, meta‑descriptions | 1 000 pages / mo |
| **Ubersuggest**     | Keyword‑gap analysis on scraped headings                 | 3 searches / day |
| **Mailchimp**       | Email capture & newsletter list                          | Up to 2 000 contacts |
| **GitHub Pages**    | Static landing page with embedded Mailchimp form         | Free for public repos |

---

## 📈 Current Metrics (as of **{{date}}**)  

| Metric                | Value |
|-----------------------|-------|
| **Leads collected**   | 0 (just started) |
| **Survey completions**| 0 |
| **Discussion comments**| 0 |
| **SEO keywords identified**| 0 |

*These numbers will be updated weekly in the `docs/` folder.*

---

## 🤝 Contributing  

Please read **[CONTRIBUTING.md](CONTRIBUTING.md)** for guidelines on:

- Opening issues & pull requests  
- Formatting data tables  
- Running the optional Firecrawl GitHub Action  

We welcome **any** contribution: data, design mock‑ups, copy, or code.

---

## 📜 Code of Conduct  

We strive for a friendly, inclusive environment. See **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** for the full policy.

---

## 📧 Stay in the Loop  

- **Sign‑up** on the landing page (`keto‑for‑life.github.io`) to receive updates.  
- Click **Watch** on the repo to get notifications for new discussions and PRs.

---

## 🛠️ Quick Setup (if you want to run the Firecrawl script locally)

```bash
# Clone the repo
git clone https://github.com/keto-for-life/keto-for-life-ideas.git
cd keto-for-life-ideas

# (Optional) create a virtual environment
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
.\.venv\Scripts\activate    # Windows

# Install dependencies
pip install firecrawl-py tqdm

# Run the scraper (replace YOUR_API_KEY)
export FIRECRAWL_API_KEY=YOUR_API_KEY   # macOS / Linux
set FIRECRAWL_API_KEY=YOUR_API_KEY      # Windows PowerShell
python scripts/scrape_competitors.py
