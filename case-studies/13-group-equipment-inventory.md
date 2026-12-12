# Group Equipment Inventory

**Author:** Divine C. Alloyshius
**Contact:** alloychimezie@gmail.com · +234 814 760 3384
**Category:** Master Data · Data Standardisation · Maintenance & Asset Data
**Tools:** Microsoft Excel 2019 (no VBA), shared on Microsoft Teams / SharePoint
**Status:** Built in December 2026 and shared with the site teams to complete. Part of Think on Data, the group initiative I lead to build one source of factory data.

![Group Equipment Inventory, Presco Mill sheet](../screenshots/13-equipment-inventory.png)
*Shown with test data.*

## Overview

Our group runs three factories in two countries. Each site kept its own equipment list, built its own way. Before any factory data can be linked to a central database, compared between sites or tied to maintenance records, every machine needs **one name and one code**. This project brought the separate lists together into one inventory with one template, one code format and one shared file.

Think of it as a library catalogue: you can own every book, but without a catalogue you can't find the one you need.

## The business problem

| Before | Impact |
|---|---|
| Each site's list had different columns: some had year and origin, some had components, some had neither | No way to compare the same machine type across sites |
| The same machine was spelt several ways ("Steriliser 1", "STERILIZER NO.1", "Sterlizer #1"), plus typos and mixed country names | Records could not be matched or searched reliably |
| A dash was used for any missing value | No one could tell "we couldn't read the nameplate" from "this information doesn't exist" |
| One list recorded hundreds of components as separate rows, with no parent machine | Machines and their parts were mixed together |
| Codes were missing, long or in different formats | Nothing to link maintenance, downtime or database records to |

## The solution

**One file, one sheet per site and section.** Each sheet is named the same way (for example *PRE Mill Equipment*, *PRE Utility Equipment*). Presco sheets for refinery, fractionation and packaging are ready for their owners to fill. The other sites have sheets only for the sections they have sent so far.

**One template, copied from the best list.** The Presco mill team's list was already the most complete, so its layout became the standard for every site. Every sheet has the same 17 columns:

Code · Site · Station · Equipment · Specification / Model · Year of Construction · Origin · Supplier / Manufacturer · kW · ABS Code · Description · Capacity · Key Components · Routine Maintenance · Common Faults · Safety · Remark

(ABS Code is the machine's code in the company's central database, kept so the inventory can be linked to it.)

**One code format: SITE-STATION-EQUIPMENT.** For example `PRE-STE-ST1` is Presco, Sterilisation, Steriliser 1. The rules:

- Station initials for multi-word stations, first three letters for one-word stations.
- A short list of fixed exceptions where two stations would otherwise clash.
- Every code checked to be unique.
- The Code column is locked so it can't be typed over by accident.

**Say why a cell is empty.** Every dash became an empty cell with a dropdown: **Not legible** (the nameplate can't be read) or **Not available** (the information doesn't exist). The dropdown still allows free text.

**A Guide sheet** shows progress for each sheet (machines listed, details filled, not legible / not available, still empty), with instructions for filling and the code rules.

![Before and after: the same machine in one clean row](../screenshots/13-equipment-before-after.png)

## How the lists were cleaned

- **Spelling:** fixed typos (for example Recycling, Continuous, Separator, Receiver, Preheater, Depericarper) and made machine names consistent.
- **Countries:** one form for each (US → USA, England → UK, capitals → title case).
- **Components:** where one list recorded components as separate rows, each component was matched to its parent machine by station and name and folded into Key Components. Parent machines that weren't in the list were added as new rows, with "please confirm" in Remark for the site team to check.
- **Units:** turbine and generator parts carry their unit in brackets, e.g. *Gearbox (2.5 MW Turbine)*, so identical parts on different units can be told apart.
- **Serial numbers:** the few recorded were kept inside Specification / Model as "S/N …" instead of a mostly empty column.

## Challenges and how they were solved

| Challenge | Solution |
|---|---|
| Each site wanted to keep its own layout | Used the most complete list as the template, and added the columns other sites were missing so no information was lost |
| Codes were too long to be practical | Agreed one short format, site-station-equipment, the same on every sheet |
| Components listed without their machines | Matched every component to a parent machine; missing parents added and flagged for confirmation |
| Extra columns and a status dropdown made the file harder to use | Removed them: a template only works if people actually fill it in. One free-text Remark column was kept |
| Many people editing one file | Shared it in one Teams channel with edit access, sheets protected without a password, and every earlier version archived on the server before a change |

## Testing

After each change: codes were checked for uniqueness and format across every sheet, each source list was compared row by row with its sheet, the Guide formulas were recalculated to confirm the progress figures, and the saved file was checked against the build. Each version was archived before the new one replaced it.

## Results

| What changed | Why it matters |
|---|---|
| Every machine listed so far, across the three sites, has one name and one unique code | Maintenance, downtime and database records can now be linked to the same machine |
| One template and one file for all sites | Sites can be compared like for like, and there is only one version |
| Empty cells say *why* they are empty | The teams know exactly what is left to find on the shop floor |
| Components sit under their machines | A clean master list, ready for maintenance planning |

## What's next

The same approach is now being used for **data source mapping**: one template, built at Presco first, that records what data each section keeps, where it comes from, how it is recorded, who uses it, how often, and what is calculated from it. Together, the equipment inventory and the data map are the groundwork for connecting the factory dashboards to one central database.

## Skills demonstrated

`Excel 2019` · `Master data management` · `Data standardisation and cleaning` · `Coding scheme design` · `Template design for multiple sites` · `Stakeholder coordination across sites` · `Data validation` · `Version control and archiving`
