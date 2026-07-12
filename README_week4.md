# Azure Cloud Fundamentals and Data Pipeline using ADF
### Celebal Summer Internship 2026 — Week 4

![Azure](https://img.shields.io/badge/Microsoft_Azure-ADF%20%7C%20Blob%20Storage%20%7C%20IAM-blue?style=flat-square&logo=microsoftazure)
![Status](https://img.shields.io/badge/Pipeline-Succeeded-brightgreen?style=flat-square)
![Internship](https://img.shields.io/badge/Celebal%20Technologies-Summer%202026-red?style=flat-square)

---

## What This Is

This is my Week 4 task for the Celebal Summer Internship. The goal was to learn Azure cloud basics and build a working data pipeline using Azure Data Factory (ADF) that reads a CSV file from Blob Storage and copies it to another location after checking its metadata.

---

## What I Built

A pipeline that does this:

```
CSV File (Blob Storage)
        ↓
  Get Metadata  →  validates file exists, checks column count
        ↓
   Copy Data    →  copies CSV to destination container
        ↓
Output Container (Blob Storage)
```

---

## Azure Resources Used

| Resource | Name |
|---|---|
| Resource Group | AzureLabRG |
| Storage Account | celebal123 |
| Blob Container | manoj |
| Data Factory | manoj-celebal |
| Source File | Sample - Superstore.csv |

---

## Tasks Completed

| Task | What I Did |
|---|---|
| Task 1 | Created Resource Group (AzureLabRG) |
| Task 2 | Created Storage Account, Blob Container, uploaded CSV |
| Task 3 | Created ADF, Linked Services, Datasets, Get Metadata activity |
| Task 4 | Built pipeline with Get Metadata + Copy Data activities |
| Task 5 | Ran pipeline using Debug — Status: Succeeded |
| Task 6 | Assigned Reader, Contributor, and Storage Blob Data Contributor IAM roles |
| Mini Project | End-to-end pipeline — Blob → ADF → Output container |

---

## Pipeline Result

- **Rows Read:** 9,994
- **Rows Written:** 9,994
- **File Size:** 2.18 MiB
- **Status:** Succeeded ✓

---

## Files in This Repo

```
📄 azure_week4_final.docx   → Full report with screenshots
📄 README.md                → This file
```

---

## Author

**Manoj Jadhav** — Celebal Summer Internship 2026
