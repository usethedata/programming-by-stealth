# PBS SQL Intro — Working Outline (Instalments Alpha & Beta)

_Working document for Allison, Bart and me. Not published: it lives outside `docs/`. Greek-letter placeholders stand in for the real instalment numbers._

## Episode objective

Define key concepts needed to use SQL, as a preface to Bart's work to teach SQL over multiple Programming By Stealth episodes.  The result is that listeners will have a general understanding of these concepts and why they are important for using SQL (particularly for designing databases, but also for understanding them enough to write select and update statements).

## Assumptions

1. **Instalment count and numbers.** I think this is going to be two episodes (based on my work so far), and I'm using alpha and beta as placeholders for episode numbers.
1. **Hand-off to Bart.** I'm assuming we want to use the same example, at least for the start of what Bart does.  His work might add other examples, as has been a common pattern, as a way of teaching subjects from different angles.   If so, the physical model in Beta should be something he's happy to build on.
1. **Instalment breakdown.** Each installment should be in ~45–60 minutes.  As currently structured, Alpha covers why databases plus the three design layers. Beta covers keys, dependencies, anomalies, normal forms (1NF through BCNF) and when to break the rules. Either may split further, but it feels like I need (at least) two episodes to set things up.
1. **I lead and Allison co-hosts.** Allison plays her usual role of asking the questions that I didn't think to answer and and ensuring explanations are accessible to the broadest practical audience.
1. **Audience knowledge:** People at least generally familiar with the PBS concepts so far: JavaScript, JSON, YAML, CSV, Bash, Git, jq, Mermaid (PBS 140–141), and Jekyll data files and collections (PBS 189–190). No prior database knowledge assumed.
1. **Relational databases only.** NoSQL gets a passing mention as "a different trade-off".
1. **SQLite is the target DBMS** for any physical-layer specifics (its type affinities, `INTEGER PRIMARY KEY`, foreign keys being off by default, etc.), because Bart's SQL instalments will use it.
1. **We don't teach SQL.** That comes in what Bart does.  I will have an example or two, such as a `CREATE TABLE` shown as an incantation, with the note that the explanations will be in later sessions.
1. **Diagrams in Mermaid using the [crows foot convention](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model#Crow's_foot_notation)** See [Mermaid erDiagram](https://mermaid.ai/open-source/syntax/entityRelationshipDiagram.html).
1. **Terminology:** we lead with everyday terms (table, row, column) and provide the formal ones (relation, tuple, attribute) once, as synonyms.  I'm also covering the levels of design (conceptual, logical, and physical) and how one goes about building logical from conceptual and physical from logical.
1. **Irish/British spelling** throughout, to match the series.
1. **Beyond BCNF.** I will cover 1st normal form, 2nd normal form, 3rd normal form, and Boyce-Codd Normal Form (BCNF).  I will mention that there are forms beyond what we cover, with a "they exist, you'll rarely need them" mention.  A sentence or two on this.  I'll cover why one might stop without going all the way to BCNF.
1. **Instalment ZIP.** I'll include the sample data in some forms (a flat CSV, the normalised CSVs, perhaps a ready-made SQLite file) as an installment zip, so that Allison and the listeners have the chance to look at and play with the data, with the goal of supporting different learning styles (audio, visual, tactile).
1. **I need to provide a creator file for me.** 
1. **We're not adding me as a committer to the master PBS repo.** That could simplify some things, but it's not necessary.  That's part of why I've created the /drafts folder in my copy of the repo, for iterating on documents like this that won't make it into the final product.  It will exist just in the feature branch, and I'll delete it before I do my merge into `master` and send the PR to the master repo.

## Current Open Questions

1. **Mini-series name.** Working name is `SQL`. Do Bart and Allison prefer something else (e.g. "Databases", "Relational Databases & SQL")? 
1. **Bart's blessing for the example data.**  I have two ideas so far.  My preference is the first (the data that underlies the Let's Talk podcast site), but I can work with the second (the Nobel Prize data).  It's possible I might use both, as there are some differences in the concepts that best align with those data sources.  Both are familiar to PBS listeners.
    - *Let's Talk data.* There are some interesting inconsistencies and warts in this data (see below), but I don't want Bart to feel like I'm picking on him.  And, I think I can send him a PR that will fix several of these, but I haven't dug into that much.  
    - *Nobel Prize data.* There are some interesting decisions about keys, as well as it also has some inconsistencies and warts.  
1. **How much XML?** If I use the Let's Talk data, the RSS feeds are XML, which PBS has barely covered. Proposal: show a short annotated snippet next to the equivalent JSON/YAML, and say XML is "just another way to write nested records". No XML lesson. 

## Deferred Questions
1. **Order of logical design vs normalisation.** Proposal: Alpha does a *first-draft* logical model, and Beta lets normalisation refine it, showing that normalisation is how you check a logical design. The alternative is to save the logical model for Beta and derive it entirely through normalisation.   Muy plan is to do the draft based on my proposal, provide a bit of information about how the other way would be structured, and we can decide which path is likely the more effective presentation for the most people.
1. **BCNF example.** The best natural example found so far is the "slug *and* podcast + episode number" one (see Beta §6). That's potentially a weak example.  My plan is to go ahead with this, and then decide if the example needs to add something that's not in Bart's site today as a better way to present this.  
1. **Mermaid rendering.** It looks like the Bartificer Jekyll theme doesn't render Mermaid today. However, I plan to generate the diagrams in Mermaid (with back-linkage to the episode about it).  The open question is whether I'll wind up converting these diagrams to an image or we add Mermaid support to the Jekyll theme, or I'm mistaken about the support. Writing in Mermaid keeps all options open.
1. **Three-schema architecture.** I'm thinking about whether to mention the ANSI/SPARC external/conceptual/internal *schema* levels? They're a different "three levels" from conceptual/logical/physical *design*, and readers who search will hit them. A sidebar would head off confusion, but it adds length.  My plan is to proceed without that, then provide some info about what that would be and we can decide if that helps or just adds complexity.
1. **View vs materialised view.** β7 introduces views as a denormalised *presentation* of normalised data, with no stored copy. Should I also distinguish a *materialised view*, which stores the query results and must be refreshed? It's an important nuance: a materialised view *is* a real denormalisation, and the Jekyll pages and RSS feed behave like one. But SQLite doesn't support materialised views, so it may be a distraction this early. My plan is to keep it to a sentence in β7, and we can decide whether to expand it, drop it, or leave it for Bart.

---

## Candidate Example Data Sets

Two candidates. **Let's Talk is the primary example** for Alpha and Beta as currently outlined. The Nobel Prize data is the fallback if Bart would rather not use his site's data. It's also a possible *secondary* example in a few places where it makes a point more clearly. Those places are flagged in the instalment outlines below with **🏅 Nobel alternative** notes.

### At a Glance

| | Let's Talk Podcasts | Nobel Prizes |
|---|---|---|
| **Source** | `bartificer/lets-talk-feeds` (XML) + `bartificer/www.lets-talk.ie` (YAML front matter) | `NobelPrizes.json` (Nobel Prize API v1 snapshot, 1901–2023), already in the PBS repo under `instalmentResources/pbs162`–`pbs164` |
| **Format** | RSS/iTunes XML + Jekyll YAML front matter + `_config.yml` | One JSON file |
| **Familiarity to listeners** | The Jekyll mini-series (PBS 175–190); Bart's own podcasts | The jq mini-series (PBS 155–167); listeners have queried it |
| **Size** | 2 podcasts, ~317 episodes, ~35 contributors, ~13 platforms | 670 prizes, 992 laureates, 6 categories |
| **Entities** | Podcast, Episode, Contributor, Platform (plus Link/affiliation) | Prize, Laureate, Category (and implicitly Year) |
| **One-to-many** | Podcast → Episode | Category → Prize |
| **Many-to-many** | Episode ↔ Contributor | Prize ↔ Laureate |
| **Relationship attributes** | role (host/guest) | `share`, `motivation` |
| **Natural lookup table (3NF)** | ✅ Social media platforms | ⚠️ Only Category, which has no attributes beyond its name |
| **Natural BCNF example** | ⚠️ Slug + (podcast, episode number), workable but contrived | ❌ None found |
| **Permission needed** | Bart's blessing (it's his site, and we point out warts) | None (public data, already in the PBS repo) |
| **Stability** | In flux: Bart is actively cleaning it up | Frozen snapshot |

---

## Example 1 (Primary): Let's Talk Podcasts

### What the real data looks like

| Source | Format | What's in it |
|---|---|---|
| `lets-talk-feeds/lta.xml`, `ltp.xml` | RSS 2.0 + iTunes XML | One `<channel>` per show; one `<item>` per episode with title, link, `pubDate`, `<enclosure>` (MP3 URL + byte length), GUID, `itunes:duration` (seconds), `itunes:season`, `itunes:episode`, `itunes:episodeType`. Guests are only named in free-text descriptions. |
| `www.lets-talk.ie/docs/_podcasts/*.md` | YAML front matter | 2 shows (`lta`, `ltp`): title, slug, subscription links, graphics, keywords |
| `www.lets-talk.ie/docs/_lta`, `_ltp` | YAML front matter + HTML/Markdown | ~317 episodes: `slug` (e.g. `lta10`), `title`, `date`, `mp3_url`, `blurb`, `host`, optional `guests: [slug, …]`, `warnings` |
| `www.lets-talk.ie/docs/_contributors` | YAML front matter + bio | ~35 people: `first_name`, `surname`, `slug`, `sort_name`, `links: [{url, title, role}]`, `social_media_profiles: [{platform, handle}]` |
| `www.lets-talk.ie/docs/_config.yml` | YAML | `socialmedia_platforms`: per-platform `title`, `icon`, `profile_url_prefix`, `handle_prefix` |
| `www.lets-talk.ie/migration/` | Node scripts | Bart's scripts that **joined** the RSS feed and the WordPress export by extracting an episode slug from titles with a regular expression |

### Pros

- **It's familiar.** Listeners know these shows, the Jekyll site was just built in the Jekyll mini-series, and the domain (podcasts, episodes, hosts, guests) is a natural fit for PBS.
- **It has every relationship type we need:**
  - one-to-many: podcast → episodes
  - many-to-many: episodes ↔ contributors (guests)
  - a relationship with its own attribute: a contributor's *role* on an episode (host or guest)
  - lookup / reference data: social-media platforms
- **It has natural and surrogate key candidates:** slugs, GUIDs, MP3 URLs, and (podcast, episode number).
- **It has real repeating groups**, ready-made for 1NF: `guests` lists, `links` lists, `social_media_profiles` lists, and guest names buried in prose.
- **It has real integrity bugs that a database would have prevented:**
  - a contributor profile uses the platform `mastadon` (typo)
  - profiles use `facebook` and `linkedin`, which aren't defined in `socialmedia_platforms`, so they have no icon or URL prefix
  - ~200 episodes are flagged `unchecked_guests` because guest data was never captured in a structured way
- **It has a great "why databases?" story.** Bart had to write regex-based Node scripts to join two data sources on a key that was never stored explicitly.
- **It has a great "when to break the rules" story.** The RSS feed and the static site are *deliberately* denormalised outputs generated from structured data.
- **It has a natural 3NF example.** The `socialmedia_platforms` block in `_config.yml` is already the lookup table you'd create to fix a transitive dependency.

### Cons

- **Needs Bart's blessing**, and I need to avoid it feeling like I'm picking on his data.
- **The data is in flux.** Bart is actively cleaning it up, and I might send him a PR that fixes some warts before the sessions air. Quote examples as "at the time of writing" and pin them to a specific commit.
- **XML.** The feeds are XML, which PBS has barely covered. It's manageable with a short side-by-side snippet (see Current Open Questions).
- **The data is spread across two repos and several formats.** Building the "one big spreadsheet" means assembling it ourselves, and it's more set-up work for listeners who want to follow along with the raw sources.
- **Episode "numbers" aren't always numbers** (`lta23a`, `LTP100a`). That's a good wrinkle for the keys discussion, but it complicates the clean (podcast, episode number) composite key.
- **The BCNF example is somewhat contrived.** It relies on someone redundantly storing the slug.

---

## Example 2 (Alternative / Secondary): Nobel Prizes

### What the real data looks like

One JSON file, `{"prizes": [ … ]}`. Each prize is `{year, category, laureates: [ … ], overallMotivation?}`, and each laureate inside a prize is `{id, firstname, surname?, motivation, share}`.

```json
{"year": "1903", "category": "physics", "laureates": [
  {"id": "4", "firstname": "Henri",  "surname": "Becquerel", "motivation": "\"in recognition of … his discovery of spontaneous radioactivity\"", "share": "2"},
  {"id": "5", "firstname": "Pierre", "surname": "Curie", "motivation": "\"in recognition of … their joint researches on the radiation phenomena …\"", "share": "4"},
  {"id": "6", "firstname": "Marie",  "surname": "Curie", "motivation": "\"in recognition of … their joint researches on the radiation phenomena …\"", "share": "4"}
]}
```

### Pros

- **No permission needed.** It's public data, it's already in the PBS repo, and it's a frozen snapshot, so nothing will change under us before recording.
- **Strong continuity with the jq mini-series.** Listeners have queried this exact file, so we can ask why some of those jq queries were awkward. The answer is the shape of the data, and that's what this mini-series fixes.
- **A clean composite key.** A prize is identified by (year, category). Unlike Let's Talk episode numbers, there are no letter suffixes to complicate it.
- **The source supplies a surrogate key.** Laureate `id` is a meaningless number assigned by the Nobel Foundation. It's a real-world example of *why* surrogate keys exist.
- **A many-to-many relationship with rich attributes.** Both `share` and `motivation` belong to *this laureate winning this prize*, which is the textbook case for attributes on a junction table.
- **Vivid update anomalies.** Seven laureates won more than once, and their details are stored again with each prize:
  - Marie Curie: 1903 physics and 1911 chemistry
  - Linus Pauling: 1954 chemistry and 1962 peace
  - John Bardeen: 1956 and 1972 physics
  - Frederick Sanger: 1958 and 1980 chemistry
  - Barry Sharpless: 2001 and 2022 chemistry
  - International Committee of the Red Cross: 1917, 1944 and 1963 peace
  - UNHCR: 1954 and 1981 peace
- **"A name isn't a key."** Pierre and Marie Curie share a surname, and won the same prize.
- **Good `NULL` and optionality material:**
  - 32 laureates have no `surname` key at all. Most are organisations (Red Cross, UN, EU), but two are people whose names don't fit a first-name/surname model: **Aung San Suu Kyi** and **Le Duc Tho**.
  - 49 prizes have no laureates. "Not awarded" is recorded as a prize with an `overallMotivation` and no laureates.
  - 9 prizes have *both* laureates and an `overallMotivation`.
- **Data types stored as strings.** `year` is `"1903"`, and `share` is `"4"`, which actually means ¼. That's useful for the physical layer's data-type discussion.
- **Display values stored as data.** Every `motivation` includes literal quotation marks (`"\"for …\""`). This links directly to Tidbit 1, "Display Values are not Data!"
- **Domain-knowledge moment for the conceptual model.** "economics" isn't technically a Nobel Prize (it's the Sveriges Riksbank Prize in Economic Sciences in Memory of Alfred Nobel). Do we model it as a Prize? That's a question for the domain expert, not the database designer.
- **"People vs organisations"** invites a short discussion of generalisation/subtypes (a Laureate is a Person *or* an Organisation), which Let's Talk doesn't have.

### Cons

- **A smaller domain.** There are essentially three entities (Prize, Laureate, Category), so there's less variety to work with across a two-instalment arc.
- **No natural lookup table for 3NF.** Category has no attributes beyond its name. We'd have to bring in data that isn't in this file, such as laureate affiliations (institution → city → country) from the fuller Nobel API.
- **No natural BCNF example found.**
- **No ready-made denormalisation story.** There's nothing like Let's Talk's RSS feed and generated site.
- **Less personal to PBS** than Bart's own podcasts, and less of an "insider" feel.
- **The repeated `motivation` text is a trap.** Co-laureates often have identical text (Pierre and Marie Curie), but Becquerel's differs for the same prize. So `motivation` really does belong to (prize, laureate). This is a *pro* for teaching, but it needs careful handling, or listeners will conclude that identical values always mean redundancy.

---

## Instalment Alpha — Thinking About Data: From Ideas to Tables

_Target: ~45–60 min._ Working title alternatives: "Why Databases?", "Designing Data in Layers".

### α1. Introduction (~3 min)

- Welcome. I introduce myself and my background with data, and explain why I'm leading these first instalments.
- What this mini-series is: Allison and I lay the conceptual foundations, then Allison and Bart take over for SQL with SQLite.
- What we'll cover in Alpha and in Beta.

### α2. We've Been Doing Data All Along (~7 min)

- A recap of the data formats PBS has used: JSON, YAML, CSV, and Jekyll `_data` files and collections. Quote PBS 190: the config file "is simply not intended to be used as a database".
- Show one Let's Talk episode three ways: an RSS `<item>` (XML), its Jekyll front matter (YAML), and a JSON object. They're the same record in different syntaxes. This is the short XML intro.
- **The pain points**, each illustrated from Let's Talk:
  - *Duplication:* host details repeated in every episode.
  - *Inconsistency:* `mastadon` vs `mastodon`.
  - *No enforced structure:* `facebook` has no platform definition.
  - *Joining is manual:* Bart's migration scripts matched records by regex.
  - *Querying is ad-hoc:* jq works for one file but is awkward across files.
  - *Concurrency/scale:* mention only.
- **🏅 Nobel alternative:** for the "querying is ad-hoc" point, revisit one of the jq queries from PBS 157–167, such as "every laureate who won more than once". Listeners already wrote these, and the awkwardness was a symptom of the data's nested shape. This calls back to the audience's own experience better than a hypothetical Let's Talk query.
- So what's a database? An organised, *managed* collection of data. A DBMS enforces structure and rules and answers questions. A relational database organises everything into tables. SQLite is a DBMS that lives in a single file.

### α3. A Quick Tour of the Relational Model (~6 min)

- Tables, rows and columns, with the formal names relation, tuple and attribute given once.
- Every row must be uniquely identifiable. This previews keys, which get full treatment in Beta.
- Relationships between tables use shared values, not nesting. This is the big mental shift from JSON/YAML, where things nest.
- Short aside: the "relational" in relational database comes from the mathematical *relation* (the table), not from "relationships". This is a common misconception.

### α4. Three Layers of Design (~8 min)

- **Conceptual:** *what* things exist and how they relate. It's the starting point for building the logical model, and is useful for talking with people who don't have a strong database background. No tables or types.
- **Logical:** the structure in relational terms (tables, columns, keys, relationships), independent of any particular DBMS.
- **Physical:** how a specific DBMS (SQLite) actually stores it: data types, indexes, constraints, files.
- Analogy: building a house. The conversation with the client and rough sketch is conceptual, the architect's plans are logical, and the builder's spec with specific materials is physical. Allison may have a better analogy from engineering or from other Nosillacast episodes.
- Why layers matter: separating concerns, changing one layer without redoing the others, and catching design errors early when they're cheap to fix.
- _(Optional sidebar, see the Three-schema architecture item in Deferred Questions: the ANSI/SPARC three-schema architecture is a different "three levels".)_

### α5. The Conceptual Model for Let's Talk (~12 min)

- **Entities:** Podcast, Episode, Contributor, Social Media Platform.
- **Attributes** of each, in plain words.
- **Relationships and cardinality:** a podcast *has* many episodes; an episode *features* one to many contributors and a contributor *appears on* one to many episodes; a contributor *has a profile on* zero to many platforms.
- The role in "a contributor *appears on* an episode *as* host or guest" belongs to the relationship, not to either entity. This sets up junction tables for a many to many relation.
- Optionality: an episode may have zero guests (solo shows such as LTP 158), but must have a host.
- Introduce Mermaid `erDiagram` and crow's-foot notation, which listeners know from PBS 140–141.
- **🏅 Nobel alternative (as a short aside):** Nobel raises two conceptual-modelling questions that Let's Talk doesn't, and that people with a strong engineering or science background will find familiar:
  - *Is "economics" a Nobel Prize?* Strictly, no. Whether to model it as one is a question for the domain expert, which shows that the conceptual layer is about understanding the domain, not about tables.
  - *Laureates can be people or organisations,* and some people (Aung San Suu Kyi, Le Duc Tho) don't fit a first-name/surname structure. This is a natural lead-in to generalisation/subtypes, and to the warning "don't bake assumptions about names into your model".
  - It also shows a stronger optionality case: a prize may be awarded to *zero* laureates (49 not-awarded prizes).

Draft conceptual diagram:

```mermaid
erDiagram
    PODCAST ||--o{ EPISODE : "publishes"
    EPISODE }o--|{ CONTRIBUTOR : "features"
    CONTRIBUTOR }o--o{ PLATFORM : "has profile on"
```

### α6. From Concepts to a First Logical Model (~12 min)

- Entities become tables, attributes become columns, and each table needs an identifier (key). Keys are covered properly in Beta.
- One-to-many becomes a foreign key on the "many" side: `episode.podcast_slug`.
- Many-to-many becomes a **junction table**: `appearance(episode, contributor, role)`.
- Profile-on-platform becomes `social_profile(contributor, platform, handle)`.
- Show the first-draft logical diagram with PK/FK annotations.
- Admit that this draft probably has problems. How would we know? That's Beta: normalisation is the systematic way to check a logical design.

Draft logical diagram (to be refined in Beta):

```mermaid
erDiagram
    PODCAST {
        text slug PK
        text title
        text feed_url
    }
    EPISODE {
        text podcast_slug PK, FK
        int  episode_number PK
        text title
        date published
        text mp3_url
        int  duration_seconds
    }
    CONTRIBUTOR {
        text slug PK
        text first_name
        text surname
    }
    APPEARANCE {
        text podcast_slug PK, FK
        int  episode_number PK, FK
        text contributor_slug PK, FK
        text role
    }
    PLATFORM {
        text code PK
        text title
        text profile_url_prefix
    }
    SOCIAL_PROFILE {
        text contributor_slug PK, FK
        text platform_code PK, FK
        text handle
    }
    PODCAST ||--o{ EPISODE : ""
    EPISODE ||--|{ APPEARANCE : ""
    CONTRIBUTOR ||--o{ APPEARANCE : ""
    CONTRIBUTOR ||--o{ SOCIAL_PROFILE : ""
    PLATFORM ||--o{ SOCIAL_PROFILE : ""
```

### α7. Final Thoughts (~3 min)

- Recap the three layers.
- Teaser for Beta: we'll start from the worst possible version, "one big spreadsheet", and fix it one rule at a time.

---

## Instalment Beta — Normalisation: Designing Tables That Don't Lie

_Target: ~50–60 min (the denser of the two; candidate for splitting)._ Working title alternatives: "Normal Forms", "Taming the Spreadsheet".

### β1. Introduction and Recap (~3 min)

### β2. The One Big Spreadsheet (~6 min)

- Show the Let's Talk data as one wide, flat table of the sort people really build in Excel or Numbers. Columns: podcast slug and title, episode number, episode title, date, MP3 URL, host slug and name, a comma-separated list of guests, guest links, and so on.
- It looks convenient. What could go wrong?

### β3. Keys, Properly This Time (~10 min)

- Superkey → candidate key → primary key, plus alternate keys.
- **Composite keys:** (podcast, episode number). Episode numbers only make sense *within* a podcast, since both LTA and LTP have an episode 99.
- **Natural vs surrogate keys:** the slug (`lta10`), GUID, and MP3 URL are all natural candidates for an episode, versus an auto-number. Trade-offs: meaning vs stability. For example, LTP's feed moved in 2022, which changed URLs.
- **Foreign keys** and **referential integrity:** the `mastadon` and `facebook` warts. A foreign key to the platform table would have rejected them.
- `NULL`: what "no value" means, e.g. no guests or no social profiles.
- **🏅 Nobel alternative:** Nobel is the stronger example for several of these points, so consider using it alongside Let's Talk:
  - *Composite key:* (year, category) is a cleaner composite key than (podcast, episode number), which has the `lta23a` problem.
  - *Surrogate key in the wild:* the laureate `id` is a meaningless number assigned by the Nobel Foundation. It's a real-world example of why you'd choose a surrogate key.
  - *Names aren't keys:* Pierre and Marie Curie, who share a surname and won the same prize.
  - *`NULL`:* 32 laureates with no surname. Is a missing surname "unknown", "not applicable", or a sign that the model is wrong?

### β4. Functional Dependencies and Anomalies (~8 min)

- **Functional dependency** in plain English: "if I know X, I know Y". For example, knowing the podcast slug tells you the podcast title.
- The three **anomalies**, each shown on the big spreadsheet:
  - *Update:* renaming a podcast means changing hundreds of rows, and missing one leaves the data contradicting itself ("tables that lie").
  - *Insert:* you can't record a new contributor until they've appeared on an episode.
  - *Delete:* deleting a guest's only episode erases every record of that guest.
- **🏅 Nobel alternative:** Nobel is better at showing the update anomaly, because it's in the data as delivered rather than in a table we built. Marie Curie's name is stored twice, once under 1903 physics and once under 1911 chemistry, and nothing stops the two copies disagreeing. It's also the best way to make an important point: **repeated values don't always mean redundancy.** Pierre and Marie Curie's `motivation` text is identical, but Becquerel's for the same prize is different. So motivation depends on (prize, laureate), and the repetition is legitimate. Whether something is redundant depends on the functional dependency, not on what the data looks like.
- Normal forms are a ladder of rules, each removing one kind of bad dependency.

### β5. First, Second and Third Normal Forms (~18 min)

Each normal form gets a slogan, a definition, the violation found in our data, the fix, and the resulting tables.

- **1NF — "one value per cell, no repeating groups"**
  - Violations: the `guests: [allister_jenks, nick_riley, …]` list, the `links` and `social_media_profiles` lists, and guest names buried in the `blurb` prose.
  - Fix: one row per episode–guest pair.
  - Discussion for Allison: is a date atomic? Is `lta10` atomic? It secretly packs two facts, the podcast and the number. This foreshadows β6.
- **2NF — "the whole key"**
  - Only matters with composite keys. In the 1NF table keyed on (podcast, episode number, contributor): `podcast_title` depends on podcast alone, `episode_title` on (podcast, episode) alone, and `contributor_name` on contributor alone.
  - Fix: split into Podcast, Episode, Contributor and Appearance.
  - **🏅 Nobel alternative:** flatten the JSON into one row per (year, category, laureate_id). `firstname`/`surname` depend only on `laureate_id`, which is a partial dependency. `share` and `motivation` depend on the whole key, so they stay. That gives a clean side-by-side of "what moves out" vs "what stays in the junction table", and it's arguably the clearest 2NF illustration of the two data sets. Could be shown alongside the Let's Talk version.
- **3NF — "nothing but the key"**
  - Violation: `episode(…, host_slug, host_name)`, where host name depends on host slug, not on the episode. This is a transitive dependency.
  - Second example: `social_profile(id, contributor, platform, handle, platform_icon, url_prefix)`, where icon and prefix depend on the platform.
  - Fix: a Platform table. This is exactly what Bart's `_config.yml` `socialmedia_platforms` already is.
  - _Let's Talk is the stronger example here. Nobel has no natural lookup table in this file, so a Nobel 3NF example would need affiliation data (institution → city → country) from the fuller Nobel API._
- The classic mnemonic: *"The key, the whole key, and nothing but the key (so help me Codd)."*

### β6. Boyce–Codd Normal Form (~6 min)

- 3NF has a loophole when a table has *overlapping* candidate keys.
- Let's Talk example: someone adds the slug to the appearance table "for convenience", giving `appearance(slug, podcast, episode_number, contributor, role)`.
  - The candidate keys are {slug, contributor} and {podcast, episode_number, contributor}.
  - `slug → podcast, episode_number`, but slug isn't a superkey. That's allowed by 3NF, because podcast and episode_number are part of a candidate key, but it violates BCNF.
  - Anomaly: a row could say `lta10` is LTA episode 11.
- BCNF rule: every determinant must be a candidate key.
- Fix: the slug ↔ (podcast, number) mapping lives only in the Episode table.
- _No natural Nobel BCNF example has been found, so this section stays with Let's Talk._
- _(A sentence or two saying that 4NF and 5NF exist; see the Beyond BCNF item in Assumptions.)_

### β7. When to Break the Rules — Denormalisation (~8 min)

- Normalisation optimises for *correct, consistent updates*. Sometimes you optimise for reading instead.
- **Let's Talk examples:**
  - The RSS feed repeats the author on every item and embeds everything per episode. Feed readers need self-contained documents, and that's the right call.
  - The Jekyll pages are a denormalised *representation* generated from structured data. They're stored as separate files, so they must be regenerated whenever the source data changes.
- Other legitimate reasons: reporting/analytics tables, caching computed values such as an episode count, and historical snapshots. For example, a guest's affiliation *at the time of recording* should not change when their profile is updated.
- The rule of thumb: normalise first, then denormalise deliberately, with a reason, and with a plan for keeping copies in sync.
- **Looks denormalised, but isn't: views.**
  - A **view** is a saved query that presents data from one or more normalised tables as if it were a single table. For example, an `episode_details` view could show each episode with its podcast title, host name and a list of guests, which is exactly the "one big spreadsheet" from β2.
  - The key point: a view **stores no data of its own.** Every time it's read, it's computed fresh from the underlying tables. So there's only ever one copy of each fact, and nothing can drift out of sync. The data stays normalised; only the *presentation* looks denormalised.
  - This often removes the need to denormalise at all. People who need the flat, spreadsheet-style picture get it, without giving up the integrity that normalisation provides.
  - Analogy for listeners: a view is like a saved jq filter, not the JSON file it outputs. Run the filter and you get the current answer from the current data; save the output and you have a copy that goes stale.
  - The trade-off: a view's query runs every time it's read, so a complex view over large tables can be slow. That's when real denormalisation (or a *materialised view*, which stores the results and must be refreshed) earns its keep. SQLite supports ordinary views but not materialised ones. One sentence on this; Bart can expand on it.
  - Views are written in SQL (`CREATE VIEW … AS SELECT …`), so this is conceptual only. Bart will show the syntax.
  - **🏅 Nobel alternative:** the nested Nobel JSON is effectively what a view over the Nobel Foundation's own database might produce: one presentation of normalised data, shaped for the "show me this year's prizes" use case.
- _Let's Talk is the stronger example here._ The Nobel JSON's nested, laureate-inside-prize structure is itself a denormalised API response that's convenient for "show me this year's prizes". It could serve as a one-line second example.

### β8. The Physical Model — A Glimpse of SQLite (~5 min, pencilled in)

- Logical → physical decisions for SQLite: types (TEXT, INTEGER, REAL, BLOB, and SQLite's flexible typing), `INTEGER PRIMARY KEY`, `PRAGMA foreign_keys = ON`, and indexes, mentioned only.
- One `CREATE TABLE` shown as an **incantation** that Bart explains later, e.g. the `appearance` table with its composite PK and FKs.
- **🏅 Nobel alternative:** Nobel is the better source for the data-types point:
  - `year` is stored as the string `"1903"`, and `share` as `"4"`, which means ¼. What type should each be, and should we store the denominator or the fraction?
  - The literal quotation marks inside every `motivation` value are a display value stored as data (Tidbit 1). Clean them up on import.

### β9. Final Thoughts and Hand-off to Bart (~3 min)

- The final normalised Let's Talk schema as a Mermaid diagram.
- What's next: Bart takes over with SQL.

---

## Research Notes / Raw Material

- The RSS `itunes:season` is `0` throughout, so it's unused. Duration is in seconds.
- Host is `bart` on 316 episodes and `allison_sheridan` on 1.
- The most frequent guests are `antonio_rosario` and `allister_jenks` (13 each), then `mark_pouley` (9) and `allison_sheridan` (8).
- Episodes carry a `warnings` structure: `metadata: [unreviewed, unchecked_guests]`, `blurb: [unreviewed]`, `notes: [crude_import]`. This is itself a repeating group, and a possible extra 1NF example.
- Retired feeds (`*-retired.xml`) hold a single "Feed Moved" item, e.g. `LTP100a`. Slugs can carry a letter suffix (`100a`), which complicates "episode number" as an integer. This is a good real-world wrinkle for the keys discussion.
