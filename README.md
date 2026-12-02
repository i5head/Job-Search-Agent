# Swiss Job Search Agent

I built this tool to find part-time jobs alongside my physics studies. It brings Swiss vacancies into one local report so I can compare the advertised workload, workplace and commute from St. Gallen, then open the original link. Each search separates new vacancies, jobs seen before and leads worth checking by hand.

<img width="1960" height="169" alt="source-diagnostics" src="https://github.com/user-attachments/assets/4547a940-2195-42f9-9fca-80ad30c957d6" />

*Example from the report layout using fictional vacancy data. The report itself is in German.*

**First time here?** Follow steps 1 to 5 on a Windows computer. You will run one search manually and open the result in your browser. Daily scheduling is optional.

## 1. Download the project from GitHub

1. On this repository's main page, click the green **Code** button and select **Download ZIP**.
2. In Windows File Explorer, open **Downloads**, right-click the ZIP and select **Extract All**.
3. Open the extracted folder. If you only see another folder, open that too. You are in the right place when you see `agent.py`, `profile.txt` and `swiss_places.tsv` together.
4. Click the File Explorer address bar, type `powershell` and press **Enter**. This opens PowerShell in the project folder. Run:

```powershell
Get-Item agent.py, profile.txt, swiss_places.tsv
```

You should see all three filenames. If one is missing, check which folder you opened.

<!-- SCREENSHOT LOCATION 1: Open the repository's green Code menu and capture the Download ZIP option. Save as docs/images/download-zip.png, then replace this comment with: ![Downloading the project from the GitHub Code menu](docs/images/download-zip.png) -->

## 2. Check Ubuntu and Python

The agent runs inside Ubuntu. You can start it from Windows using PowerShell. Check whether Ubuntu is already installed:

```powershell
wsl --list --verbose
```

If you see **Ubuntu**, continue to the Python check below. If you need to install it, open a **separate PowerShell window as Administrator** and run:

```powershell
wsl --install -d Ubuntu
```

Restart Windows if prompted, open **Ubuntu** from the Start menu and finish creating your Linux username and password. Then return to the ordinary PowerShell window in the project folder. [Microsoft's WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install)

```powershell
wsl -d Ubuntu -- python3 --version
```

Use Python 3.10 or newer. The agent uses Python's standard library. If Ubuntu says that `python3` is missing, run:

```powershell
wsl -d Ubuntu -- sudo apt update
wsl -d Ubuntu -- sudo apt install python3
```

<!-- SCREENSHOT LOCATION 2: Show a PowerShell window with Ubuntu listed and the Python version printed. Crop out the Windows username. Suggested file: docs/images/check-ubuntu.png. -->

## 3. Set up your search

Get a Tavily API key for live web search. Keep it handy for the private setup prompt. Public transport lookup works without an additional key. [Tavily dashboard](https://app.tavily.com/)

From the PowerShell window in the extracted project folder, copy the program into Ubuntu and start setup:

```powershell
wsl -d Ubuntu -- bash -lc 'mkdir -p ~/job-agent/discovery && cp agent.py swiss_places.tsv ~/job-agent/discovery/ && cp -n profile.txt ~/job-agent/discovery/'
wsl -d Ubuntu -- bash -lc 'cd ~/job-agent/discovery && python3 agent.py --setup'
```

When prompted, paste the Tavily key and press **Enter**. The terminal hides the characters. If you already saved a key in a previous setup, this step can finish without a prompt.

The installed `profile.txt` describes your background and preferred roles. To edit it, open the installed folder and use a text editor:

```powershell
wsl -d Ubuntu -- bash -lc 'cd ~/job-agent/discovery && explorer.exe .'
```

**Optional local AI review.** The search can run without Ollama. To enable the extra model assessment, install Ollama inside Ubuntu, make sure its service is running, then download the configured model from PowerShell. [Ollama's Linux instructions](https://docs.ollama.com/linux)

```powershell
wsl -d Ubuntu -- ollama pull qwen3:4b
```

## 4. Run your first search

```powershell
wsl -d Ubuntu -- bash -lc 'cd ~/job-agent/discovery && python3 agent.py --quick'
```

Leave the window open while it searches. The quick option limits detailed AI review to two pages. It still searches job boards and processes vacancies. A successful run ends with a `Completed:` summary. To run the standard search later, omit `--quick`.

<!-- SCREENSHOT LOCATION 3: Capture a completed PowerShell run. Include the command and the final Completed line. Suggested file: docs/images/first-run.png. -->

## 5. Open and read the report

```powershell
wsl -d Ubuntu -- bash -lc 'cd ~/job-agent/discovery && explorer.exe .'
```

In the folder that opens, double-click **latest.html**. Click a job title to read its advert. To sort or filter the results in Excel, open **latest.csv**.

| Report section | How to use it |
| --- | --- |
| **Neu gefunden** | Start here for vacancies newly identified in your search history. Look at the workload and its source before deciding to apply. |
| **Bereits bekannt und erneut gefunden** | Vacancies found in a previous run and rediscovered today. |
| **Manuell prüfen (Worth checking)** | A portal identifies a relevant Swiss workplace inside the search radius, but the individual advert could not be fully verified. Check the link yourself. The workload is marked **ungeprüft**. |
| **Ergebnisse je Quelle** | Compare how many links each source returned for inspection, how many pages were read and how many matches, manual leads or errors resulted. |

<img width="1960" height="209" alt="report-preview" src="https://github.com/user-attachments/assets/2300e86e-cf96-4369-a98f-24f5c2fb8c6c" />

*Illustrative counts. A fetch failure can still be recorded when a later attempt succeeds.*

## Optional: schedule a daily search

From PowerShell **in the extracted Windows folder** containing `Setup.cmd`, run:

```powershell
.\Setup.cmd
```

Enter the daily start time in 24-hour format, for example `08:30`. Setup registers **Andrin AI vacancy discovery** in Windows Task Scheduler and starts a search immediately. You can change the time or disable the task in Task Scheduler.

To update an existing installation, put the new `agent.py` beside `Update.cmd` and run `.\Update.cmd` in that folder. The daily task uses the installed copy in Ubuntu.

## Useful PowerShell commands

| I want to… | Command |
| --- | --- |
| Run the standard search | `wsl -d Ubuntu -- bash -lc 'cd ~/job-agent/discovery && python3 agent.py'` |
| Record a job I applied for | `wsl -d Ubuntu -- bash -lc 'cd ~/job-agent/discovery && python3 agent.py --applied'` |
| Check my own saved links | `wsl -d Ubuntu -- bash -lc 'cd ~/job-agent/discovery && python3 agent.py --links-only'` |
| Read the last 40 log lines | `wsl -d Ubuntu -- bash -lc 'tail -n 40 ~/job-agent/discovery/runs.log'` |

Recording an application saves the URL and date locally. You submit the application yourself on the employer's website.

## How it works

| Stage | What the code does | Why it matters |
| --- | --- | --- |
| Discovery | Tavily runs rotating German and English queries across general search and selected Swiss job portals. Optional seed links give the search additional starting points. | The same search can find roles advertised as working student, research assistant, internship or technical part-time work. |
| Advert inspection | Python opens candidate pages, reads structured job data when available and checks headings and workplace fields. It can follow links from overview pages. Selected unreadable or incomplete detail pages get a second attempt through Tavily Extract. | A portal search result can contain details from several different vacancies. |
| Workload and location | Rules extract workload evidence and resolve Swiss localities against the local table. The radius check uses the locality's approximate straight-line distance. | The report can show where the percentage came from and retain an unknown value when evidence is missing. |
| Matching | Keyword groups and the advertised workload determine the ordering. Ollama reviews a limited selection against the candidate profile and can remove adverts it assesses as unsuitable. | Most pages can be checked without invoking the model. Its assessment remains a judgement to review. |
| History and reporting | SQLite stores previously seen adverts and recorded applications. Current results are deduplicated and grouped into newly found and seen again. | A repeat run can show a useful vacancy again without listing every copy separately. |
| Commute | The agent requests a weekday connection from St. Gallen to the address, or falls back to a local stop. | An employer's head office and a vacancy's actual workplace can have very different journeys. |

### Three decisions behind the implementation

**1. A percentage needs context.** An employee discount of 50% says nothing about working hours. The parser looks for evidence in the matching job heading, dedicated workload fields and labelled text in the posting. Without a usable percentage it can retain “Teilzeit”, “Vollzeit” or “unbekannt”. If the evidence it collects disagrees, the report can flag a conflict.

**2. A URL alone is a weak vacancy identifier.** The agent removes tracking parameters, remembers alternative URLs and compares employer identifiers, title, locality and wording where available. This is a heuristic. Two employers using similar titles or a portal rewriting an advert can still create difficult cases.

**3. Distance and travel time answer different questions.** The default search radius is 90 km from St. Gallen, measured to the locality. Timetable queries aim for a Tuesday arrival by 09:00 Swiss time, starting from February 2027 or the next applicable Tuesday after the run. The desired commute of 120 minutes is a preference. Review the connection shown, especially when the advert gives only a town. Optional Google Maps integration adds driving distance.

## Change the search

| Setting | Where to change it | Current behaviour |
| --- | --- | --- |
| Candidate background and interests | `profile.txt` | Supplies context for local AI assessment and optional model-generated queries. |
| Search radius | `JOB_RADIUS_KM` | Defaults to 90 km. For example, run `JOB_RADIUS_KM=60 python3 agent.py --quick`. |
| Search topics and relevance | `SEARCH_FIELDS`, `search_requests()` and `KEYWORDS` in `agent.py` | Includes data science, research, medical imaging, test automation, electronics and ICT. Editing the profile alone does not replace the built-in searches. |
| Preferred workload | `load_points()`, assessment instructions and report text | The current target is 40 to 60%. An overlapping advertised range ranks ahead of unknown or incompatible workloads. |
| Commute assumptions | `arrival_deadline()` and the route functions | Origin, weekday and arrival time are currently set in code. |
| Extra starting URLs | `links.txt` beside the script | Provide one HTTPS link per line. When present, this file replaces the default seed list. |
| Optional routing services | `GOOGLE_MAPS_API_KEY` and `OJP_API_KEY` | Google supports geocoding and road distance. The optional OJP route uses destination coordinates. A public timetable fallback is available. |

## Reproduce a check without API keys

This optional developer check uses **Ubuntu Bash**. From PowerShell, enter Ubuntu with `wsl -d Ubuntu`, then run `cd ~/job-agent/discovery`. Run this with `swiss_places.tsv` beside the script. It exercises the real workload and locality functions with small, fixed inputs. No live listings or model downloads are needed.

```bash
python3 - <<'PY'
from agent import posting_workload, work_address

title = "Werkstudent Python"
def workload(text):
    value, _ = posting_workload(title, [title], title + "\n" + text, {})
    return value

assert workload("Pensum: 40–60 %") == "40 bis 60 %"
assert workload("Benefits: 50 % Rabatt") == "unbekannt"
assert work_address({}, "Standort: Frauenfeld TG", "", title)[0] == "Frauenfeld"
assert work_address({}, "Arbeitsort: Berlin, Deutschland", "", title) is None
print("Four checks passed.")
PY
```

To check history behaviour, run two searches against the same test adverts and keep the SQLite database between runs. An advert rediscovered in the second run should move to the **seen again** section. Multiple copies in one run should result in one row. Live search results can vary, so fixed inputs are more useful when diagnosing a regression.

## Troubleshooting and limits

| What you see | What to check |
| --- | --- |
| No new vacancies | Look at the **seen again** section first. Then check the report summary and `runs.log` for search hits, individual pages inspected, location rejections and fetch errors. |
| A relevant advert is missing | Open the direct vacancy URL and inspect its workplace field. Ambiguous towns, pages requiring JavaScript and blocked portals can prevent verification. Adding the direct URL to `links.txt` gives the next search a starting point. |
| Workload is unknown | Open the linked advert. A percentage shown in an image or an unusual layout may not be picked up. “Part-time” alone gives no exact workload. |
| No travel time | Check whether the advert supplies a street address and whether the timetable recognises the destination. A station-only result leaves the last part of the journey open. |
| Search fails or an old report is still visible | Check the report date and the end of `runs.log`. If every search request fails, the previous report is retained. Confirm the Tavily key and available quota. |
| Local assessment is unavailable | Use `ollama list` to check that `qwen3:4b` is installed in the environment that runs the agent. |
| “Another run is active” | A manual run and the scheduled task may overlap. Check the running search and its log before starting another one. |

## Data and privacy

Search queries and selected advert URLs go to Tavily. The candidate profile is used by the local model. Timetable and optional maps services receive the destination needed for the route. Before sharing a repository, use a neutral example profile and keep credentials, application records, the history database, logs and personal reports out of version control.

The locality table contains approximate distances derived from the Swiss GeoNames postal code dataset, licensed under CC BY 4.0. The public transport fallback uses the Swiss Transport API. [GeoNames postal codes](https://download.geonames.org/export/zip/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [Swiss Transport API](https://transport.opendata.ch/)
<img width="1960" height="169" alt="source-diagnostics" src="https://github.com/user-attachments/assets/4547a940-2195-42f9-9fca-80ad30c957d6" />
<img width="1960" height="209" alt="report-preview" src="https://github.com/user-attachments/assets/2300e86e-cf96-4369-a98f-24f5c2fb8c6c" />
