# FAQ & Troubleshooting

---

## General

### Does Nudgarr replace Radarr or Sonarr?

No. Nudgarr sits alongside them and triggers searches via their existing APIs. It does not manage your library, rename files, or handle downloads — that's still entirely handled by your arr apps and download client.

### Will Nudgarr search everything in my library every run?

No. Each sweep searches up to the configured **Max per Run** cap, and items that were searched recently are skipped due to the cooldown. By default, each run searches at most 1 Cutoff Unmet movie and 1 Cutoff Unmet episode across all instances, with a 48-hour cooldown preventing the same item from being re-searched within that window.

### Nudgarr isn't running sweeps automatically

Make sure **Automatic Sweeps** is toggled on in Settings. By default it is off — Nudgarr is configured for manual-only operation until you explicitly enable the scheduler. Once enabled, the first sweep fires at the next cron trigger, not immediately.

### The run light went green but I don't see new searches in History

History writes happen during the sweep. If nothing appears, it is likely that all eligible items were filtered out — either on cooldown, already queued, or excluded. Check the Sweep tab stats for **On Cooldown** and **Queued** counts to see where items were filtered.

---

## Instances

### My instance shows a red health indicator

Nudgarr could not reach the instance during the last sweep. Common causes:

- The URL is wrong or contains a trailing path that shouldn't be there (e.g. `/radarr` when the instance is at the root)
- The API key is incorrect or has been rotated
- The arr app is down or unreachable from the Nudgarr container
- A network or firewall rule is blocking the connection

Check **Settings → Instances**, edit the affected instance, and verify the URL and API key. The URL should be the base URL only — e.g. `http://192.168.1.10:7878` with no trailing slash or path.

### Can I add the same Radarr instance twice?

You can, but it isn't useful — Nudgarr will process it twice per sweep, potentially searching the same items from two passes. Use multiple instances when you have genuinely separate arr installs (e.g. a main library and a 4K library).

### I enabled Per-Instance Overrides but my instances still seem to use the same settings

Overrides only take effect once you Apply them on each instance. Open the **Overrides** tab on desktop or rotate to landscape on mobile, select the instance, set your values, and click **Apply**.

### I disabled an instance but Nudgarr still searches it

Disabled instances are skipped in sweeps and health checks. Check the toggle state in the Instances tab. If the toggle appears on but the instance should be disabled, try toggling it off and saving again.

---

## Searching

### Why is Nudgarr only searching 1 item per run?

The defaults are intentionally conservative (1 movie, 1 episode, 48-hour cooldown). This is safe for any indexer. Increase **Max per Run** in Settings to search more per sweep.

### Items keep appearing in History but nothing is downloading

Nudgarr can only trigger the search — whether a result is found and grabbed depends on your indexers, Radarr/Sonarr's quality profiles, and your download client. If searches are being triggered but nothing downloads, the issue is upstream of Nudgarr. Check the arr app's search logs for the relevant titles.

### The same item keeps getting searched every run

If an item appears repeatedly in History with short gaps between searches, cooldown may not be working correctly. Verify that **Cooldown (hours)** is set to a non-zero value in Settings. The default is 48 hours.

### Skip Queued doesn't seem to be working

Skip Queued is always on and requires no configuration. If a queued item appears to have been searched, check whether it was queued at the time of the sweep — items added to the queue after a sweep starts are not retroactively skipped.

---

## Imports

### The Imports tab is empty

The import check runs on its own independent timer (default: every 120 minutes). It may not have fired yet after installation. You can also check whether Nudgarr has had enough time to search items and for those items to be downloaded — the import check only records confirmed imports of previously searched items.

### Turnaround time shows a very large value

Turnaround is measured from `first_searched_ts` — the first time Nudgarr ever searched that item — to the confirmed import. If you imported an item a long time after Nudgarr first searched it (e.g. an item that sat waiting for a release), the turnaround will reflect that full duration.

### An item shows ×2 or ×3 in the Imports tab

This means the same item has been imported more than once — typically an upgrade from a lower quality to a higher quality after the initial grab. The counter increments on each confirmed import of the same item.

---

## Data and storage

### Can I back up my Nudgarr data?

Yes — back up `/config/nudgarr.db` (SQLite database) and `/config/nudgarr-config.json`. These two files contain everything: settings, history, exclusions, stats, and app state.

### My config was reset / I lost my settings

If the container cannot parse the config file on startup, it falls back to defaults. Check the container logs (`docker logs nudgarr`) for validation errors. The original file is left in place — you can inspect it and correct any invalid values manually.

### How do I reset Nudgarr completely?

Stop the container, delete `/config/nudgarr-config.json` and `/config/nudgarr.db`, then restart. Nudgarr will re-run the first-run onboarding flow.

---

## Instances

### I deleted an instance but its history is still showing

Deleting an instance removes it from sweeps and health checks but does not remove its historical data. Search history and confirmed imports are kept in the database. To remove the data, use **Clear History** and **Clear Imports** in the Advanced tab for a clean slate.

---

## Intel

### The Library Score says "Building…"

This is expected on a fresh install or after a Reset Intel. The score waits until 10 confirmed imports or 30 completed sweep runs have accumulated before calculating. All other Intel cards still display data where available during this period — only the score itself holds back.

### My Intel data looks wrong after Clear History or Clear Stats

Intel data is stored in a protected aggregate that is not touched by Clear History or Clear Stats. If the numbers look unexpected after a clear, the Intel aggregate still holds the accumulated data from before the clear — which is the correct behaviour. The live tables (search history, stat entries) and the Intel aggregate will now be out of sync for metrics like success rate that compare both. This is expected and will rebalance over time as data re-accumulates.

If you want a fully clean slate for both, use **Advanced → Danger Zone → Reset Intel** after clearing history and stats.

### The Calibration Signal says "not enough cycles yet"

The calibration signal requires a full exclude-then-unexclude-then-import cycle to have occurred at least a few times before it can produce a meaningful result. If auto-exclusion has been running but the unexclude window has not yet fired (or thresholds are set to 0 so auto-unexclude never runs), there will be no completed cycles in the data yet. Give it time — the signal improves as cycles accumulate.

### Stuck Items shows N/A

This means both auto-exclusion thresholds (movies and shows) are set to 0, which disables auto-exclusion entirely. Stuck items are defined relative to your threshold — without a threshold, the concept of "stuck" has no reference point. Enable auto-exclusion thresholds in Advanced → page 2 to surface stuck items.

### How do I reset all Intel data?

Open **Advanced → Danger Zone → Reset Intel**. A confirmation dialog describes exactly what will be cleared before the action runs. Intel data begins accumulating again immediately on the next sweep. This does not affect search history, confirmed imports, exclusions, or sweep lifetime counters.

### Does Intel work if I have multiple instances?

Yes. All metrics aggregate across all instances by default. The Instance Performance table and Sweep Efficiency card break results down per instance so you can compare them directly. The Library Age vs Success chart and Quality Iteration cards combine data across all instances.

---

## Maintenance Window

### Nudgarr swept during my maintenance window

Check that at least one day of the week is selected in the maintenance window configuration. If no days are selected, the window has no effect even when the toggle is on. Also confirm the start and end times are in 24-hour HH:MM format and that the `TZ` environment variable is set correctly so the container clock matches your local time.

### My maintenance window spans midnight but sweeps still fire overnight

Overnight ranges are supported — a window from 23:00 to 07:00 stays active until 07:00 the following morning. Check that both times are set correctly and that the days selected include the day the sweep is firing on. The hint line beneath the time inputs in Settings will confirm the window is being interpreted correctly.

### Does the maintenance window affect Run Now?

No. Run Now always fires immediately regardless of the maintenance window. Suppression applies only to cron-triggered sweeps.

---

## Auto-Exclusion

### Auto-exclusion isn't triggering when I expect it to

Auto-exclusion runs inside the import check loop, not during the sweep itself. This means a title will not be evaluated for auto-exclusion until the import check interval elapses after the sweep that pushed it over the threshold.

If your import check interval is longer than your cron schedule, a title could be searched multiple times across several sweeps before the import check fires and evaluates it. For example, with a cron every 60 minutes and an import check interval of 120 minutes, a title could accumulate two or more searches before auto-exclusion has a chance to run.

To keep auto-exclusion responsive, set your import check interval equal to or shorter than your cron schedule. With matching intervals, auto-exclusion will evaluate titles within one cron cycle of the threshold being reached. The import check interval is in **Advanced → Import Check Interval (minutes)**.

### A title was auto-excluded but it did download successfully

This is a timing edge case. The auto-exclusion check runs at the end of the import check cycle and evaluates titles that have no confirmed import at that moment. If a title was grabbed and imported within the current import check window — i.e. it downloaded after the last import check but before the current one ran — the import will not yet be confirmed in the database when the auto-exclusion check fires. The title passes the "no confirmed import" condition and gets excluded.

This is not a bug. To recover: open the **Exclusions** tab (History → Excluded on mobile, or History tab with exclusions filter active on desktop), find the title, and click **Remove**. The search count resets to `0` automatically when removing an auto-excluded entry, so the title gets a clean slate and will not be immediately re-excluded.

Reducing the import check interval makes this window smaller and reduces the chance of it happening.

### How do I clear all auto-exclusions at once?

Open **Advanced** → Danger Zone and click **Reset Auto-Exclusions**. This removes all entries with `source=auto`. Manual exclusions are not affected. A confirmation dialog appears before the action runs.

### I upgraded and now Nudgarr shows the What's New modal

This is expected behaviour. The What's New modal appears once after an upgrade when the version has changed. It can be dismissed and will not appear again until the next version.

### Why did the UI stop working after upgrading?

Try a hard refresh (Ctrl+Shift+R / Cmd+Shift+R). From v4.1.0 onwards, all static file URLs include a version query string (e.g. `ui-core.js?v=4.1.0`) so browsers automatically fetch fresh JS and CSS on upgrade without needing a manual cache clear. If you are upgrading from a version before v4.1.0, a one-time hard refresh may be needed.

If the UI is still broken after a hard refresh, check the container logs (`docker logs nudgarr`) for startup errors.

### I upgraded from v3.0.0 and my history is missing

This migration ran automatically when upgrading to v3.1.0 or v3.2.0. If you are running v4.0.0 and arrived here from a pre-v3.1.0 install without going through v3.2.0 first, the migration code is no longer present — you will need to start fresh or restore from a backup. Upgrades from pre-v3.1.0 installs should go via v3.2.0 before upgrading to v4.0.0.
