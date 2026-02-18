# Power BI Lead Drilldown DAX

DAX measures for drilling down from summary lead tiles into lead detail, filtered by **Status**, **Tags**, and **New** (created within the selected date range).

## Required Data Model

### Tables

| Table | Purpose |
|-------|---------|
| **Leads** | Fact table – one row per lead |
| **LeadTags** | Bridge table – many-to-many between leads and tags |
| **DateTable** | Date dimension (mark as *Date Table* in Power BI) |

### Relationships

```
DateTable[Date]  ──1:M──  Leads[CreatedDate]
Leads[LeadID]   ──1:M──  LeadTags[LeadID]
```

### Leads columns

| Column | Type | Example |
|--------|------|---------|
| LeadID | INT | 1001 |
| LeadName | TEXT | Jane Smith |
| Email | TEXT | jane@example.com |
| Phone | TEXT | 555-0100 |
| Company | TEXT | Acme Corp |
| Source | TEXT | Website |
| Status | TEXT | Open, Contacted, Qualified, Won, Lost |
| CreatedDate | DATE | 2026-01-15 |
| LastActivityDate | DATE | 2026-02-10 |
| Owner | TEXT | Sales Rep A |
| Revenue | CURRENCY | 25000 |

### LeadTags columns

| Column | Type | Example |
|--------|------|---------|
| LeadID | INT | 1001 |
| TagName | TEXT | Hot, Inbound, Referral, Webinar |

## How to Use

1. **Import** `LeadDrilldown.dax` measures into your Power BI model (paste into the DAX editor or use Tabular Editor).
2. **Create Page 1 (Summary):** Cards for `[Total Leads]`, `[New Leads]`, `[Conversion Rate]`; bar charts by Status and Tag; date range + status + tag slicers.
3. **Create Page 2 (Detail – Drillthrough):** A table with lead columns plus `[Lead Tags List]` and `[Is New Lead (Measure)]`. Add `Leads[Status]`, `LeadTags[TagName]`, and `DateTable[Date]` as drillthrough filters.
4. Right-click any bar/data point on Page 1 → **Drillthrough → Lead Detail**.

## Measure Index

| Measure | Section | Purpose |
|---------|---------|---------|
| `Total Leads` | Core | Count of all leads in context |
| `New Leads` | New | Leads created within date slicer range |
| `Is New Lead (Measure)` | New | Returns "New" or "Existing" per row |
| `Open/Contacted/Qualified/Won/Lost Leads` | Status | Counts by status |
| `New Open/.../New Lost Leads` | Status | New leads by status |
| `Leads with Selected Tag` | Tags | Leads matching tag slicer |
| `New Leads with Selected Tag` | Tags | New leads matching tag slicer |
| `Lead Tags List` | Tags | Comma-separated tags per lead |
| `Total Pipeline Value` | Revenue | Sum of Revenue |
| `Conversion Rate` | Conversion | Won / Total |
| `Drilldown Title` | UI | Dynamic page header |
