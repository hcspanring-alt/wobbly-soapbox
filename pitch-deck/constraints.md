# Constraints — Tell Me Your Limitations

## Organisational, Legal, and Content Constraints
* **Copyright and Right of Quotation (*Zitatrecht*):**
  * **Evidence:** Under the Austrian Copyright Act ([Urheberrechtsgesetz § 42f — RIS](https://www.ris.bka.gv.at/GeltendeFassung.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001848)), quoting published speeches, interviews, or public statements is permitted for explanatory, scientific, or journalistic commentary when the source is clearly cited and the quote remains proportionate to the analysis. Reproducing full news articles or paywalled text without permission is not allowed.
  * **Consequence:** **Wobbly Soapbox** will store short verbatim quotes of public political statements alongside original fact-checking notes and direct links to primary sources rather than copying full articles from third-party media.
* **Media and Portrait Licensing:**
  * **Evidence:** Press photos of politicians are typically protected by copyright or agency licensing terms. Reusing images safely requires verified open licenses (such as Creative Commons images via [Wikimedia Commons](https://commons.wikimedia.org/) with required attribution) or official material explicitly cleared for reuse.
  * **Consequence:** The site will use verified Creative Commons portraits with clear attribution or simple typographic/monogram placeholders when no cleared image is available.
* **Media Law, Defamation, and Right of Reply:**
  * **Evidence:** Under the Austrian Media Act ([Mediengesetz — RIS](https://www.ris.bka.gv.at/GeltendeFassung.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10000719)) and Criminal Code (§ 111 StGB), statements asserting dishonesty or misconduct require factual proof and careful journalistic verification to avoid defamation claims or requests for correction/reply.
  * **Consequence:** Every rating will focus on *verifiable factual claims or documented votes/actions* rather than personal attacks, and every check will link directly to primary records.
* **Data Protection (*GDPR / DSGVO*):**
  * **Evidence:** Under the EU General Data Protection Regulation ([EUR-Lex GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj)) and Austrian data protection rules ([Datenschutzgesetz — RIS](https://www.ris.bka.gv.at/GeltendeFassung.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001597)), processing personal data must respect data minimization and lawful grounds, with specific considerations for public-interest reporting on public figures.
  * **Consequence:** Entries will stay strictly focused on *public statements, political platforms, and official actions* of elected officials and candidates—never private addresses, family details, or non-public personal data.
* **Unresolved Questions:**
  * Whether publishing a public student project on GitHub Pages requires a full *Impressum* under Austrian media/e-commerce rules if opened beyond classroom review.
  * What exact workflow should be used if a politician or party submits a formal correction request regarding a published fact-check.

## Time, Knowledge, and Technical Limits
* **Available Time and Deadlines:** Limited to weekly HTBLA-Leonding coursework slots across Season 1 alongside other programming, database, and networking tasks; thorough primary-source checking takes considerable time per entry.
* **Knowledge Limits:** Building practical skills in static web development, Markdown workflows, and client-side filtering; no prior experience with automated parliamentary scraping or large-scale editorial pipelines.
* **Technical and Content Access Limits:**
  * Static hosting via GitHub Pages provides no backend database or server-side user accounts.
  * Some historical broadcasts or news archives sit behind paywalls, making free public records (such as [Parlament Österreich](https://www.parlament.gv.at/) and [Statistik Austria](https://www.statistik.at/)) essential primary sources.

## Scope Decisions

### First-Version Essentials
* **A focused set of Markdown claim entries (5–8 examples):** Realistic within Season 1 coursework time while demonstrating genuine verification against primary sources.
* **Overview page and Fact-Check detail pages:** Delivers the core voter workflow—browsing, filtering, and checking evidence—without needing a complex backend.
* **Primary-source links and cleared/monogram visuals:** Keeps costs at zero and respects *UrhG*, *Mediengesetz*, and *GDPR* boundaries from day one.
* **Lightweight client-side filtering:** Allows visitors to filter claims by politician, topic, or status on a static site.

### Deferred Features
* **Automated scraping of parliamentary transcripts or social media:** Deferred due to current technical knowledge limits and the need for careful manual source verification.
* **User accounts, comments, or community-submitted claims:** Deferred because static hosting lacks a backend and unmoderated submissions increase defamation and *GDPR* risks.
* **Integration with paywalled press archives:** Deferred due to licensing restrictions and limited access to paid media databases.
