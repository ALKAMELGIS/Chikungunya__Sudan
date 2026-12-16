# Chikungunya Outbreak — Kassala, Sudan (2018)

Weekly and daily suspected Chikungunya case-count data by locality (المنطقة) for Kassala State, Sudan, covering epidemiological weeks 30–45 of 2018 (late July – November 2018), compiled during the field GIS/surveillance support work carried out for this outbreak.

## Related published paper

This dataset relates to the outbreak documented in the following previously published paper:

> El Bushra HE, Habtewold BW, Al Gasseer N, Mohamed RE, Mohamednour SA, Abshar M, Al Magboul B. **Outbreak of Chikungunya Fever in Sudan, 2018–2019.** *Juniper Online Journal of Public Health (JOJPH)*, 4(3): 555644 (2019).
> DOI: [10.19080/JOJPH.2019.04.555644](https://doi.org/10.19080/JOJPH.2019.04.555644)
> Link: <https://juniperpublishers.com/jojph/JOJPH.MS.ID.555644.php>

That paper reports the full national outbreak picture (31 May 2018 – 30 March 2019, 48,763 cases, 99.7% concentrated in Kassala and Red Sea states). The data in this repository is locality-level surveillance detail for Kassala State for a subset of that period (epidemiological weeks 30–45, 2018), from the same outbreak.

## Contents

```
data/
  Kassala_Chikungunya_2018_Weekly_Case_Data.xlsx   # consolidated, cleaned workbook (all weeks, one sheet per week)
  raw/                                              # original source files, unmodified
    GIS_30-39.xlsx
    GIS_w40.xlsx
    GIS_W41.xlsx
    Kassala_GIS_Data_weeks_42_43_44_45.xlsx
maps/                                               # high-resolution raster figures (PNG) + spread animation (GIF)
maps_vector/                                        # same figures as editable vector files (SVG + PDF)
```

### Map and analysis figures (`maps/`, `maps_vector/`)

Fifteen analysis figures (numbered Fig01–Fig15, some with sub-panels a–d), covering the study area, weekly spatial spread of cases, hotspot/intensity analysis, diffusion, accessibility, location-allocation siting of response facilities (MCLP variants: clinics, late-phase, ambulance, comparison), risk indices, epidemic curve, coverage curve, and outbreak growth/two-wave analysis. Each figure is provided as:

- a high-resolution PNG in `maps/` (and one animated GIF, `Animation_Weekly_Spread.gif`, showing the week-by-week spread), and
- an editable vector version (SVG and PDF) of the same figure in `maps_vector/`.

### Consolidated workbook sheets

| Sheet | Period | Format |
|---|---|---|
| `Week_30-39_cumulative` | Epi weeks 30–39 (late Jul – late Sep 2018) | Cumulative case count per locality, by week number |
| `Week_40_daily` | 29 Sep – 6 Oct 2018 | Daily case count per locality |
| `Week_41_daily` | 6–12 Oct 2018 | Daily case count per locality |
| `Week_42_daily` | 13–19 Oct 2018 | Daily case count per locality |
| `Week_43_daily` | 20–26 Oct 2018 | Daily case count per locality |
| `Week_44_daily` | 27 Oct – 2 Nov 2018 | Daily case count per locality |
| `Week_45_daily` | 3–9 Nov 2018 | Daily case count per locality (no cases reported this week) |

Each `*_daily` sheet has one row per locality (administrative/neighborhood unit within Kassala) and one column per calendar date, with the suspected-case count reported that day. The `Week_30-39_cumulative` sheet instead gives the running cumulative total per locality at the end of each epidemiological week.

**Note on spatial data:** the source spreadsheets (`data/`) record case counts by locality **name** only (Arabic place names); they do not themselves contain geographic coordinates or boundary geometry. The map figures in `maps/` and `maps_vector/` are the rendered spatial-analysis outputs (produced from this case data plus underlying GIS layers); the underlying GIS source layers (e.g., locality boundaries, street network) are not themselves included in this repository as of this commit.

## Provenance

- Compiled from field/surveillance spreadsheets covering epidemiological weeks 30–45, 2018, for Kassala State, Sudan.
- Original files are preserved unmodified under `data/raw/` for reference; the consolidated workbook under `data/` merges and cleans them (removed blank rows/columns, standardized headers) without altering any reported values.

## License

Data shared for research and public-health reference purposes.
