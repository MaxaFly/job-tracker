<img src="assets/icon.png" alt="Job Tracker icon" width="96" align="left">

# Job Tracker — n8n workflow for daily IT job alerts

An n8n automation that checks new IT vacancies on DOU.ua every morning, filters out irrelevant ones and sends a short list of new jobs to Telegram.

<br clear="left">

I built it for my own job search: instead of checking several searches manually every day, I get one message with only new and relevant vacancies. I still read and apply to every job myself — the workflow only collects links.

![Workflow](screenshots/workflow.png)

## What it does

1. **Starts automatically** — every day at 9:00 (Europe/Sofia time), and also every time n8n starts. So I don't have to keep my laptop running all day: I just start Docker once a day.
2. **Reads several job searches** — Webflow, no-code, low-code, Data Annotator (easy to extend).
3. **Downloads RSS feeds from DOU.ua** and converts XML into separate job items.
4. **Removes duplicates** — the same job can appear in several searches.
5. **Filters out roles that don't fit** — e.g. titles with "Senior" or "Lead".
6. **Keeps only new jobs** — vacancies from previous runs are skipped.
7. **Sends one Telegram message** with a numbered list of clickable job titles. If there are no new jobs, it sends a short "no new jobs today" message, so I always know the workflow ran.

![Telegram message](screenshots/telegram.png)

## Workflow structure

```
Schedule Trigger (daily 9:00)  ─┐
n8n Trigger (instance started) ─┴→ Code (list of search feeds)
  → HTTP Request (download RSS)
  → XML (XML to JSON)
  → Split Out (one item per vacancy)
  → Remove Duplicates (within current run)
  → Filter (exclude Senior / Lead)
  → Remove Duplicates (seen in previous runs, "Always Output Data" on)
  → Code (build one message, max 30 jobs, or "no new jobs")
  → Telegram (send message, HTML parse mode)
```

## Problems I solved

**1. DOU.ua blocked the RSS Read node (HTTP 403).**
The feed opened in a browser, but the built-in RSS Read node got "403 Forbidden". The site rejects requests that don't look like a browser, and RSS Read can't set custom headers.
*Solution:* I replaced it with three nodes — HTTP Request with a browser `User-Agent` header, XML (to parse the feed) and Split Out (to get one item per vacancy).

**2. The search list returned only one item.**
The Edit Fields node in JSON mode accepts one object, not an array, so only the last search was kept.
*Solution:* a small Code node that returns each search as a separate item:

```javascript
const feeds = [
  { query: "webflow",  url: "https://jobs.dou.ua/vacancies/feeds/?search=Webflow&descr=1" },
  { query: "no-code",  url: "https://jobs.dou.ua/vacancies/feeds/?search=no-code&descr=1" },
  { query: "low-code", url: "https://jobs.dou.ua/vacancies/feeds/?search=low-code&descr=1" },
  { query: "data-annotator", url: "https://jobs.dou.ua/vacancies/feeds/?search=Data%20Annotator&descr=1" },
];

return feeds.map(feed => ({ json: feed }));
```

**3. Too many messages / too long messages.**
Sending one message per vacancy would be noisy, and Telegram limits message length.
*Solution:* a Code node joins all new jobs into one message and limits it to 30 items.

**4. Silence when there were no new jobs.**
One morning I got no message and didn't know why. The execution log showed that the workflow ran, but the last Remove Duplicates node returned 0 items — all jobs were already sent the day before. In n8n, when a node returns 0 items, the next nodes don't run, so Telegram sent nothing.
*Solution:* I turned on **Always Output Data** for that node and updated the Code node: it ignores empty items and sends "No new jobs today ✅" when the list is empty.

```javascript
const items = $input.all()
  .filter(item => item.json.link)
  .slice(0, 30);

if (items.length === 0) {
  return [{ json: { text: 'No new jobs today ✅' } }];
}

const lines = items.map((item, i) =>
  `${i + 1}. ${item.json.title}\n${item.json.link}`
);
return [{ json: { text: `New jobs (${items.length}):\n\n` + lines.join('\n\n') } }];
```

**5. My laptop is not powerful enough to run Docker all day.**
A daily schedule only works if n8n is running at that exact time.
*Solution:* I added a second trigger — **n8n Trigger → Instance started**. Now the workflow also runs as soon as I start Docker, and I can close it after the message arrives. Duplicates are not a problem: the workflow remembers jobs it has already sent.

**6. Telegram broke the links.**
Telegram treated `_` in links as italic Markdown: parts of the message turned italic and `utm_source` became `utmsource`, so the URLs no longer matched the original ones.
*Solution:* I switched the message to **HTML parse mode**, escaped special characters in job titles and removed tracking parameters from links. Now each job is a clean clickable title. The final Code node:

```javascript
// Escape characters that have a special meaning in HTML
const esc = (s) => String(s)
  .replace(/&/g, '&amp;')
  .replace(/</g, '&lt;')
  .replace(/>/g, '&gt;');

const items = $input.all()
  .filter(item => item.json.link)
  .slice(0, 30);

if (items.length === 0) {
  return [{ json: { text: 'No new jobs today ✅' } }];
}

const lines = items.map((item, i) => {
  const url = item.json.link.split('?')[0]; // remove ?utm_source=... from the link
  return `${i + 1}. <a href="${url}">${esc(item.json.title)}</a>`;
});

return [{ json: { text: `<b>New jobs (${items.length}):</b>\n\n` + lines.join('\n\n') } }];
```

## Tech stack

- n8n (self-hosted, Docker Compose, data stored in a Docker volume)
- JavaScript (Code nodes)
- DOU.ua RSS feeds
- Telegram Bot API

## How to use

1. Import `job-tracker.json` into n8n (**Workflows → Import from file**).
2. Edit the search list in the first Code node.
3. Create a Telegram bot with @BotFather and add its token as a Telegram credential.
4. Put your chat ID into the Telegram node (replace `YOUR_CHAT_ID`).
5. Publish the workflow.

## Ideas for next versions

- Add Djinni job alerts from email
- Save all jobs to Google Sheets to track applications
- Use AI to score how well each vacancy matches my profile
