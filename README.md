# Cybersecurity Job Finder

A program that searches for cybersecurity jobs every day, scores them against my profile and emails me the new ones. It runs in the cloud, so my computer can be off.

## How it works

1. GitHub Actions starts `job_finder.py` on a schedule.
2. It searches JSearch (Google for Jobs) and Remotive (remote jobs).
3. It keeps security job titles that fit my location and experience.
4. It scores each job and lists skill gaps.
5. It emails new matches through Gmail.
6. It saves sent jobs in `seen.json` so they are not repeated.

## Websites and tools used

| Website / tool | Used for | What I needed |
|---|---|---|
| [github.com](https://github.com) | Stores the code and runs it daily | Free account, private repository |
| [app.openwebninja.com](https://app.openwebninja.com) | JSearch job search API | Free Basic plan, 200 requests a month, API key |
| [Google Account](https://myaccount.google.com) | Sends the email | Gmail, 2-Step Verification, App Password |
| [remotive.com](https://remotive.com) | Remote jobs | Nothing, no key |

Git was not needed: files were uploaded through the GitHub website. Python is only needed on my computer to run `setup_profile.py` or test changes.

Adzuna is supported by the code but **not used**, because full access asked for a card.

## Project files

| File | Purpose |
|---|---|
| `job_finder.py` | Search, filter, score and email |
| `common.py` | Skill, certificate and job title keywords |
| `profile.yaml` | My skills, experience and search settings |
| `setup_profile.py` | Optional: creates `profile.yaml` from a CV |
| `requirements.txt` | Python libraries |
| `.github/workflows/daily.yml` | Daily schedule |
| `seen.json` | Created automatically: jobs already sent |

## Setup steps

### 1. Get the JSearch API key
1. Sign up at app.openwebninja.com.
2. Open **JSearch API** and activate the free plan (status shows **Active**).
3. Copy the API key.

### 2. Create a Gmail App Password
1. In the Google Account, go to **Security** and turn on **2-Step Verification**.
2. Open https://myaccount.google.com/apppasswords
3. Create a password named `job finder`. Use the 16 characters without spaces.

### 3. Create the profile
`profile.yaml` was made from my resume. To make it again:

    pip install -r requirements.txt
    python setup_profile.py

The script asks me to check each value. The CV itself is never uploaded.

### 4. Create the repository
1. On GitHub, click **+** > **New repository**.
2. Name it `job-finder`, choose **Private** and create it.

### 5. Upload the files
1. Click **uploading an existing file**.
2. Upload `job_finder.py`, `common.py`, `setup_profile.py`, `profile.yaml`, `requirements.txt` and `README.md`, then **Commit changes**.
3. Click **Add file** > **Create new file**, name it `.github/workflows/daily.yml`, paste the workflow and commit.

### 6. Add secrets
**Settings** > **Secrets and variables** > **Actions** > **New repository secret**

| Secret name | Value |
|---|---|
| `JSEARCH_API_KEY` | JSearch key |
| `EMAIL_USER` | Gmail address that sends |
| `EMAIL_PASSWORD` | Gmail App Password |
| `EMAIL_TO` | Address that receives the jobs |

Never write the real values in this README or any other file.

### 7. Allow saving job history
**Settings** > **Actions** > **General** > **Workflow permissions** > **Read and write permissions** > **Save**.

### 8. Test
**Actions** > **Daily job email** > **Run workflow**. Then check the inbox and spam folder.

## Daily schedule
The workflow checks every hour and sends one email a day after `send_time` (08:00 India time). It usually arrives around 8:47 or later, as GitHub can delay scheduled runs.

## Changing settings
Edit `profile.yaml` on GitHub and commit.

| Setting | Meaning |
|---|---|
| `skills`, `certifications` | What I have, used for scoring |
| `job_titles` | JSearch uses the first 3 |
| `locations` | JSearch uses the first 2 |
| `work_modes` | remote, hybrid, onsite |
| `min_experience`, `max_experience` | Years a job may ask for |
| `send_time`, `timezone` | When to email |
| `min_score`, `max_jobs` | Filter and limit results |
| `greenhouse_companies`, `lever_companies` | Company career pages to check |

## Match score (out of 100)
Skills 45, job title 20, experience 15, location 10, certifications 5, education 5. It is a keyword estimate, not a chance of being hired.

## Limits
- Each run uses up to 6 JSearch requests. Avoid extra manual runs.
- It does not search every website. I also use job alerts on Naukri, LinkedIn and Internshala.
- Only security job titles are included, not general IT support.
- Listings may be closed or missing details, so I check before applying.

## Troubleshooting

| Problem | Fix |
|---|---|
| Red cross in Actions | Open the run and read the log |
| Email login error | Create a new App Password and update `EMAIL_PASSWORD` |
| `jsearch failed` | Check the key and remaining quota |
| No jobs found | Lower `min_score` or add locations |
| Push error for `seen.json` | Check workflow permissions (step 7) |
| No email | Check spam and the `EMAIL_TO` secret |
