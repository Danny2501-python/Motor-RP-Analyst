# Power BI V5 — Motor Insurance Risk Intelligence

- [Four-page dashboard PDF](Hastings_PowerBI_V5_4Sheet_Dashboard.pdf)
- [Power BI project source archive](Hastings_PowerBI_V5_Source_Only.zip)

## Scope
The project includes the PBIP report definitions, semantic model, DAX measures, Power BI theme, Python historical monitoring engine, configurable risk thresholds and deployment documentation. It contains four high-density report pages with 192 visuals, 114 measures and 13 tables.

## Run locally
1. Download and extract the source archive on Windows with Power BI Desktop.
2. Copy the prepared `data/` directory from the original V5 project into the extracted `Hastings_Portfolio/` folder. Raw interview CSV alone is not a replacement for the prepared tables. The repository intentionally does not duplicate those row-level files.
3. From that folder run `python -m pip install -r requirements.txt` and `python run_monitor.py` if you want to regenerate the monitoring output.
4. Run `powershell -ExecutionPolicy Bypass -File .\01_Prepare_and_Open.ps1` and select Refresh in Desktop.
5. For dense pages use Fit to width or zoom. See `03_Configure_Service.md` for optional production integration.

## Validation and limits
The prior offline monitor was tested against 100,000 case-study records and historical cohorts from April 2018 to March 2020. It evaluated 4,608 rule checks and identified 709 overlapping warning/critical breaches; the unchanged second run generated no duplicate new alerts. These are historical observations, not live notifications. Thresholds are illustrative, not official insurer policy. Rate sensitivity holds exposure, claims and mix constant. Native Desktop rendering and DAX execution have not been runtime-tested. The PDF is an independently rendered static preview.

This is an interview/portfolio case study, not an official Hastings Direct production system.
