# Intel

The Intel tab is a read-only lifetime performance dashboard built from hard facts in the database. No scoring, no assumptions, nothing that depends on how you have Nudgarr configured. All numbers are derived directly from what Nudgarr has actually done.

---

## Getting here

Open the **Intel** panel in the sidebar, in the Monitor group between Library and Instances.

---

## Cold start

On a fresh install, or after a Reset Intel, Intel shows a building state until enough data has accumulated. The threshold is **25 confirmed imports** or **50 completed sweep runs** across all instances, whichever comes first. All cards display once either threshold is met.

---

## Import Summary

Lifetime confirmed import activity across all pipelines and instances.

**Headline numbers**

| Metric | What it shows |
|--------|---------------|
| **Avg Turnaround** | Average time from Nudgarr's first search for an item to confirmed import, displayed in human-readable units (30m, 3h, 1d 12h, 8d etc). |
| **Searches per Import** | Average number of searches it took to produce a confirmed import. |
| **Quality Upgrades Confirmed** | Total confirmed quality upgrade events. Items that were already imported and later found at a higher quality. Excludes first-time acquisitions. |

**Breakdown table**

Shows imports, searches, and conversion rate per pipeline. Conversion rate is confirmed imports divided by total searches for that pipeline.

Pipelines that are currently disabled show their historic data dimmed with a Disabled pill. Pipelines that were never enabled show zeros.

---

## Instance Performance

Lifetime counts per instance. All numbers reflect activity since Nudgarr was first set up.

| Column | What it shows |
|--------|---------------|
| **Sweep Runs** | Total sweep runs recorded for this instance. |
| **Total Searched** | Cumulative items searched across all runs. |
| **Confirmed Imports** | Titles confirmed imported at least once for this instance. Protected -- survives Clear History. |
| **Avg Turnaround** | Average time from first search to confirmed import for this instance. Protected -- survives Clear History. |

Instances that are currently disabled show their historic counts dimmed with a Disabled pill and a grey dot. Data accumulates again if the instance is re-enabled.

---

## Upgrade History

Shows how many titles were imported once versus improved after the initial import, plus the most common quality upgrade paths across your library.

| Metric | What it shows |
|--------|---------------|
| **Imported Once** | Titles Nudgarr confirmed imported for the first time, regardless of how many searches it took. |
| **Upgraded** | Titles that later received a second confirmed import at a higher quality. Reflects Cutoff Unmet and CF Score activity -- Backlog handles missing content and cannot produce upgrades. |

Up to three most common upgrade paths are shown (e.g. WEBDL-1080p to Bluray-1080p, 184 times).

---

## CF Score Health

Live stats from the CF Score index. This card is only visible when CF Score is enabled.

| Metric | What it shows |
|--------|---------------|
| **Total Indexed** | Monitored items currently in the CF Score index. |
| **Below Cutoff** | Items where the current CF score is below the quality profile cutoff. |
| **% of Index** | Percentage of indexed items that are below cutoff. |
| **Avg Gap** | Average difference between cutoff score and current score across below-cutoff items. |
| **Worst Gap** | The largest single score gap in the index. |
| **App Split** | Below-cutoff count broken down by Radarr and Sonarr. |
| **Last Synced** | Timestamp of the most recent successful sync. |

These numbers are live queries from the CF Score index and are not part of the protected Intel aggregate. Reset Intel has no effect on this card. Numbers update after each Scan Library run.

---

## Exclusion Intel

Lifetime summary of exclusion activity.

| Metric | What it shows |
|--------|---------------|
| **Total Exclusions** | Current count of all exclusion rows, manual and auto combined. |
| **Auto this month** | Count of auto-exclusions added since the first of the current calendar month (UTC). Resets naturally each month without deleting data. |
| **Manual / Auto split** | Breakdown by how exclusions were added, shown as counts and percentages. |
| **Titles cycled through exclusions** | Titles that were excluded and later unexcluded at least once. Counts both manual and auto cycles. |
| **Unexcluded titles later imported** | Titles that were excluded, given a second chance via unexclude, and later confirmed imported. |

When auto-exclusions are disabled a notice appears in place of the auto count.

---

## Data persistence

Intel is designed to survive the operations that erase other data.

| Operation | Effect on Intel |
|-----------|-----------------|
| **Clear History** | No effect on Intel data |
| **Clear Imports** | No effect on Intel data |
| **State Retention pruning** | No effect on Intel data |
| **Reset Intel** (Intel tab) | Clears the Intel aggregate and exclusion event history. CF Score Health is not affected -- it reads live from the index. |

---

## Reset Intel

The **Reset Intel** button is at the bottom of the Intel tab. It clears the lifetime aggregate to zero and deletes all exclusion event history. CF Score Health is unaffected since it is a live query. Intel data begins accumulating again immediately on the next sweep. A confirmation dialog appears before the action runs.

This does not affect search history, confirmed imports, exclusions, or any other data.
