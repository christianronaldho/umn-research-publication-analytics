# UMN Research Publication Analytics

A Power Query workflow and Power BI report on UMN publications, authors, and faculties.

[Portfolio write-up](https://christian-ronaldho.vercel.app/proyek/analitik-publikasi-umn/)

![Power BI report on annual UMN research publications and faculty comparisons from 2020 to 2025](assets/power-bi-publikasi-umn.jpg)

*Power BI report showing publication trends, faculty comparisons, and publication types.*

- **Project** · Individual case study · Data Warehousing · Semester 3
- **Tools** · Power Query, Power BI, Data Modeling

## Problem

Publication types and author names had to be standardized so research output could be compared consistently across faculties.

## Approach

- Standardized publication types and lecturer names and split records with multiple authors in Power Query.
- Modeled relationships between publications, authors, and faculties to support dashboard aggregation.
- Built annual trend charts, faculty comparisons, and filters for publication year and type in Power BI.

## Results

| Measure | Value |
| --- | --- |
| Publications in the report | 2,179 |
| Reporting period | 2020–2025 |
| Faculties shown | 4 |

The dashboard summarizes 2,179 publications. Users can explore annual trends, publication types, and research output across four faculties.

## Data model notes

The publication source has one record per publication before expanding the author list. The author-to-publication relationship allows a publication to have multiple authors. When rolling up by faculty, a distinct publication count avoids duplication within each faculty. A co-authored publication can appear in multiple faculty totals.

This case study includes an aggregate dashboard screenshot and a model description. Recreating it in Power BI requires publication records and a faculty lookup.
