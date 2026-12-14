# subject-tracking-current-historic-map

Maps each subject in an EarthRanger subject group with its tracks from the chosen time range on top of its tracks from a historic period just before it. Current tracks are drawn on top of historic tracks by default; a checkbox on the form swaps that. Historic tracks are grey. By default all subjects share one map, with their current tracks in one colour (blue); group by subject name to get one map per subject, with each subject's current tracks in its EarthRanger colour. Both colours can be changed on the form.

![Historic and current tracks map (Sample EarthRanger data)](resources/thumbnail.png)

*Salif Keita, a bull elephant in Mali's Gourma, from a run against the Sample EarthRanger, which replays his published track: one month in blue over the month before in grey.*

## What it does

| Step | What it does |
|---|---|
| **Set Workflow Details** | Add information that will help to differentiate this workflow from another. |
| **Set Groupers** | Shows all subjects on one map by default, or one map per subject when **Group by** has a Subject Name entry. |
| **Connect to EarthRanger** | The EarthRanger site to read from. |
| **Set Time Range** | Choose the period of time to analyze. |
| **Trajectory Segment Filter** | The length, duration and speed limits a track segment must be within to be kept. |
| **Get Trajectory Segment Filter** | Passes those limits to both trajectory steps. |
| **Subject Group** | The subject group to map. |
| **BaseMap URLs** | Tile layers drawn under the tracks. |
| **Current Subject Group Observations** | Get observations for a subject group from EarthRanger. |
| **Comparison Period** | The earlier period whose tracks are drawn as comparison tracks. It ends where the current time range starts and, by default, is the same length. |
| **Process Current Relocations** | Cleans the current period's fixes and drops known bad coordinates. |
| **Previous Subject Group Observations** | Get observations for a subject group from EarthRanger. |
| **Current Relocations to Trajectories** | Joins the current fixes into track segments, using the Trajectory Segment Filter settings. |
| **Process Previous Relocations** | Cleans the previous period's fixes and drops known bad coordinates. |
| **Persist Previous Relocations** | Persist dataframe to a file or cloud storage object. |
| **Persist Current Relocations** | Persist dataframe to a file or cloud storage object. |
| **Map Columns** | Maps and transforms the columns of a DataFrame based on the provided parameters. The order of the operations is as follows: drop columns, retain/reorder columns, and rename columns. |
| **Previous Relocations to Trajectories** | Joins the previous fixes into track segments, using the same Trajectory Segment Filter settings as the current tracks. |
| **Persist Current Trajectories** | Persist dataframe to a file or cloud storage object. |
| **Current Duration Status** | Labels every current row *Current Tracks* (`duration_status`), the label the legend shows. |
| **Map Columns** | Maps and transforms the columns of a DataFrame based on the provided parameters. The order of the operations is as follows: drop columns, retain/reorder columns, and rename columns. |
| **Persist Previous Trajectories** | Persist dataframe to a file or cloud storage object. |
| **Previous Duration Status** | Labels every historic row *Historic Tracks*. |
| **Previous Layer Order**, **Current Layer Order** | Marks historic rows 1 and current rows 2 in a `layer_order` column, which Track Layering sorts on. |
| **Concatenate Current and Previous Dataframes** | Stacks the historic and current tracks into one table. A period with no tracks is left out. |
| **Add Temporal Index** | Indexes the tracks by segment start time. |
| **Split Groups** | One table of tracks per map: all subjects together, or one per subject. |
| **Track Colors** | Colours the tracks: historic tracks in the Historic Tracks Color; current tracks in each subject's EarthRanger colour when there's one map per subject, otherwise in the Current Tracks Color. |
| **Track Layering** | Orders the rows so the chosen tracks are drawn on top where they overlap: current tracks by default, historic tracks when **Current tracks on top** is unticked. |
| **Subset Columns** | Keeps only the columns the map needs. |
| **Persist Tracks for Map** | Saves each map's tracks as GeoArrow parquet for the map to load. |
| **Combine Tracks and Data URL** | Pairs each map's tracks with their saved file. |
| **Create Path Layer** | Creates a GeoArrow path layer that draws the saved tracks. |
| **Compute View State From Gdf** | Zooms each map to its subject's tracks. |
| **Groupbykey** | Pairs each subject's path layer with its view state. |
| **Draw Current Previous Map** | Creates a map based on the provided layer definitions and configuration. |
| **Create Map Widget Single View** | Create a map widget with a single view. |
| **Merge Widget Views** | Combines the per-subject maps into one Movement Tracks widget, so the subject filter switches between them. |
| **Gather Dashboard** | Collects the map widgets into the dashboard. |

## Requirements

- Access to a **EarthRanger** data source, set up as a connection

---

## 1. Load the Workflow

In the workflow runner, add a new template using this repository's URL. Once added, select
**subject-tracking-current-historic-map** from the available templates list to load it.

---

## 2. Configure the Workflow

You'll be prompted to fill in the following parameters before running.

### Set Workflow Details

| Field | Description | Default |
|---|---|---|
| Workflow Name *(required)* |  | — |
| Workflow Description |  | — |

### Set Groupers

| Field | Description | Default |
|---|---|---|
| Group by | Add a **Category → Subject Name** entry to split the dashboard into one map per subject. Leave it empty to show all subjects on a single map. Subject Name is the only grouping offered. | empty (all subjects on one map) |

### Connect to EarthRanger

| Field | Description | Default |
|---|---|---|
| Data source *(required)* | Select one of your configured data sources. | — |

### Set Time Range

| Field | Description | Default |
|---|---|---|
| Since *(required)* | The start of the current period. | — |
| Until *(required)* | The end of the current period. | — |
| Timezone |  | — |

### Trajectory Segment Filter

Applies to both the current and the historic tracks.

| Field | Description | Default |
|---|---|---|
| Minimum Segment Length (Meters) | Shorter segments are dropped. Advanced. | `0.001` |
| Maximum Segment Length (Meters) | Longer segments are dropped. Advanced. | `5000` |
| Minimum Segment Duration (Seconds) | Shorter segments are dropped. Advanced. | `1` |
| Maximum Segment Duration (Seconds) | Longer segments (gaps between fixes) are dropped. Advanced. | `21600` (6 hours) |
| Minimum Segment Speed (Kilometers per Hour) | Slower segments are dropped. Advanced. | `0.01` |
| Maximum Segment Speed (Kilometers per Hour) | Faster segments are dropped. Advanced. | `9.0` |

### Subject Group

| Field | Description | Default |
|---|---|---|
| Subject Group Name *(required)* | The EarthRanger subject group to map, picked from a drop-down of the subject groups on the data source chosen under **Connect to EarthRanger**. | — |

### BaseMap URLs

| Field | Description | Default |
|---|---|---|
| Base maps | Tile layers to draw under the tracks. The first layer in the list is the bottommost. | Studio's default layers |

### Comparison Period

| Field | Description | Default |
|---|---|---|
| Comparison Period Length *(required)* | How far back the comparison period starts. It always ends where the current time range starts. **Preset**: *Same as current period*, *1 month back*, *3 months back*, *6 months back* or *1 year back*. **Custom**: any number of years, months, weeks, days, hours, minutes and seconds. **Calendar**: an exact start date. | Preset, `Same as current period` |

### Track Colors

| Field | Description | Default |
|---|---|---|
| Use subject colors for current tracks | Colour each subject's current tracks with its EarthRanger colour. Applies only when **Group by** has a Subject Name entry (one map per subject). On one map for the whole group the legend has a single *Current Tracks* entry, so every subject's current tracks use the Current Tracks Color instead. | ticked |
| Historic Tracks Color *(required)* | Colour of the tracks from the historic period. | `#a9a9a9` (grey) |
| Current Tracks Color | Colour of the current tracks on one map for the whole group, or when **Use subject colors for current tracks** is unticked. Also used for a subject with no colour set in EarthRanger. | `#6495ed` (blue) |

### Track Layering

| Field | Description | Default |
|---|---|---|
| Current tracks on top | Draw current tracks over historic tracks where they overlap. Untick to draw historic tracks on top. | ticked |

---

## Developing

The run form is set in `spec.yaml`:

- **Set Groupers** is on the form, limited to the default *All* (an empty list) or **Category → Subject
  Name**: `groupers.properties.groupers.items.anyOf` offers a single Category option whose `index_name` is
  `subject_name`. Grouping by subject splits **Split Groups** and every step after it into one map per
  subject; without it there's one map for the whole group.
- `rjsf-overrides` turns the **Subject Group** field (*Var*) into a *Subject Group Name* drop-down: the
  `EarthRangerEnumResolver` transform fills it with the subject groups of the data source picked under
  **Connect to EarthRanger** (`depends_on: properties.er_connection.properties.data_source.properties.name`).
  Inside a task group the override key is `<group title>.properties.<step id>`, so it is
  `Subject Group.properties.subject_group_name.properties.var`.
- `rjsf-overrides` also titles and describes the **Comparison Period** step and defaults its length to the
  *Same as current period* preset: `previous_time_range.properties.offset.default` picks the Preset option,
  and `$defs: PresetPreviousPeriod.properties.preset.default` sets the preset inside it.
- **Track Colors** is a task group of two steps. `use_subject_colors` (`enable_when_grouped_by`, ext-custom)
  holds the **Use subject colors for current tracks** checkbox (`enabled`) and passes it on only when the
  groupers include `subject_name`; with no grouper it returns `false`. Its result feeds
  `status_color_columns` (`add_status_color_columns`) as `use_hex_column_for_current`, so with one map for
  the whole group every current track gets the Current Tracks Color and matches the legend's single
  *Current Tracks* entry. `rjsf-overrides` titles the checkbox and turns the other two fields into colour
  pickers (`format: color`); inside the group the keys are
  `Track Colors.properties.<step id>.properties.<field>`. `previous_color_hex` has no default in the task,
  so `test-cases.yaml` sets it.
- **Track Layering** (`sort_values_by_status`) puts `ascending` on the form as the **Current tracks on top**
  checkbox (`sort_values_by_status.properties.ascending`). Rows draw in order, so the rows sorted last end up
  on top. The step sorts on `layer_order`, set to `1` for historic rows and `2` for current rows by the
  **Previous/Current Layer Order** steps, so ascending puts the current rows last, on top. That matches
  `sort_values`' own default (`true`), so a run that leaves the setting out still draws current tracks on
  top. The order no longer depends on the *Current Tracks* / *Historic Tracks* labels.
- **Trajectory Segment Filter** (`segment_filter`) is the platform's `set_traj_filters` with the bounding box,
  point filter and per-type overrides fixed in `partial`, so only the segment limits are on the form.
  The platform's own defaults (100 km, 48 h, 500 km/h) are far looser than this workflow's, so
  `rjsf-overrides` sets the form defaults to 5 km, 6 h and 9 km/h, and every case in `test-cases.yaml` sets
  them too (a run that leaves the field out gets the platform's defaults).
- Both periods are joined into tracks with those limits (`${{ workflow.segment_filter_value.return }}`, from
  `get_segment_filter`), so they're filtered the same way. `set_traj_filters` and `get_segment_filter` are
  referenced by full module path because ext-custom has tasks with the same names.
- **BaseMap URLs** and **Comparison Period** have no fixed values in the spec, so they're on the form for each
  run.

```bash
# recompile spec.yaml (first time: --install; after that: --update, which bumps VERSION.yaml)
./dev/recompile.sh --update
```

### Testing

Every case in `test-cases.yaml` except `wildlife-dynamics` runs with mock IO, so CI needs no data-source secrets: the io-tagged
`get_subjectgroup_observations` returns the platform's packaged example fixture for both the current
and the historic fetch. The mock ignores the time range and the connection, so the historic and current
tracks are the same in these runs.

| Case | What it covers |
|---|---|
| `designer-run` | the values used with ▶ Run in the designer: Lions, form defaults, one map for all subjects |
| `base` | every field at its form default, so one map for all subjects |
| `single-current-color` | one picked colour for all current tracks, a non-default historic colour, *3 months back*, grouped by subject name |
| `subject-colors-per-subject` | grouped by subject name with subject colours on: each map's current tracks in that subject's colour |
| `wildlife-dynamics` | live run on the Wildlife Dynamics test instance: Martial Eagles, 1–14 August 2026 against the 14 days before, so the two periods really differ. Needs that connection's login, so CI skips it (`local_only`) |

```bash
# run every case, as CI does
pixi run --manifest-path pixi.toml -e default bash dev/pytest-cli.sh subject-tracking-current-historic-map --all --skip-setup

# the live case: its login goes in environment variables whose names keep the connection's space, so
# `export` can't set them; EcoBench's run of it, or `env 'ECOSCOPE_WORKFLOWS__CONNECTIONS__EARTHRANGER__WILDLIFE DYNAMICS__SERVER=…' …`
pixi run --manifest-path pixi.toml -e default bash dev/pytest-cli.sh subject-tracking-current-historic-map --case wildlife-dynamics --skip-setup
```

Results land in `/tmp/workflow-test-results/subject-tracking-current-historic-map/<case>/`.

The thumbnail (`resources/thumbnail.png`) comes from a live run against the local Sample EarthRanger:
the **Gourma Elephants** group, November 2025, the same length before as the historic period, one map,
"Use subject colors for current tracks" unticked. That group is not made up: the Sample EarthRanger
replays the published track of Salif Keita, a bull elephant collared by Save the Elephants in Mali
(Wall et al. 2014), moved forward to current dates.

Documentation: [docs/index.html](docs/index.html).
