# 🎬 Namava Action Dataset Crawler

This project focuses on collecting and structuring movie and series metadata from [Namava.ir](https://www.namava.ir), a Persian streaming platform, and **analyzing the Action genre content** from it.  
The analysis covers data collection, cleaning, descriptive statistics, and network analysis between **actors, genres, and titles**, visualized with **Persian-compatible graphs**.

---

## 🔗 API References

* **Category Endpoint:**
  `https://www.namava.ir/api/v1.0/category-groups/action/latest-medias?pi=1&ps=20`
  Used to fetch the list of media items (IDs and basic metadata) under the “Action” category.

* **Single Media Endpoint:**
  `https://www.namava.ir/api/v2.0/medias/{ID}/{type}`
  Used to fetch detailed information about each specific movie or series, where `{type}` is either `single-movie` or `single-series`.

---

## 🧩 Project Workflow

### 1️⃣ Data Crawling (`scrape_namava.ipynb`)

* Scrapes the list of all **Action** titles from Namava.
* Extracts and stores the following basic fields:

  * Media ID
  * Title
  * Type (movie or series)
* Implements polite request delays to prevent server overload.
* Saves the collected data to:
  **`data/namava_action.csv`**

---

### 2️⃣ Fetching Detailed Metadata (`fetch_details.ipynb`)

* Uses media IDs from `namava_action.csv` to request complete metadata for each title.
* Extracted features include:

  * Persian title
  * Year of production
  * Type (movie or series)
  * Genres
  * Cast and crew
  * Country of production
  * Age rating
  * Duration (in minutes)
  * Story/summary
  * Portrait and landscape cover URLs
* Saves all enriched records to:
  **`data/namava_details.csv`**

---

### 2️⃣ Data Cleaning (`DATA_CLEANING.ipynb`)
- Removed rows with missing or illogical years (e.g., before 1920 or after 2025).  
- Dropped rows containing `NaN` in key columns.  
- Normalized Persian letters (e.g., `ي→ی`, `ك→ک`) and stripped whitespace.  
- Converted numerical columns to the correct types.  
- Removed duplicates and non-Persian noise in text.
* Saves the cleaned data to:
  **`data/namava_action_fully_cleaned_data_FINAL.csv`**
---

### 3️⃣ Descriptive Analysis
**Histograms** show:
- IMDb rating distribution (mean ≈ 6.7)
- Rapid increase in production count after 2010, peaking between 2015–2023.

**Statistical Highlights:**
- Most titles are foreign (mainly U.S.)
- The action genre exhibits both blockbuster and regional productions.

---

### 4️⃣ Bipartite Networks

#### 🎭 Actors ↔ Titles
- The network connecting **voice actors** and **titles** shows a **localized collaboration structure** unique to Persian-dubbed content.  
- Central hubs include *Sareh Naziri*, *Saeed Sheikhzadeh*, and *Abolfazl Shah Bahrami*, who are key Iranian dubbing artists.  
- This structure represents **Iran’s dubbing ecosystem**, where a few influential voice actors connect a large number of international titles.  
- The network retains a **star-like topology**, but instead of film actors, **voice artists dominate the central nodes**.  
- Peripheral nodes correspond to occasional or supporting voice contributors.

#### 🎞 Genres ↔ Titles
- Core genres: *Action*, *Adventure*, *Thriller*, and *Drama*.  
- The label *“Dubbed by Namava”* emerges as a high-centrality tag, reflecting **platform-specific metadata** rather than a cinematic genre.  
- Two overlapping thematic clusters can be observed:
  - **Realistic cluster:** Action + Drama + Crime + Thriller  
  - **Fantasy cluster:** Action + Adventure + Sci-Fi + Animation  
- This indicates that Namava’s action titles are largely **multi-genre hybrids**, combining realism and fantasy within dubbed international productions.

---

### 5️⃣ Centrality Analysis
**Degree Centrality**
- In the actor network, a small number of **Iranian dubbing artists** account for most of the links between titles.  
- In the genre network, *Action*, *Adventure*, and *Thriller* form the structural core, highlighting the **dominance of dynamic and suspense-driven storytelling**.  
- The node *“Dubbed by Namava”* shows high centrality, underscoring the platform’s emphasis on **localization and dubbing processes**.

**Interpretation**
- Unlike global movie networks dominated by international stars, Namava’s Action network is shaped by **local voice actors and dubbing studios**.  
- The genre network reveals cross-genre storytelling trends—especially between *Action–Thriller* and *Action–Adventure*.  
- These findings depict a **localized, dubbing-driven media structure**, blending international diversity with Persian-language accessibility.

---


## 🖼️ Visual Outputs

| Visualization | File Name |
|----------------|------------|
| IMDb Rating Distribution | `hist_imdb_action.png` |
| Titles per Year | `hist_year_action.png` |
| Actor–Title Network (clean) | `bipartite_people_title_action_clean.png` |
| Actor–Title Network (classic layout) | `bipartite_people_title_action_classic.png` |
| Genre–Title Network (clean) | `bipartite_genre_title_action_clean.png` |
| Genre–Title Network (classic layout) | `bipartite_genre_title_action_classic.png` |

---

## 📁 Data Files
- `namava_action.csv` — raw scraped data for Action category content
- `namava_details.csv` — full detailed metadata for each title
- `namava_action_fully_cleaned_data_FINAL.csv` — fully cleaned and preprocessed dataset
- `top_actors_action.csv` — top actors by frequency  
- `top_genres_action.csv` — most frequent genres  
- `degree_centrality_actors.csv` — actor centrality scores  
- `degree_centrality_genres.csv` — genre centrality scores 

---

## 💡 Key Findings
- Namava’s Action dataset represents a **localized adaptation** of global action cinema.  
- The network of actors is **voice-actor-centered**, not star-centered.  
- Platform metadata such as “Dubbed by Namava” plays a major role in network connectivity.  
- The genre ecosystem is **hybrid**, balancing realism (Action–Drama–Thriller) and imagination (Action–Adventure–Sci-Fi).  
- The project highlights how **glocalization**—the blend of global content and local culture—defines Namava’s catalog.

---

## 🧰 Technologies Used
- **Python 3.10+**
- `requests`, `BeautifulSoup`
- `pandas`, `numpy`
- `networkx`, `matplotlib`
- `arabic_reshaper`, `python-bidi` (for Persian font rendering)
- Font: `Vazirmatn`

---

## 📁 Project Structure

- **`codes/`** — Python scripts and Jupyter Notebooks for data scraping, cleaning, and analysis  
- **`data/`** — CSV datasets including raw, cleaned, and processed data  
- **`plots/`** — Generated visualizations and network graphs  
- **`results/`** — Written reports and summaries in English & Persian  
- **`README.md`** — Project documentation
---

## 🧑‍💻 Authors
**Aylin Nakhostin**, **Romina Rahimi**, **MohammadAli LotfiKooshali** 

📅 *November 2025*

---

## 🏁 Summary
This project demonstrates a full pipeline combining **data scraping, cleaning, and network analysis** of Namava’s Persian-dubbed Action catalog.  
The findings reveal that Namava’s ecosystem is **not driven by global stars but by Iranian dubbing professionals**.  
The genre networks illustrate how **multi-genre storytelling** and **local dubbing adaptation** shape the structure of Action cinema on Persian streaming platforms.
