# AI Answer Visibility Study

I did this project to understand something I kept noticing: people ask ChatGPT or Gemini for product advice instead of Googling. So when a buyer asks "which CRM should I use?", which brands do these assistants actually bring up, and which ones do they actually recommend?

I picked CRM software for small businesses as the category, because I already know the space from my HubSpot course and my lead scoring project.

## What I did
- Wrote 30 buyer questions, changing who is asking (solo founder, marketing manager, sales lead, operations manager) and their situation (tight budget, small team, GDPR, switching tools).
- Asked each question to ChatGPT, Gemini and Perplexity, always in a fresh chat with the same wording.
- Logged every brand the assistants named, and noted whether it was just mentioned or really recommended as the best fit.
- Noted which sources each answer cited (review sites, vendor blogs, forums).
- Used a small Python script to count mention rates, recommendation rates and the most cited domains.

The part I care about most is the difference between a mention and a recommendation. A brand can show up in every answer and still never be the one the assistant tells you to pick.

## Brands I tracked
HubSpot, Zoho CRM, Pipedrive, Salesforce, Freshsales, Monday CRM. I added others when an assistant kept naming them.

## What's in this repo
- `data/questions.csv`: the 30 questions
- `data/results_template.csv`: the empty logging grid I filled in
- `data/results.csv`: my logged observations
- `docs/protocol.md`: how I ran each test and how I decided "mentioned" vs "recommended"
- `src/analyze.py`: the analysis script
- `outputs/`: tables and charts the script produces
- `report/`: my write-up of the findings and content recommendations

## Running the analysis
```
pip install -r requirements.txt
python src/analyze.py
```

## Things to keep in mind
- AI answers change from one run to the next and over time. This is a snapshot, not a ranking.
- 30 questions across 3 assistants is a small sample, so I treat the results as hints, not proof.
- Deciding what counts as "recommended" is a judgement call. I wrote my rules down in `docs/protocol.md` so they can be checked.

## What I'd do next
Repeat the test a month later to see what changes, add French-language questions, and try a second product category to see if the patterns hold.

## About me
I'm Roshini, an MSc student in AI for Marketing Strategy at EPITA and EM Normandie in Paris. This project connects my SEO/SEA work with what I'm learning about how LLMs retrieve and present information.
