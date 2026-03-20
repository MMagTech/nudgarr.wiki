# Filters

The Filters tab lets you exclude items from sweeps by tag or quality profile, configured independently per instance. Items matching an excluded tag or profile are silently skipped — they never consume a search slot.

---

## What it does

Tag and profile filters give you fine-grained control over what Nudgarr searches. Common uses:

- Exclude a `4K-Only` tag from your standard Radarr instance so Nudgarr doesn't search for 4K versions there
- Exclude an `Ultra-HD` quality profile from a Sonarr instance that your indexer doesn't support well
- Prevent specific library segments from being upgraded automatically while leaving the rest active

Filters apply to both Cutoff Unmet and Backlog sweeps. A filtered item is removed from the pipeline after title exclusions and before cooldown — it is completely invisible to the search engine for that run.

---

## Where filters sit in the sweep pipeline

1. Fetch Cutoff Unmet list
2. Apply title exclusions
3. **Apply tag and profile filters** ← this step
4. Skip Queued
5. Apply cooldown
6. Pick items
7. Search

---

## Setting up filters

### Desktop

1. Open the **Filters** tab (between Settings and Sweep)
2. The tab shows a two-column grid — Radarr instances on the left (blue), Sonarr on the right (green)
3. If you have multiple instances of the same app type, use the instance selector dropdown at the top of each card to switch between them
4. Click **Load Tags & Profiles** to fetch the current tags and quality profiles live from that instance
5. Select any tags or profiles you want to exclude — selected items appear as pills above the list
6. Click **Apply** on the card to save

Each card has an independent Apply — changes on the Radarr card do not affect the Sonarr card.

**Pending changes:** If you navigate away from the Filters tab with unsaved changes, a proceed/cancel dialog appears. Changes are not saved until you click Apply.

### Landscape mobile

The Filters tab appears as the fourth nav item (⊘) in the landscape bottom rail.

1. Tap an instance in the left rail to select it — a filter count chip shows how many filters are active
2. The right panel shows Filtered Tags and Filtered Quality Profiles in a two-column grid
3. Tap **Load / Refresh** to fetch current tags and profiles from the instance
4. Select items to exclude
5. Tap **Apply** in the footer — an amber save dot confirms the save

---

## Refreshing tags and profiles

Tags and profiles are fetched live from each arr instance — they are not cached permanently. If you add a new tag or profile in Radarr or Sonarr, click **Load / Refresh** on the relevant card to pull the updated list. Previously saved filter selections are preserved across refreshes.

---

## Instances with no tags

If an instance has no tags configured in Radarr or Sonarr, the tags section shows a "No tags configured" message. Profile filtering still works normally.

---

## Disabled instances

Disabled instances appear in the Filters tab in a read-only state showing their last saved filter configuration. Filters are preserved when an instance is disabled and reactivate automatically when the instance is re-enabled.

---

## Sweep logging

When an item is skipped due to a tag or profile filter, Nudgarr logs it at DEBUG level:

```
skipped_tag: Dune: Part Two (tag=4K-Only)
skipped_profile: The Bear S03E01 (profile=Ultra-HD)
```

Each sweep also logs aggregate counts at INFO level:

```
skipped_tag=2 skipped_profile=1
```

Set Log Level to DEBUG in the Advanced tab to see per-item filter log lines.

---

## Storage

Filter selections are saved as `sweep_filters` on the instance config object in `/config/nudgarr-config.json`. They persist across page refreshes and container restarts.
