# Whatsapp_chat_Analysis

🔗 **Live Demo:** https://whatsappchatanalysis-pcuxd3ysvng9cc9rx2zgl4.streamlit.app/

A WhatsApp chat analysis web application built with **Streamlit** that turns exported WhatsApp chat `.txt` files into interactive statistics, timelines, and visualizations—either for the **Overall** chat or for an individual participant.

---

## Features

- **Overview & Key Metrics**
  - Displays **Total Messages**, **Total Words**, **Total Media**, and **Total Links** shared.
  - Shows a **Most Active Member** bar chart and full percentage breakdown table when **Overall** is selected.
- **Wordcloud**
  - Generates a word cloud of the most frequently used words in the chat.
- **Emojis**
  - Ranks the most common emojis in a table alongside a percentage pie chart.
- **Timeline**
  - Switch between **Monthly** and **Daily** message volume line charts.
- **Activity Map**
  - Explore **Weekly Activity**, **Monthly Activity**, and an hourly **Activity Heatmap** (day of week vs. hour period).

---

## Tech Stack

- [Streamlit](https://streamlit.io/) — Interactive web UI
- [Pandas](https://pandas.pydata.org/) — Data processing and aggregation
- [Matplotlib](https://matplotlib.org/) & [Seaborn](https://seaborn.pydata.org/) — Charts and heatmaps
- [WordCloud](https://amueller.github.io/word_cloud/) — Word cloud generation
- [Emoji](https://pypi.org/project/emoji/) — Emoji extraction
- [URLExtract](https://pypi.org/project/urlextract/) — Link detection

---

## Project Structure

```text
Whatsapp_chat_Analysis/
├── app.py              # Main Streamlit application and tabbed UI
├── processor.py        # WhatsApp chat parser and datetime feature extractor
├── help.py             # Analytics helpers (stats, wordcloud, emojis, timelines, heatmap)
├── requirements.txt    # Python dependencies
└── README.md
```

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd Whatsapp_chat_Analysis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Streamlit app**
   ```bash
   streamlit run app.py
   ```

---

## How to Use

1. Export a WhatsApp chat (without media) as a `.txt` file.
   > **Note:** The parser expects timestamps in the 12-hour format `DD/MM/YYYY, HH:MM am/pm - ` (e.g., `25/12/2024, 10:30 pm - `).
2. Open the app and upload your `.txt` file in the sidebar (`whatsapp_analyst` → `Choose file`).
3. Select **Overall** or a specific participant from the **Show Analysis W.r.t.** dropdown.
4. Click **Show Analysis** and switch across the **Overview**, **Wordcloud**, **Emojis**, **Timeline**, and **Activity Map** tabs.
