# IS373 Individual Final — Live Demo Notes

This document is a preparation guide for the individual portfolio and RAG demonstration. It is based on the current repository, the recorded Review 3 release notes, and the deployed application. It is not a claim that every item below has been retested during this final preparation.

## Hosted deliverables

- **Portfolio:** https://bryanf23.github.io/is373-FA26/ (published with GitHub Pages from `portfolio-career/`).
- **RAG application:** https://rag.bryanfselfhosted.xyz
- **Repository:** https://github.com/BryanF23/is373-FA26
- **RAG deployment:** DigitalOcean with Docker Compose and Traefik.

## 1. Portfolio: target reader and design decisions

### Target role and reader

My current target direction is **Forward Deployed Engineer (FDE)**, with **Applied AI / AI Solutions Engineer** as a related direction. The portfolio is aimed at recruiters and hiring managers looking for someone who can understand a user's problem, build or prototype a technical solution, and explain how it works.

The career research compares postings from OpenAI, Anthropic, and Palantir. The common themes recorded in the research are customer/user problem discovery, software and AI implementation, deployment, communication, and evaluation.

### Design decisions visible in the portfolio

- The updated layout prioritizes a featured live project and direct case-study navigation, followed by selected work, experience, about, tools, and contact.
- The homepage links to the hosted RAG app, its case study, source code, the Group Content System article, and a separate individual-project hub.
- The design uses responsive layouts, semantic navigation, skip links, visible keyboard focus, and a reduced-motion preference.
- The case studies connect design choices to the target reader and employer research rather than relying on visual style alone.

### Evidence and limits

The employer comparison and its stated date (November 14, 2026) are documented in `portfolio-career/README.md`. Job postings can change, so check that the links still show the relevant role before the demo.

The portfolio now has separate case-study pages for the portfolio/career research, RAG application, and Group Content System. The Group Content System article links to actual peer-review issues #4 and #5 and describes the recorded change/retest summaries. I have not located an individual-portfolio peer-review record, so that article states this gap rather than inventing feedback.

For the oral explanation, choose one real design decision and connect it to a specific employer requirement. A supported example is emphasizing projects that show building, deploying, and explaining technical solutions because those themes appear across the three FDE postings. Explain that this is the reasoning behind the portfolio's content emphasis, not proof that an employer has reviewed or approved the portfolio.

## 2. RAG application: architecture and design choices

### What the application does

The XR Lab Knowledge Assistant is intended for students, instructors, and lab staff who need to find information in XR Lab equipment and application guides. A user selects a category, asks a question, receives an answer, and can open source links returned with the answer.

### Architecture shown in the code

1. The user submits a question and category from the browser.
2. Flask receives the request at `POST /api/ask`.
3. The application creates a question embedding with OpenAI `text-embedding-3-small` (1536 dimensions).
4. PostgreSQL with the pgvector extension stores document records and chunk embeddings.
5. The SQL query compares the question vector with stored chunk vectors using the pgvector cosine-distance operator (`<=>`), sorts by distance, and returns up to five chunks.
6. The application sends the retrieved passages and question to OpenAI `gpt-4.1-mini`.
7. The prompt instructs the model to answer only from the supplied passages, cite source numbers, and say when the passages do not contain enough information.
8. Flask returns the answer and source metadata. The browser displays source titles, sections, similarity values, and links when a valid HTTP(S) source URL is available.

### Why vector search instead of a graph database

The first version mainly needs to find relevant passages in manuals and guides, even when a user's wording differs from the document wording. Vector embeddings support similarity search by meaning, which directly fits that retrieval task.

A graph database is more useful when questions depend on explicit relationships, such as which application runs on which headset, which version a procedure applies to, or how several connected facts relate. That would also require extracting, checking, and maintaining entities and relationships.

The documented decision was to start with PostgreSQL + pgvector and metadata because the first use case is document passage retrieval. A graph or hybrid approach could be reconsidered if evaluation shows that relationship-based questions are not handled well.

### Data model

- `documents`: title, source URL, filename, publisher, version label, and import timestamp.
- `chunks`: document ID, chunk index, section title, extracted text, vector embedding, embedding model, and creation timestamp.
- Each chunk references its source document through `document_id`.

### Import and storage explanation

The ingestion script reads approved TXT, Markdown, and PDF files from `data/sources/`, checks the source manifest, extracts text, splits it into paragraph-aware chunks, generates an embedding for each chunk, and inserts the document metadata and chunk records into PostgreSQL.

The script updates a document record by filename and replaces that document's existing chunks when it is re-imported. The recorded Release 3 result says a repeat import kept the knowledge base at six documents and 17 chunks.

### Source trace to demonstrate live

Use the Arkio Revit import guide as the example if it is still present in the live knowledge base:

- **Source:** Arkio Help Center — “Arkio: Importing a Revit Model and Opening It on Another Device.”
- **Recorded source URL:** https://help.arkio.is/help/articles/360003164777-revit-arkio
- **Import:** the recorded local source history says this guide was added as an approved source and split into four chunks.
- **Storage:** the ingestion code stores the text and its embedding in `chunks`, linked to the document metadata in `documents`.
- **Retrieval:** ask a question about importing/opening a Revit model in Arkio. The application embeds the question and retrieves the nearest chunks.
- **Answer and citation:** show the returned answer, then open the Arkio source link in the source card and compare the relevant guidance.

Important: the repository's source documents are not all committed as public files, and three starter-manifest entries have blank source URLs and draft labels. Confirm the exact source shown by the live app before presenting it as the source for an answer. Do not claim that every guide is an official vendor document.

## 3. Recorded release checks

The repository's Review 3 release record (December 2026) documents these results:

| Check | Recorded result |
|---|---|
| Hosted application | Successfully opened and tested |
| Database restart | Passed; all six documents and 17 chunks remained |
| Web application restart | Passed; hosted app continued working |
| Supported question | Generated an answer with retrieved sources |
| Unsupported question | Acknowledged that the exact information was not available |
| Repeat document import | Passed; counts remained at six documents and 17 chunks |
| Database port exposure | The Review 3 notes record no public database port on the hosted deployment. The committed local `docker-compose.yml` maps host port 5433 to container port 5432, so do not use that production statement to describe the local Compose file. |
| Public access | Website accessible without logging in |

Earlier local implementation notes also record questions about Meta Quest classroom preparation, Arkio Revit import, and VirtualSpeech login. Those were described as useful initial functional checks, but exact retrieved chunk IDs, similarity rankings, and claim-by-claim fact checks were not saved. Do not describe them as a formal benchmark.

### Implementation changes visible in project history

The implementation evolved beyond the original scaffold. The later application code includes:
- category filters for General Support, Meta Quest, Arkio, and VirtualSpeech;
- explicit handling when no matching chunks are found;
- an answer prompt that directs the model not to invent device compatibility or instructions and to admit when the sources are insufficient;
- source-link validation so the interface only renders HTTP(S) links;
- duplicate source-card removal in the browser.

These are documented implementation refinements. The commit history does not establish that each one was caused by a particular failed test, so do not claim a causal test → change → retest story unless you can show that exact sequence.

## 4. Known limitations to explain honestly

- The app is publicly accessible without user authentication.
- The answer quality depends on the coverage, accuracy, and freshness of the imported documents.
- Some retrieved sources may not be directly relevant to a question.
- A similarity value is a distance-derived ranking signal, not proof that the source supports every answer claim.
- The current category filter is based on document-title patterns, not a full metadata taxonomy.
- Some source-manifest entries are marked as draft starter guides and have no source URL.
- The app's prompt asks for cautious, source-grounded answers, but this is not a guarantee that every generated claim is correct.

## 5. Live demonstration sequence

1. Open the portfolio and identify the target reader and FDE direction.
2. Point to one design choice and connect it to a requirement found in the employer research.
3. Open the RAG app and describe its intended users and problem.
4. Explain why vector search fits document-based XR support questions better than starting with a graph.
5. Ask a supported Arkio/Revit question.
6. Explain the path: question embedding → pgvector retrieval → retrieved context → model answer.
7. Open the source citation and show the original Arkio Help Center page.
8. Ask an unsupported question and explain what evidence is missing and what the system should tell the user.
9. Mention the recorded release checks and limitations.

## 6. What still needs a real live check or personal evidence

- Re-run one supported question immediately before the demo and capture the exact answer and source card.
- Re-run one unsupported question and capture the exact response.
- Open the cited source and verify that it supports the answer being shown.
- If possible, save screenshots of the question, answer, and source card as demo evidence.
- Be ready to explain one actual portfolio design decision in your own words.
- Identify precisely which parts of the Forensic Science VR project were your contribution versus your teammates' contributions.
- If you received peer feedback or changed the portfolio after review, add the actual feedback and the change; otherwise say peer review is not documented.
- Confirm that the portfolio's job-posting links are still available.

## 7. Short oral explanation of the RAG design

“I chose PostgreSQL with pgvector because the main job of this app is finding useful sections in XR Lab guides. A user might ask a question using different wording from the guide, so vector embeddings let the app compare meaning instead of only matching exact words. The retrieved chunks are sent to the language model as context, and the app returns the answer with source links. A graph database could be useful later for questions that depend on relationships between devices, apps, and versions, but that is more structure than the first version needs.”

## 8. Personal contribution and AI assistance

The recorded Review 3 notes state that I built and deployed the individual RAG application, prepared and imported the knowledge-base documents, configured the database and hosting, and tested the application. They also state that I used ChatGPT for troubleshooting and guidance during development and deployment.

For the demo, I should be able to explain the code and decisions myself. I should not present AI assistance as work I completed independently, and I should be clear about which troubleshooting or drafting help I received.


## 9. Final design and evidence checklist

### Portfolio
- [ ] Open the hosted homepage and use the new **Case studies** navigation link.
- [ ] Open each article: portfolio/career, RAG app, and Group Content System.
- [ ] Click every project, source-code, evidence, and contact link.
- [ ] Use only the keyboard: Tab through navigation and actions; confirm the focus indicator is visible and links work.
- [ ] Repeat the same navigation on a phone-sized viewport; check that text, cards, and navigation do not overflow.
- [ ] Distinguish GitHub Pages deployment success from manual browser checks. A passing workflow does not prove every link or layout is correct.

### RAG application
- [ ] On the hosted app, ask one supported question and record the exact answer and source card.
- [ ] Open the citation and verify that the original source supports the answer.
- [ ] Ask one unsupported question and record the exact response; explain what evidence is missing and what the user should be told.
- [ ] Verify the selected category filter changes the search scope.
- [ ] Demonstrate persistence after a database restart and repeat import only if you can access the deployed environment or saved logs that prove it.
- [ ] Explain that the similarity number is a retrieval ranking signal, not a confidence score.

### Evidence labels
- **Recorded release check:** a result documented in the December Review 3 record.
- **CI check:** a GitHub Actions result for a specific commit; it verifies the workflow, not manual user behavior.
- **Hosted manual check:** a test you personally run in the deployed browser or server and capture with a timestamp/screenshot.
- **Not yet verified:** any behavior you have not rerun or cannot point to a saved record for.

### Local versus hosted database configuration
The committed development Compose file maps local host port 5433 to PostgreSQL container port 5432. The Review 3 record separately states that the hosted deployment did not publish the database port. Keep these environments distinct when explaining security and deployment.
