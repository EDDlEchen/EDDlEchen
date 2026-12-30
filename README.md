# Zepeng Chen

**Applied Mathematics · Computer Science Minor · Purdue University**

I studied computer engineering at Syracuse University before transferring to Purdue University, where I study applied mathematics and minor in computer science. My interests include information retrieval and the design of algorithms for working with data.

## AI engineering internship

*Hangzhou Haosheng AI Technology · June–August 2026*

I worked on a retrieval-augmented generation (RAG) platform. One problem was making the same PDF processing workflow available to several applications. I used MinerU to extract structured data from PDFs and wrapped the parsing scripts in local APIs so other programs could call them directly.

- Built hybrid search workflows and managed vector databases for document retrieval.
- Configured tools and skills for multi-step workflows with Codex, Hermes and OpenClaw.
- Compared how DeepWork and TeleAgent called tools and handled multi-step tasks.

## Selected projects

| Project | My focus | Tools |
| --- | --- | --- |
| [Online Marketplace](#online-marketplace) | Client–server communication and account management | Java, Swing, object streams |
| [Texas Hold’em](#texas-holdem) | V1 · Hand evaluation and terminal interaction | Python, sets, sorting |

## Online Marketplace

*Purdue University · CS 180 · Spring 2025 · Four-person team*

Our team built a desktop marketplace where buyers and sellers could list items, search the catalog, exchange messages and make simulated purchases.

### My contributions

- Wrote 13 client-side methods for account changes, item searches and purchases, listing management, chat and balance requests. I used Java object streams to send commands and read server responses.
- Built the Swing profile page to display the account balance and let users edit their name, biography and password. I kept the username read-only and added a logout button.
- Connected the profile page to the main window’s existing client and added feedback for failed updates. I also documented how to compile and run the application.

**One design decision**  
The first version of the profile page needed a separate step to attach a client before saving. I changed the page to use the main window’s client, so the save action used the connection already established by the application.

## Texas Hold’em

*Syracuse University · Fall 2023 · Procedural version (V1)*

I developed the procedural Python version of Texas Hold’em for **2–9 players**. Players take turns viewing their cards, follow the flop, turn and river, and compare hand scores at showdown. Betting rounds use prompts, with players managing wagers outside the program.

### My work on V1

- Implemented the shuffle and deal sequence, player-count checks and turn-by-turn terminal prompts.
- Combined each player’s two private cards with the five shared cards to form a seven-card input for hand evaluation.
- Wrote the hand evaluation logic to convert ranks and suits, detect flushes, score repeated ranks and compare straights.

**How I handled duplicate ranks**  
Consider a hand with ranks `4, 5, 5, 6, 7, 8, K`. The second five can interrupt a scan for consecutive cards. I used a set to remove duplicates and sorted the remaining ranks. In a window of five distinct ranks, a difference of four between the highest and lowest means all five are consecutive. Here, the result is an eight-high straight.

*Both course projects are in private repositories.*

## Data experience

**HungryPanda · Intern · August–November 2025**  
I compared daily orders with historical volumes and tracked refunds, cancellations and delivery performance to identify inactive merchants and operational issues.

**Fujian Rural Credit Union · Technical and Data Intern · June–August 2024**  
I cleaned financial datasets, checked records for consistency and helped maintain systems used to process business data.

## Technical background

- **Programming and data analysis** — Python, pandas, NumPy, Java, MATLAB, Git
- **Retrieval and APIs** — MinerU, ChromaDB, hybrid search, reranking, FastAPI
- **Mathematics** — Linear algebra, differential equations, Fourier analysis, real analysis
