# Geospatial Aggregation & Exploration Exercise

This short exercise reflects the kind of work routinely supported by the Yale Center for Geospatial Solutions (YCGS). It is intentionally scoped to be realistic, research-oriented, and respectful of your time.

**Expected time:** ~75–90 minutes  
**Submission:** Commit your work to this repository and include brief documentation as described below.

---

## Context

Researchers are studying how environmental characteristics vary across geographic regions. They want:
- A reproducible way to summarize raster-based data by region
- Outputs that can be reused in downstream analyses
- A lightweight interactive visualization to explore spatial patterns

You are provided with:
- `data/bioclim.tif`  
  Data source: WorldClim v2.1 bioclimatic variables (1970–2000 normals). https://geodata.ucdavis.edu/climate/worldclim/2_1/base/
- `data/regions.geojson`  
  Polygon boundaries (water regions for New England).
  Data source: https://github.com/USEPA/ORD_SAB_Model/raw/refs/heads/main/Version_History/CWS_Boundaries_Latest.zip

---

## Your Task

### 1. Spatial Aggregation (Required)

Using Python, write a **script or notebook** that:

- Loads the raster and vector datasets
- Correctly handles coordinate reference systems
- Aggregates raster values to each polygon region  
  (e.g., mean, median, or another reasonable summary)
- Produces two outputs:
  1. A **tidy tabular dataset** (e.g., CSV or Parquet)
  2. A **geospatial dataset** suitable for mapping (e.g., GeoJSON or GeoPackage)

The focus is on correctness, clarity, and research usability—not performance tuning.

---

### 2. Interactive Visualization (Choose One)

Create a simple interactive visualization that allows a researcher to explore the results spatially.

You may choose **one** of the following:
- A **lightweight web map** (JavaScript-based), or
- A **Python-based interactive map** suitable for sharing with researchers

The goal is to support exploratory analysis. Production polish is not expected.

---

### 3. Documentation (Required)

Update this `README.md` with a short section that explains:

- What you did and why
- Key assumptions or limitations
- How this approach would scale to larger or messier datasets
- How another researcher could extend or reuse your work

Keep this concise. Clear thinking matters more than length.

---

## Constraints & Expectations

- Use any reasonable open-source libraries
- Do not overengineer
- No deployment, authentication, or UI frameworks are required
- Assume this code will be read and reused by researchers and students

---

## What We’re Evaluating

We are not looking for a “perfect” solution. We care about:
- Sound geospatial reasoning
- Clear, maintainable Python code
- Research-oriented design choices
- Practical documentation
- Appropriate engineering judgment

---

## Submission Notes

- Please keep all code within this repository
- Ensure the repository runs with minimal setup
- If something is ambiguous, make a reasonable assumption and document it

Thank you for taking the time to complete this exercise.
