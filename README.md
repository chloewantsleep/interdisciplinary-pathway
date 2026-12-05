# Interdisciplinary Pathway

02 Vibe Coding Project · Chloe Ni · [English 298AI: Humanities AI Lab](https://english.fas.harvard.edu/english-298ai-humanities-ai-lab)

**Live:** https://interdisciplinary-pathway.vercel.app

## Project Description

Interdisciplinary Pathway is an interface for representing intellectual formation across disciplinary boundaries. It asks how a person whose education and professional experience span several fields might make the shape of that trajectory legible, both to themselves and to others. The standard instruments of academic self-representation, the transcript and the CV, are linear and chronological. I imagine the project would draw on a longer conversation about interdisciplinarity as a practice of integration rather than accumulation. By exploring different interdisciplinary directions and generating a personal knowledge map, researchers could trace their own experiences and assemble a personal interdisciplinary database.

## Tech Stack

The site is a static HTML page built with D3.js and vibe-coded with Claude Code. Every experience is described by weights over disciplines placed on a ring. Two visual forms read those weights. A radial knowledge diagram places the experience on the ring, so its position shows where it leans. A discipline × year heat map shows how a whole profile spreads across fields and how it drifts over time.

Experience cards are generated from a Python script that collects courses from Harvard and MIT using a public course API (a WordPress JSON endpoint). Each course keeps its code, title, term, description and link. Keyword rules then tag it with disciplines (for example, “urban” or “building” signals Architecture), and the department supplies a default when nothing matches. The result is about 4,400 courses. These cards show how much it overlaps with the example profile and which discipline it would add. Kept cards collect in a Saved view: a force-directed constellation and a “leaning” matrix.

The personal knowledge graph would also work with an uploaded résumé that would be split into dated entries: degrees, courses, jobs and projects. Each entry gets weights across the disciplines, by keyword rules for now and by AI reading the full text in the future. Stacking the entries by year produces a profile: the recent lean (last three years), and the drift, meaning which direction is rising compared with earlier years. Each course card is then compared with that profile. Cosine similarity gives the overlap %, and the discipline where the card exceeds the profile most gives “brings X”, the direction the course would extend the path.

![Tech stack](docs/tech-stack.png)

## Iteration

The first version, called Leanings, was about scholars rather than courses. It pulled publication records from OpenAlex and drew each researcher to learn from their papers. OpenAlex had started to require an API key, and the anonymous quota ran out, so the deck fell back to invented sample scholars. That felt hollow. I merged my Chloeverse graph in as the “you” profile, so every card could be compared against a real path. Then I replaced the scholars with real courses: first a handful of my own Harvard and MIT courses from 2025 on, then a randomly drawn deck from about 1,000 scraped courses. Each card got a link to its course page so the data could be checked.

Most later rounds simplified the site. I removed the search bar, the API-key field and the instruction footer, and capped the deck at 50 cards, because a thousand cards is a database, not an experience. Getting the tagging right also took work: early keyword rules tagged a robotics course as architecture because it mentioned “planning”. I tightened the rules and filtered out thesis and independent-study listings.

## Interface

![01 Intro](docs/01-intro.png)

**01 Intro.** Main page

![02 Explore](docs/02-explore.png)

**02 Explore.** A course card with knowledge diagram for user to explore future interdiscipline pathways by swiping to save or discard, and see how they fit with user’s background.

![03 Analysis](docs/03-analysis.png)

**03 Analysis.** The kept courses as a constellation around discipline hubs, with a matrix analysis. Hover to see the details of the saved courses and its relation to the others.

![04 Example](docs/04-example.jpg)

**04 Example.** A knowledge graph based on uploading my transcripts and resume, with implemented filters of discipline, year, affiliation. Hover a knowledge graph node to see the details of the input experience and its relation to the other inputs.

## Reflection

The project's main strength is that it turns an abstract feeling (“I work across fields, but where do I actually stand?”) into something users can see and act on in a few seconds. The swipe makes building a profile feel playful rather than administrative. The radial diagram and heat map give every choice an immediate visual consequence, and the shared example of mine keeps the tool coherent and personal rather than generic. Vibe coding made the design loop very fast: I could judge the idea by using it, then cut what didn't serve it.

The weaknesses are mostly in the data. Discipline tags come from keyword rules, so they can be wrong: MIT's Acoustics and Sensing is tagged Art and Humanities partly because its description talks about images. Eight fixed disciplines also flatten real fields; “Design” means very different things at the GSD and at MIT. The example profile is a single person's, and real résumé entries (jobs, projects, readings) are not yet in the deck. Saved cards live only in the browser. A real version would let people add their own experiences, use better classification (for example, a language model reading full syllabi) and keep a pathway that lasts and can be shared.

---

# For developers

### Views

- **Deck**: 50 random courses. Swipe, or use ← / →; undo with ⌫. **Shuffle** draws 50 new ones.
  - *Knowledge diagram*: the 8 disciplines sit on a ring. The course's dot sits between the disciplines it touches, and the red YOU marker shows where the Example record leans now.
  - *Heat map*: the Example record's disciplines (rows) across years (columns). Red frames mark where this course would sit in that path.
- **Saved**: what you saved plus you, drawn as a Chloeverse-style force graph, with a comparison matrix.
- **Example**: the original Chloeverse knowledge graph.

### Data

- **Courses**: `data/courses.json`, about 1,000 courses from fall 2025 on. It is built by `python3 scripts/build_courses.py` from the [Harvard GSD course API](https://www.gsd.harvard.edu/courses/) and the [MIT subject listing](https://student.mit.edu/catalog/index.cgi). Courses are tagged with the 8 disciplines by keyword rules on their department, title and description (see `KW` in the script), so treat the tags as rough.
- **You (Example)** come from `chloeverse/data.js`. Each course or project is tagged with its disciplines.

### Run locally

```sh
python3 -m http.server 5173
# open http://localhost:5173
```

The site is static: one HTML file plus d3 from a CDN. There is no build step.
