# nvp-neighborhood-data
Neighborhood boundary data behind NVP+: 150+ neighborhoods in a PostGIS database, starting with Portland's 33 official neighborhoods matched to city data.
# NVP+ Neighborhood Data

**I built the neighborhood data for Neighborhood Value Plus (NVP+): boundary shapes for 150+ neighborhoods across Oregon and Washington in a spatial database, starting with one clean list of Portland's 33 official neighborhoods matched to the city's own data.**

![Glide](https://img.shields.io/badge/Glide-app_data-111111)
![Supabase](https://img.shields.io/badge/Supabase-PostGIS-3FCF8E?logo=supabase&logoColor=white)
![GeoJSON](https://img.shields.io/badge/data-GeoJSON-555555)

## At a glance

| Boundaries loaded | Coverage | Name cleanup |
|---|---|---|
| **150+ neighborhood shapes in Supabase (PostGIS)** | **Oregon and Washington** | **Portland's 33 official names matched across 4 app tables** |

## The problem

NVP+ organizes everything by neighborhood: services unlock when enough neighbors in one area subscribe, and reports, votes and competitions are all local. The app's neighborhood names had drifted from the city's official list, so the same neighborhood could be spelled differently in different tables. Any feature that joins those tables by neighborhood would quietly miss records.

## What I did

### 1. Cleaned the Portland names across four tables

The app keeps neighborhood data in four tables: neighborhoods, competitions, census data and local resources. I made all four use the city's official names:

- Removed a "District" suffix that had been added to 31 of the 33 names.
- Removed a neighborhood name that doesn't exist in the city's official list.
- Fixed "St Johns" to the official "St. Johns".

The result: one consistent list of 33 neighborhoods, matching the city's own data exactly.

### 2. Loaded the boundary shapes

- Started with Portland: pulled the boundaries from the City of Portland's public boundary map service as GeoJSON, filtered them to the 33 official neighborhoods, and loaded them into Supabase with PostGIS.
- Expanded the boundary data to 150+ neighborhoods across Oregon and Washington as NVP+ grew.

```mermaid
flowchart LR
    A["City of Portland<br/>boundary map service"] --> B["Filter GeoJSON to<br/>official neighborhoods"]
    B --> C["Supabase + PostGIS<br/>150+ boundary shapes"]
    D["4 app tables"] --> E["Names matched to the<br/>city's official list"]
```

## Engineering decisions

| Decision | Why |
|---|---|
| Use the city's own list and shapes as the source of truth | Official names and boundaries match how residents and the city already think about neighborhoods, and they can be re-checked any time. |
| Clean the names before loading any shapes | A shape that can't be matched to its neighborhood by name is useless. |
| Store the shapes in PostGIS | Questions like "which neighborhood is this address in?" can be answered by the database itself. |

## Next steps

- Use the stored shapes to place each new report or sign-up in its neighborhood automatically.

## What's in this repository

- `README.md`: this write-up.
- The app's tables are private because they hold member data. This write-up describes the work instead.
