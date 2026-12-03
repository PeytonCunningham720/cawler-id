# Cawler ID

**Team #:** 2  
**Team/Product Name:** Team Cawl / Cawler ID

---

## Team Members

| Name | GitHub |
|------|--------|
| Peyton Cunningham | [@PeytonCunningham720](https://github.com/PeytonCunningham720) |
| Bri Martinez | [@bmartinez-web](https://github.com/bmartinez-web) |
| Stephen Enriquez | [@latencies](https://github.com/latencies) |
| Jake Mooradian | [@JBMooradian](https://github.com/JBMooradian) |

---

## Weekly Meeting

Mondays or Wednesdays at 7pm Mountain Time via Zoom — 30 minutes

---

## Vision Statement

Web application that acts as an ornithology tool, identifying the birds around you via a user-uploaded recording of a bird call. 

---

## How to Use

### What it does
Upload a recording of a bird call and Cawler ID tells you which bird it most likely is. It shows the top matches with confidence scores, a spectrogram (a picture of the sound), and a profile page for each bird. Your past identifications are saved to your personal library.

**Birds it can identify right now:** American Robin, Common Loon, Mourning Dove, Pine Warbler, and Sandhill Crane.

### 1. Install the requirements
You'll need:
- **Python 3.11+**
- **PostgreSQL**: [download here](https://www.postgresql.org/download/)
- **ffmpeg**, which lets the app read `.mp3` files:
  - Mac: `brew install ffmpeg`
  - Windows: `choco install ffmpeg`
  - Linux: `sudo apt install ffmpeg`

### 2. Download and set up the project
```bash
git clone https://github.com/PeytonCunningham720/cawler-id.git
cd cawler-id
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Create the database
This creates the tables and loads the bird profiles:
```bash
createdb cawlerid
psql -d cawlerid -f database/schema.sql
```

### 4. Start the app
Set your PostgreSQL password, then start the app from the `ui` folder:
```bash
export DB_PASSWORD="your_postgres_password"   # Windows: set DB_PASSWORD=your_postgres_password
cd ui
python app.py
```
Open **http://127.0.0.1:5000** in your browser.

> If your database uses a different user, host, port or name, also set `DB_USER`, `DB_HOST`, `DB_PORT` or `DB_NAME`. The defaults are `postgres`, `localhost`, `5432` and `cawlerid`.

### 5. Identify a bird
1. **Create an account** on the Register page, then log in.
2. Go to **Upload** and choose an audio file of a bird call (`.mp3` or `.wav`).
3. Click submit. The results page shows the **most likely birds with confidence scores** and the recording's **spectrogram**.
4. Click a bird's name to see its **profile**: scientific name, description and photo.
5. Open **Library** to see every bird you've identified.

**Tips for best results:** use a short, clear clip with one bird calling and little background noise (wind, traffic, voices).

---

## Motivation

Driven by the challenge of integrating complex signal processing with full-stack engineering, our team is using Cawler ID as a technical proving ground for modern software collaboration. While similar tools exist, our focus is mastering the synchronization of a Python-based machine learning pipeline with a high-performance React frontend. Ultimately, we aim to refine our collective skills in Scrum methodology, database architecture, and machine learning development.


---

## Risks and Mitigation Strategies

_Risk_: New Technology Stack. Limited experience with audio processing libraries (e.g., Librosa) and ML frameworks. \
_Strategy_: Team members have background knowledge that can fill gaps, and class material will provide structure. Dedicate Sprint 0 to "Spikes" (research tasks) and building a simple audio uploader.

_Risk_: Data Scarcity. Difficulty finding high-quality, labeled bird call datasets.\
_Strategy_: Utilize the Xeno-canto API and Kaggle datasets to ensure a diverse training set.

_Risk_: Scope Creep. Attempting to identify too many species in one semester.\
_Strategy_: Limit initial MVP to the most common North American backyard birds.

---

## Development Method

We will utilize an Agile Scrum framework to ensure iterative progress and transparency. \
    -Sprints: Weekly iterations focusing on specific functional increments. \
    -Sprint Planning: Primary use of weekly meeting time, where we select items from the Product Backlog for the upcoming Sprint. \
    -Asynchronous Stand-ups: Conducted via Discord on non-meeting days to report: \
        a. What did I do yesterday? \
        b. What am I doing today? \
        c. Are there any blockers? \
    -Sprint Review & Retrospective: Occurs at the end of each Sprint to discuss internal process improvements. \
    -Tools: We will use GitHub Projects for our Kanban board and issue tracking. 


---

## Development Steps
1. Identify a suitable open-source database from our list of candidates, and isolate a sample data set
2. Define user stories to identify minimum viable features
3. Design backend software and machine learning mechanisms that correctly and reliably identify a series of test inputs
4. Design a frontend interface that accepts user input, displays output, and clearly explains intended use
5. Polish frontend interface and visuals, expand output bird profiles to include more detail

---

## Technology Stack
Frontend: React.js\
    -efficient for handling the "state" of an audio upload (e.g., showing a loading spinner while the model processes). \
Backend: FastAPI (Python) \
    -built for high-speed asynchronous tasks. Processing audio files and running a Neural Network is "blocking" work; FastAPI handles this better than Flask or Node.js. \
Database: PostgreSQL \
    -for structured data: User accounts, bird species names, scientific descriptions, and "History" of previous identifications. 




## Project Tracking

This shared GitHub repository and our weekly standups
