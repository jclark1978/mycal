# MyCal

Skills that show your Outlook calendar in FortiAgent.

| Folder | Skill | Output |
|---|---|---|
| `mycal-artifact/` | MyCal Artifact (`/mycal-artifact`) | A page artifact titled "My Calendar", with day tabs, Meetings / Free time / Timeline views and a "Get pre-meeting brief" button (sends a `focus_event` JSON request to the Pre-Meeting Brief skill) |

## How MyCal Artifact loads its page

The artifact page (`mycal-artifact/references/calendar-page.html`) is about 10 KB. Having the agent re-type it into a tool call took about 19 seconds per run. Instead, the skill runs one fixed `node` command that:

1. Uses the cached copy in `~/.fortiagent/skill-cache/mycal-artifact/<version>/` if its SHA-256 matches.
2. Otherwise downloads it with `curl` from this repo's release branch, checks the SHA-256, and caches it. (Node `fetch` was dropped in v1.1.1: inside FortiAgent it walks the macOS system certificates and took about 15 s.)
3. Copies it to `out/calendar-page.html` and prints `MYCAL OK from=<cache|github> <path>`, then `MYCAL CACHE <hit|saved|error code> <cache folder>` for troubleshooting.

The agent then passes that path to `write_artifact_file` as `source`, so the page never goes through the model. If both copies fail, it prints `MYCAL NEED` and the agent loads the page through the skill tool, as before.

## Releases

Each release is pinned to a branch named `mycal-artifact-v<version>`. Never change a released branch.

To release a new version:
1. Change the files under `mycal-artifact/`.
2. If `calendar-page.html` changed: bump its `MYCAL-ARTIFACT` marker, then update the SHA-256 (`H`), the branch in the URL (`U`) and the cache folder version in the prep command in `SKILL.md`.
3. Push `main`, then push a new `mycal-artifact-v<version>` branch.
4. Package for FortiAgent from the repo root: `COPYFILE_DISABLE=1 tar --exclude='._*' -czf mycal-artifact-v<version>.tgz mycal-artifact`

Do not request a raw.githubusercontent.com URL before the file is pushed. A miss gets cached for several minutes.
