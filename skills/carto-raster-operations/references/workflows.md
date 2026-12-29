# Workflows nodes, chaining and troubleshooting

## Nodes

Group **Raster Operations**, BigQuery and Snowflake, one node per procedure; each runs the matching procedure and is available when the connection's Analytics Toolbox ships it (BigQuery 1.28.0, Snowflake 1.29.0). On a connection whose toolbox is older than that, the editor does not offer the nodes and shows a saved node as removed: update the toolbox or use another connection. Read a node's spec with `carto workflows components get <name> --connection <connection> --json` (or MCP `read_workflow_components`). If it isn't found, the organization doesn't have it enabled yet or the toolbox is older.

The frequent parameters are separate inputs. **Every other option goes in one optional JSON object, `customoptions` (title *Options*)**, as a text-area of advanced options: `{"overviews": "none", "output_nodata": 0}`. Every option of the procedure is reachable there. They are **added to the options of the fields and win over them** (`intersect_center` of Clip, `default_value` of Reclassify). Only the inputs that decide the output of the node stay as fields and are rejected in the JSON: `band` of Reclassify and Vectorize, and `band_names` of Stack.

| Component | Inputs | Procedure |
|---|---|---|
| `native.rasterclip` Clip Raster | `source`; `vector` (table) + `geo` (geography column); `intersect_center` (*Use pixel center*) | `RASTER_CLIP` |
| `native.rastermask` Mask Raster | `source`; `mask` (table); `operator` (`greater`, `greater_equal`, `less`, `less_equal`, `equal`, `not_equal`, `between`, `in`, `valid`; default `valid`); `maskband` (a band name of the mask, not a variable; optional when the mask has one band); `value` / `minvalue` + `maxvalue` / `values` | `RASTER_MASK` (builds `condition`) |
| `native.rasterfilter` Filter Raster | `source`; `band`; `operator` (as mask, without `valid`); `value` / `minvalue` + `maxvalue` / `values`; `action` (`keep` default, `remove`) | `RASTER_FILTER` (builds `condition`; `remove` wraps it in `not(...)`) |
| `native.rastermerge` Merge Rasters | `sourcea`, `sourceb` required, `sourcec`, `sourced` optional; `overlap_rule` (default `first`) | `RASTER_MERGE` |
| `native.rastersetnodata` Set Raster Nodata | `source`; `value` (a number, `NaN`, `Infinity`, `-Infinity`; non-finite for float bands only); advanced `more_values` (comma list) | `RASTER_SET_NODATA` |
| `native.rasterreplacenodata` Replace Raster Nodata | `source`; `replacement` (number) | `RASTER_REPLACE_NODATA` |
| `native.rasterreclassify` Reclassify Raster | `source`; `band`; `classes` (a JSON list: each class has a `value` and either `from` / `to` or `equals`, plus optional `label` and `color`); `default_value` | `RASTER_RECLASSIFY` |
| `native.rasterbands` Select Raster Bands | `source`; `bands` (several columns) | `RASTER_SELECT_BANDS` |
| `native.rasterstack` Stack Raster Bands | `sourcea` to `sourced`; `band_names` (comma list) | `RASTER_STACK` |
| `native.rastervectorize` Vectorize Raster | `source`; `band` (required when the raster has several bands); `max_pixels` goes in `customoptions` | `RASTER_VECTORIZE` |

- A raster whose bands are interleaved in one `pixels` column is read like any other: the band selectors list its bands (taken from its statistics columns), and the output has a column for each band.
- The band selectors take the names from the columns of the table, so an interleaved raster with no statistics columns (`<band>_count`, ...) is offered no band in the editor, and the components chained after it have an unknown band list. The procedures still read it; to select its bands, call the procedure with the band names from the raster metadata.
- The nodes check their inputs as you edit, before running: a band must exist in the connected raster. Reclassify and Vectorize take the band name as it is (1 to 280 characters, no backticks, backslashes or control characters). Select bands takes the exact name first and then the first one that differs only in case.
- In the Filter and Mask conditions a band whose name cannot be written in an expression (spaces, non-ASCII characters, an operator word) is written by position, `$a[N]` (1-based), which needs the connected raster's bands. A name is matched exactly first and then ignoring case; a name with no exact match that matches several bands differing only in letter case is refused (select one of them). Runs executed by the Workflows API read those columns from the warehouse before compiling, so the position form works there too; when the warehouse cannot describe a table, the run is refused with a message that the columns of the input could not be read, except where the SQL does not depend on them (a Filter condition on a plain band name is written as typed, with a warning); a name that needs the position is always refused.
- Merge needs the same number of bands in every input and, per band, the same type, scale, offset and nodata; the output names come from the first input. Stack checks the `band_names` rules (and, on BigQuery, the reserved column prefixes). Connect the rasters in order (A before B before C): a gap is reported.
- On Snowflake the text of a node cannot contain `$$` (options, class labels, expressions, variable values). A Reclassify list held in a variable whose value contains a backslash is refused on Snowflake: write the classes in the field instead.
- `bands` in **Options** (Filter, Mask, Set nodata, Replace nodata) lists the bands to process; the others are copied, so the output keeps all the bands. It is not a selection: use Select Raster Bands for that.
- Raster inputs are table sources (`ReadTable` with `data.type: "raster"` shows the raster in the Map tab; CLI 0.14.0 or later). Connect each node's `result` to the next node, or to `native.saveastable` to keep it.
- Differences from the SQL: the nodes build the `condition` for you (no free text), the numeric `value` fields accept numbers, variables and `+ - * /` only, and the `in` list takes at most 50 values.
- Clip on Snowflake: pick `geo` from the list, or type the column. The node writes the spelling the vector table stores (the exact name first, then the only column that matches ignoring case); type the name inside double quotes (`"MyCol"`) to ask for that exact letter case. When the table's columns are not known it quotes the typed name only if it needs it (spaces, symbols, a reserved word). A name with a backtick or a double quote is refused, except on Snowflake a name wrapped in double quotes (inner quotes doubled, no backticks). BigQuery always quotes the name as typed.
- Vectorize outputs a plain table (`geom`, `value`; upper case on Snowflake), not a raster: do not connect it to a raster input.
- Node anatomy and CLI limits: see `carto-create-workflow` and [carto-raster-algebra running.md](../../carto-raster-algebra/references/running.md) for a raster node example.
- Like `RASTER_ALGEBRA`, a node replaces its own output on every run; the SQL procedures never overwrite.

## Chaining recipes

Every step writes a new table, so name each one. Use `{"overviews": "none"}` on intermediate steps that only feed another step.

| Goal | Chain |
|---|---|
| Elevation above 1,000 m inside a region | `RASTER_CLIP` (AOI) then `RASTER_FILTER` (`'band_1 > 1000'`) |
| Land cover classes as polygons for one region | `RASTER_CLIP`, then `RASTER_RECLASSIFY` (group classes), then `RASTER_VECTORIZE` |
| Mosaic tiles, classify, polygons | `RASTER_MERGE` (`overlap_rule`), then `RASTER_RECLASSIFY`, then `RASTER_VECTORIZE` |
| Mosaic tiles that use different nodata | `RASTER_SET_NODATA` on each input (same value), then `RASTER_MERGE` |
| More than 4 rasters in a node | Chain merges: exact for `first`, `last`, `min`, `max` (and Stack); every input must declare the same nodata (the first merge of inputs with none writes the default nodata, which a later undeclared input does not match), and `sum` also needs zero offsets and every intermediate sum to fit the type and avoid the nodata; not for `mean` |
| Multi-band indices on a subset of bands | `RASTER_SELECT_BANDS`, then `carto-raster-algebra` |
| Combine two single-band rasters, then compute | `RASTER_STACK` (or pass both to `RASTER_ALGEBRA` directly), then `carto-raster-algebra` |
| Remove cloud pixels | `RASTER_MASK` with a cloud-free mask raster (`NULL` condition keeps valid mask pixels) |
| Treat 0 as no data and fill it | `RASTER_SET_NODATA` (`[0.0]`), then `RASTER_REPLACE_NODATA` |
| Large raster to polygons | `RASTER_CLIP` into areas, `RASTER_VECTORIZE` each (or raise `max_pixels`) |

## Troubleshooting

Show the user the error as is: it names the band, value or grid property at fault. Messages are paraphrased below.

| Symptom | What to do |
|---|---|
| "RaQuet v0.5.0 is required" | The input is a legacy or earlier raster: re-import it, then confirm `version` is `0.5.0` in its metadata row |
| Lossy / WebP / RGB image not supported | Re-import without the color tags (see `carto-raster-algebra`) |
| "Connect the rasters in order" | Connect Raster A first, then B, C, D with no gap |
| "The text cannot contain `$$`" (Snowflake) | Remove `$$` from the options, label, expression or variable |
| Block size error ("square block size, a power of two and divisible by 16") | Re-import the raster with 256x256 or 512x512 blocks |
| Grid mismatch (block size or native zoom differ) | Re-import all rasters with the same block size and `max_zoom`; there is no resampling |
| Output table already exists or is an input | Choose a new `output_table`; ask before dropping anything |
| Unknown option key | Fix the key named in the error; options are one JSON string or `NULL` |
| Result has no valid pixel, no table created | The condition, mask or area removed everything: check the values, the AOI and the band; check `apply_scale_offset` |
| `output_nodata -1 is not representable as uint8 ...` | Pick a value inside the range the error gives, or a wider `output_type` |
| Merge: inputs declare different nodata | Run `RASTER_SET_NODATA` on the inputs with the same value first (a value that no input band uses) |
| `Band 'b' ... has pixels equal to 255, the value used as nodata when the band declares none` (filter, mask, clip, merge) | Pass `output_nodata` with a value the band does not use, or declare a nodata first with `RASTER_SET_NODATA` |
| `Band 'b' (declared compression gzip): Tile payload ...` | The tile bytes of that band do not match the declared compression: re-import the raster |
| Merge: band count, type, scale or offset differ | Make the inputs agree: `RASTER_SELECT_BANDS`, or re-import |
| `overlap_rule` missing or invalid | Pass `first`, `last`, `min`, `max`, `mean` or `sum` |
| Reclassify / vectorize on a multi-band raster fails | Pass `{"band": "<name>"}`, or `RASTER_SELECT_BANDS` first |
| Stack: duplicate band names | Pass `{"band_names": [...]}`, one per output band |
| Clip: "area of interest has no polygon" or "returned no geometries" | `vector_query` needs a column `geom` with at least one non-NULL polygon |
| Clip keeps one extra row/column, or edge pixels differ from QGIS | Use `intersect_center: true`; densify long east-west edges |
| Clip with a large polygon returns the complement or nothing | BigQuery: `ST_GEOGFROMTEXT(wkt, oriented => TRUE)`; Snowflake: split the polygon into pieces smaller than a hemisphere |
| Vectorize: raster has more pixels than `max_pixels` | Clip into areas, or reclassify then vectorize in parts; raising `max_pixels` is at the user's risk |
| BigQuery `RASTER_SET_NODATA` type error on `[0]` | Use decimals: `[0.0]` |
| BigQuery `Invalid ... table name` | Table names allow letters, digits, underscores and dashes only |
| Filter `== 0.1` on float32 matches nothing | Use `between 0.0999 and 0.1001`, or reclassify |
| Workflows node missing in the palette | The organization does not have the nodes enabled yet: use the SQL procedure |
| A saved node shows as removed or unavailable | The connection's toolbox is older than the node needs (BigQuery 1.28.0, Snowflake 1.29.0): update it |
