# System Concept — Show Me That You Can Solve It

## Addressing Audience Needs and Market Gaps
**Wobbly Soapbox** solves the clutter and fragmented promise-tracking identified in *Initial Situation* by structuring every entry around **a specific politician, a verbatim claim or promise, a clear status rating, and verifiable primary sources**. Storing all content as structured Markdown keeps pages fast, distraction-free, and focused on immediate accountability before an election.

## Planned Pages and Navigation

### 1. Politician & Claim Overview Page
* **Purpose:** Acts as the main entry point where visitors browse recent fact-checks, filter claims by politician, policy topic, or status (*Kept*, *Broken*, *In Progress*, *Misleading*), and scan overall promise-keeping records at a glance.
* **Content:** A clean header with primary navigation (`Claims`, `Politicians`, `Methodology`), interactive filter controls, and scannable claim cards showing the politician's name, date, short verbatim quote, status badge, and a link to the full check.
* **Navigation:** Clicking any claim card opens its **Fact-Check & Promise Detail Page**; selecting a politician tag filters the overview list to display that official's track record.

![Sketch of the politician and claim overview page](./img/claim-overview-sketch.jpg)

### 2. Fact-Check & Promise Detail Page
* **Purpose:** Delivers full transparency for a single claim or campaign promise so visitors can verify the rating directly against primary evidence.
* **Content:** Displays the verbatim quote, date and context of the statement, prominent verdict badge, a concise summary box, a chronological timeline of parliamentary votes or policy actions since the statement was made, and a numbered list of primary sources (parliamentary transcripts, official statistics, legal texts).
* **Navigation:** Provides a breadcrumb link back to the **Politician & Claim Overview Page** as well as links to related claims by the same politician or within the same policy area.

![Sketch of the individual fact-check and promise detail page](./img/fact-check-detail-sketch.jpg)

## Typical Visitor Journey
1. A visitor lands on the **Politician & Claim Overview Page** after hearing a candidate make a promise about public transit funding during a debate.
2. The visitor uses the **Politician** or **Topic** filter to narrow the feed to relevant statements.
3. The visitor scans the resulting claim cards, spots the matching statement marked with a *"Misleading"* status badge, and clicks the card to open the **Fact-Check & Promise Detail Page**.
4. On the detail page, the visitor reads the concise verdict summary, reviews the chronological timeline comparing the speech against the actual budget vote, and follows the numbered link to inspect the official parliamentary record.
5. After verifying the evidence, the visitor uses the breadcrumb link to return to the **Overview Page** and inspect another candidate's record.

## Expected Technologies and Open Learning Needs
* **Planned Stack:** Content stored in **Markdown** files with structured frontmatter, rendered into static **HTML5** and styled with responsive **CSS3** (plus lightweight **JavaScript** for client-side filtering by politician, topic, or status), hosted via **GitHub / GitHub Pages**.
* **Still to Learn or Decide:**
  * Deciding whether to convert Markdown entries into HTML pages using a static site generator (such as Eleventy or Astro) or a lightweight custom build script.
  * Implementing clean, accessible client-side filtering and tag navigation without relying on a server-side database.
