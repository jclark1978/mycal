# MyCal

Skills that show your Outlook calendar in FortiAgent.

| Folder | Skill | Output |
|---|---|---|
| `mycal-artifact/` | MyCal Artifact (`/mycal-artifact`) | A page artifact titled "My Calendar", with day tabs, Meetings / Free time / Timeline views and a "Brief me on this meeting" button |

## How MyCal Artifact loads its page

The artifact page (`mycal-artifact/references/calendar-page.html`) is about 10 KB. Having the agent re-type it into a tool call took about 19 seconds per run. Instead, the skill runs one fixed `node` command that:

1. Uses the cached copy in `~/.fortiagent/skill-cache/mycal-artifact/<version>/` if its SHA-256 matches.
2. Otherwise downloads it from this repo's release branch (Node `fetch`, then `curl`), checks the SHA-256, and caches it.
3. Copies it to `out/calendar-page.html` and prints `MYCAL OK from=<cache|github> <path>`.

The agent then passes that path to `write_artifact_file` as `source`, so the page never goes through the model. If both copies fail, it prints `MYCAL NEED` and the agent loads the page through the skill tool, as before.

## Releases

Each release is pinned to a branch named `mycal-artifact-v<version>`. Never change a released branch.

To release a new version:
1. Change the files under `mycal-artifact/`.
2. If `calendar-page.html` changed: bump its `MYCAL-ARTIFACT` marker, then update the SHA-256 (`H`), the branch in the URL (`U`) and the cache folder version in the prep command in `SKILL.md`.
3. Push `main`, then push a new `mycal-artifact-v<version>` branch.
4. Package for FortiAgent from the repo root: `COPYFILE_DISABLE=1 tar --exclude='._*' -czf mycal-artifact-v<version>.tgz mycal-artifact`

Do not request a raw.githubusercontent.com URL before the file is pushed. A miss gets cached for several minutes.
