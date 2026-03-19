# Tag & Quality Profile Filters

The Filters feature lets you exclude items from sweep by tag or quality profile, configured independently per instance. Items matching an excluded tag or profile are silently skipped — they never consume a search slot.

---

## What this is for

Tags and quality profiles in Radarr and Sonarr are a powerful way to segment your library. Filters lets Nudgarr respect that segmentation.

Common use cases:

- **Manual sourcing** — tag items you prefer to source yourself (e.g. `manual`, `hold`) so Nudgarr never touches them
- **Profile exclusion** — exclude a high-end profile like `Remux-2160p` where you're happy to wait for RSS rather than nudging
- **Anime separation** — if your anime Sonarr instance uses a tag to mark shows handled by a separate workflow, exclude that tag so Nudgarr doesn't interfere
- **4K libraries** — on a dedicated 4K Radarr instance, exclude profiles you don't want Nudgarr to upgrade automatically

---

## How it works

Filters are applied in the sweep pipeline after title exclusions and before cooldown. The order matters — filtered items are removed from the pool entirely before any slot counting happens.

For each instance, Nudgarr reads the `excluded_tags` and `excluded_profiles` from the instance's saved config. During a sweep:

1. For each item in the cutoff unmet or backlog list, Nudgarr checks whether any of the item's tag IDs appear in the excluded tags set
2. If a tag matches, the item is skipped and a debug log line is written: `skipped_tag: The Dark Knight (tag=manual)`
3. Nudgarr then checks whether the item's quality profile ID appears in the excluded profiles set
4. If a profile matches, the item is skipped: `skipped_profile: The Dark Knight (profile=Remux-2160p)`
5. Items can match both — each match produces its own log line and increments the respective counter independently
6. After all filtering, the info log line for that instance includes the aggregate counts: `skipped_tag=2 skipped_profile=1`

Filtered items do not appear in History — they are removed before any record is written.

> **Sonarr note:** Tags and quality profiles live at the series level in Sonarr, not the episode level. Nudgarr reads them from the series map fetched at the start of each sweep — no extra API calls are made per episode.

---

## Configuring filters

### Desktop

1. Open the **Filters** tab (between Settings and Sweep in the main navigation)
2. For the Radarr or Sonarr box, select the instance from the dropdown (if you have multiple)
3. Click **Load Tags & Profiles** — Nudgarr fetches the current tags and profiles live from that instance
4. Click any tag or profile in the list to mark it as excluded — it appears as a pill above the list
5. Click the **×** on a pill to remove it from the excluded set
6. Use the search box to filter long lists
7. Click **Apply** to save — filters take effect on the next sweep

Each box saves independently. Applying Radarr filters does not affect Sonarr and vice versa. Switching instances within a box clears the loaded state for that box — load and apply per instance.

### Mobile (landscape)

1. Rotate to landscape to open the landscape nav
2. Tap **⊘ Filters** (fourth nav tab)
3. The left rail lists all configured instances — tap one to open its panel
4. Tap **Load** in the footer to fetch tags and profiles from that instance
5. Tap any tag or profile to toggle it excluded — pills appear above the list
6. Tap **Apply** in the footer to save — the amber save dot in the header confirms the write

---

## Disabled instances

If all instances of a kind are disabled, the Radarr or Sonarr box renders greyed out with an **All Instances Disabled** label. The last saved filters remain visible in read-only mode — no interaction is possible until an instance is re-enabled. Saved filters are preserved and reactivate automatically when the instance is re-enabled.

---

## How filters are stored

Filters are stored in the config file (`/config/nudgarr-config.json`) on the instance object:

```json
{
  "instances": {
    "radarr": [
      {
        "name": "Radarr Main",
        "sweep_filters": {
          "excluded_tags": [1, 3],
          "excluded_profiles": [6, 7]
        }
      }
    ]
  }
}
```

Tag and profile IDs are stored, not names — so if you rename a tag in Radarr or Sonarr, the filter continues to work without any change in Nudgarr. The UI resolves IDs to labels at load time by fetching from the live instance.

---

## Filters vs Exclusions

These two features are complementary but distinct.

| | Filters | Exclusions |
|---|---|---|
| **Scope** | Per instance | Global — all instances, both apps |
| **Match on** | Tag ID or quality profile ID | Title (case-insensitive string) |
| **Configured in** | Filters tab | History tab (⊘ icon) or Advanced tab |
| **Stored in** | Instance config object | SQLite database |
| **Appears in History** | No — removed before any record | Yes — past searches remain visible |
| **Use when** | You want to skip a category of content by how it's tagged or profiled | You want to permanently exclude a specific title |

---

## Relationship with Per-Instance Overrides

Filters and Per-Instance Overrides are independent features. Overrides control how Nudgarr searches (cooldown, caps, sample mode, backlog). Filters control what Nudgarr searches. Both can be configured on the same instance simultaneously.

Filters do not require Per-Instance Overrides to be enabled.
