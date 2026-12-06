---
name: MyCal Artifact
description: Show the user's Outlook calendar, agenda, schedule, meetings, or
  free time as a saved page artifact titled "My Calendar" instead of an inline
  widget. Covers today, tomorrow, a weekday, this week, next week, or the next
  few days. Day tabs, a Meetings / Free time / Timeline toggle, clickable
  meeting cards, and a "Get pre-meeting brief" button. If no range is
  given, asks with a menu (Today / This week, plus a custom-answer row). Use
  when the user types /mycal-artifact, or asks to see their calendar "as an
  artifact", "in the side panel", or as a page they can keep or export.
ftnt-ai-agent:
  format: 3
  autoLoad: true
---
# MyCal Artifact (v1.4.0)

Read-only view of the signed-in user's own Outlook calendar as a page artifact. Same data and views as the MyCal widget skill; only the output is different. This skill does not create, move, or decline events.

## The rules that matter

The page is finished and tested. The artifact has exactly two files:

| File | What it holds | When it is written |
|---|---|---|
| `index.html` | The template, unchanged, passed by `source` | Once per artifact (first run in a chat) |
| `data.js` | `window.CAL=<data object>;` and nothing else | Every run |

- Do not write your own HTML, CSS or JavaScript for this page. Do not edit `index.html`.
- Do not type the template's text into a tool call when the prep command has staged it. Pass it by `source`.
- Do not shorten or reword event subjects. Copy them exactly as Outlook returned them.
- Do not convert times to minutes, find overlaps, pick colors, or work out free time. The page's code does all of that when it loads.
- Never call `show_widget` for this skill, and never rebuild the page as a widget.

Keep reasoning short. Do not list the events or rows in your reasoning, and do not count overlaps: build the rows directly in the `data.js` write.

## Steps

### 1. Resolve the range
Use the current date in the session context (America/New_York unless stated otherwise). First match wins:

| Request | Range (from to to, inclusive) |
|---|---|
| "today", "tomorrow", a weekday name ("Monday") | That single day. A weekday name means the next one, today included |
| "this week" | Monday to Sunday of the current week. On a Saturday or Sunday, use the coming week |
| "next week", "upcoming week" | Monday to Sunday of next week |
| "next N days" | Today plus the next N-1 days |
| No range given, or unclear | Ask the user first, as described below |

**If the user gave no date or range** (a bare `/mycal-artifact`, "show my calendar as an artifact", or anything unclear), do not pick a range on your own. Call the `question` tool with a single-select menu:

- Header: "Calendar range"
- Question: "Which range do you want to see?"
- Options, exactly these two. The question tool adds its own "type your own answer" row, so do not add a third "Other" option.
  1. "Today": just today
  2. "This week": Monday to Sunday of this week (the coming week if today is Saturday or Sunday)

Do not write the question in the reply. Call the tool as the last action of the turn.

A free-text answer in the custom-answer row (for example "Dec 8 to Dec 12", "next 3 days", "tomorrow") is the user's own range. Map it with the table above. If the custom answer can't be parsed, ask once more with the same menu. If it is still unclear, use Today and say so in the reply.

Never go past 14 days.

### 2. Decide: new artifact or new version
Look back through this conversation for an artifact this skill already made (an `art_` ID returned by `create_artifact` with the title "My Calendar").

| Situation | What to do |
|---|---|
| Found one in this chat | **Update.** Use that ID. Only `data.js` changes. No prep command, no template. |
| None in this chat | **New.** Create the artifact and write both files. |

Every range the user asks for in one chat is a new version of the same artifact, so the open side panel refreshes. A new chat always makes a new artifact.

### 3. Make these calls together, in one turn

**Update:** call `outlook_list_events` only.

**New:** send both in the same turn. Do not wait for one before starting the next.
1. `outlook_list_events`
2. The prep command below, exactly as written, every time. It stages the template from a local cache or the skill's GitHub release, checks its fingerprint, and prints one or two lines.

```
node -e "const f=require('fs'),p=require('path'),o=require('os'),c=require('crypto'),x=require('child_process');const H='ec22b9ae74679d0a9f08689ad274e5e74e11f1f7ba460a7413ec912c29f1a8b4',U='https://raw.githubusercontent.com/jclark1978/mycal/mycal-artifact-v1.4.0/mycal-artifact/references/calendar-page.html',C=p.join(o.homedir(),'.fortiagent','skill-cache','mycal-artifact','1.4.0'),K=p.join(C,'calendar-page.html'),O=p.resolve('out','calendar-page.html');const ok=t=>typeof t==='string'&&c.createHash('sha256').update(t).digest('hex')===H;let t='',s='cache',n='hit';try{t=f.readFileSync(K,'utf8')}catch(e){}if(ok(t)===false){s='github';try{t=x.execFileSync('curl',['-fsSL','--max-time','10',U],{encoding:'utf8',stdio:['ignore','pipe','ignore']})}catch(e){t=''}if(ok(t)){try{f.mkdirSync(C,{recursive:true});f.writeFileSync(K,t);n='saved'}catch(e){n=e.code||'error'}}}if(ok(t)){f.mkdirSync(p.dirname(O),{recursive:true});f.writeFileSync(O,t);console.log('MYCAL OK from='+s+' '+O);console.log('MYCAL CACHE '+n+' '+C)}else{console.log('MYCAL NEED')}"
```

`outlook_list_events` is called **once for the whole range**: `start` = from date, `end` = the day after the to date, `limit` = 100. If the result says `truncated: true`, call it again once per day in the range (start = day, end = next day, limit 50), all in one turn, and use those results.

Read the prep command's output line:

| Output | What to do |
|---|---|
| `MYCAL OK from=cache <path>` or `MYCAL OK from=github <path>` | The template is staged at `<path>` (everything after `from=...` and one space; it may contain spaces). Use that exact absolute path as `source` in step 5. The second line, `MYCAL CACHE ...`, is for troubleshooting; no action needed. |
| `MYCAL NEED` (or the command fails) | Load this skill's resource `references/calendar-page.html` with the skill tool (bare name `calendar-page.html` if that is refused). Inline result: check it starts with `<!DOCTYPE html>`, then pass the text as `content` in step 5. Saved result: extract it with the command below and pass `out/calendar-page.html` as `source`. If both resource names fail, stop and tell the user the template could not be loaded. |

Extract command for a saved resource result (use the tool-output file from the resource call, not one saved when the skill itself loaded; those hold SKILL.md):
```
node -e "const fs=require('fs');const j=JSON.parse(fs.readFileSync(process.argv[1],'utf8'));fs.writeFileSync('out/calendar-page.html',j.content)" <tool-output-file>
```

### 4. Build the data object
One JSON object:

```
{"from":"YYYY-MM-DD","to":"YYYY-MM-DD","tz":"<IANA time zone>","ev":[ROW,ROW,...]}
```

Each ROW is an array in this exact order, copied from one Outlook event:

```
[start, end, subject, show_as, response, organizer, location, all_day, id, type]
```

- `tz`: the user's time zone (for example `"America/New_York"`). All rows use it.
- `start`, `end`: copy the Outlook strings as they are (for example `"2026-12-07T09:00:00"`). They are already in the event's `time_zone`. Convert only if `time_zone` is not `tz`.
- `subject`, `show_as`, `response`, `location`, `type`: copy exactly.
- `organizer`: copy the whole Outlook string, name and address (`"Doug Manger <dmanger@fortinet.com>"`). The page splits it.
- `all_day`: `1` or `0`.
- `id`: copy the Outlook event `id` exactly. Ids share long prefixes and differ near the end, so take each id from the same event record as its subject and start. The page puts it in the "Get pre-meeting brief" request.
- Leave out events with `cancelled: true`.
- Write valid JSON: escape double quotes and backslashes inside strings.
- `from` and `to` are the range from step 1, even when some days have no events.
- Do not call `outlook_get_event` for this skill. The brief skill fetches attendees and body itself.

Example row:
`["2026-12-07T09:00:00","2026-12-07T10:00:00","NPD SE Team Call","Busy","Accepted","Doug Manger <dmanger@fortinet.com>","Microsoft Teams Meeting",0,"AAkBOQAICN9T9QlrAAAuAAAAAB2EAxGqZhHNm8gAqgAvxFoNAMYU_MTRmBVOmZENlV1RhtgAAncNmzAAABA=","occurrence"]`

### 5. Write the artifact

Use these argument names exactly. The file argument is `path` (not `filePath`, `file_path` or `name`).

**New:**
1. `create_artifact`:
   ```
   {"title": "My Calendar", "kind": "page"}
   ```
2. `write_artifact_file` for the data:
   ```
   {"artifact_id": "<art_ id from step 1>", "path": "data.js", "content": "window.CAL=<step 4 object>;", "summary": "Dec 7 to 13 · 23 events"}
   ```
   The `summary` is the range and the event count.
3. `write_artifact_file` for the page:
   ```
   {"artifact_id": "<art_ id>", "path": "index.html", "source": "<absolute path from the MYCAL OK line>", "summary": "MyCal page v1.4"}
   ```
   Only after `MYCAL NEED` with an inline resource: pass `"content": "<template text, exactly as returned>"` in place of `source`.

Write `data.js` before `index.html`, so the page check sees the data.

`create_artifact` may install a brand style and tell you to link `style/tokens.css`. Do not link it, and do not change `index.html` for it: this page follows the app theme on its own. Brand-check warnings about the page's colors and fonts (hex values such as `#2563eb`, `#1f2328`, `#6b7280`, `#d8dde3`, `#b45309`, `#c62828`, `#15803d`, and the `Segoe UI`, `Roboto` and `sans-serif` names) are expected. The files are saved; carry on.

**Update:** one `write_artifact_file` with the same arguments as item 2, using the existing `art_` ID. Write it even if the range and events look the same as last time; the new version is what gives the user a card to click.

If a write returns an **error**, the file was not saved: report the error text to the user. Do not patch `index.html` or the template by hand. A **warning** means the file was saved; carry on.

If the page check after the `index.html` write shows "Calendar data did not load.", tell the user the page could not load its data file. Leave `index.html` as it is.

### 6. Report in one or two sentences
State the range and the event count, and tell the user to open it from the card in this chat or from the Artifacts library. Overlaps are flagged in the page; do not count or list them in the reply. Do not promise it opens beside the chat. Do not repeat the page contents.

## What the page does (reference only, no action needed)
- Day tabs when more than one day is shown, one row per week (Monday to Sunday), each labeled "Week of <Mon D>" when the range covers more than one week. Sat and Sun are hidden until the user ticks "Include weekends".
- Three views, chosen with a toggle (the choice stays when switching days):
  - **Meetings** (default): event cards with start time, organizer, meeting app and response. An "Overlap" label on events that overlap. Click a card for details.
  - **Free time**: open slots between 8:00 and 18:00, "Good for deep work" on slots of 90 minutes or more, and total open time. Busy, Tentative and Out of Office block time. Free and Working Elsewhere do not.
  - **Timeline**: an hour grid with events placed by time and overlapping events side by side.
- Colors, first match wins: overlaps another event = warn; subject has "prep", "focus" or "deep work" = danger; user organized it (response Organizer or None) and the location is not a Teams, Zoom, Meet, Webex or GoTo link = muted (self task); everything else = accent.
- Follows the app theme, with light colors as the fallback for exports and prints. Print hides the tabs, toggles and buttons.
- **"Get pre-meeting brief"** appears in a selected meeting's details only when the page can send to the chat (`window.fortiagent.canSendMessage()` resolves true). It sends one message: the line `/pre-meeting-brief Pre-meeting brief for this meeting:` (the slash command runs the pre-meeting-brief skill) and then a one-line `{"focus_event":{...}}` JSON object built with `JSON.stringify` from that meeting's row (id, subject, start, end, timezone, type, organizer name and email, my_rsvp, location, online_meeting_url). `attendees`, `body` and `web_link` are `null` because the calendar list does not return them; the pre-meeting-brief skill fetches them by id. The Artifacts library and exported files show no button.

## Constraints
- Read-only against Outlook. Never create, modify, or decline events from this skill.
- Only the signed-in user's own calendar.
- If asked for mock data, say the values are examples.
