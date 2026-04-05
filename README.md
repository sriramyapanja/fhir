# Healthcare Interoperability ETL Pipeline
### FHIR R4 · SNOMED CT · OpenEMR → Primary Care EHR Migration

> **Course:** Health Informatics — Systems Interoperability  
> **Team:** Group 8 | Indiana University Indianapolis  
> **Role (Sri Ramya Panja):** API Integration & Data Transformation Lead  
> **Live Project Site:** [sriramyapanja.github.io/FHIR_ETL_Pipeline_Project](https://sriramyapanja.github.io/FHIR_ETL_Pipeline_Project/etl_pipeline.md)  
> **Status:** Completed ✓

---

## What This Project Does

This project implements a **production-style healthcare data migration pipeline** that moves patient clinical data from one EHR system to another — the same class of problem health systems face during mergers, care transitions, and system upgrades.

The pipeline migrates **patient demographics, clinical conditions, observations, and procedures** from an **OpenEMR FHIR server** to a **Primary Care EHR system**, enriching every record with standardized **SNOMED CT terminology** along the way. All data exchange follows the **HL7 FHIR R4 standard** — the current industry standard for healthcare interoperability mandated by CMS and ONC regulations in the United States.

**The real-world clinical problem this solves:** When patients transfer between care settings, their condition history is often lost, duplicated, or mistranslated between coding systems. This pipeline demonstrates a standards-based approach to that problem — extracting structured data, resolving terminology to a shared ontology (SNOMED CT), and loading it into a receiving system in a format clinicians can use immediately.

---

## Architecture

```
┌─────────────────────┐     FHIR R4 API      ┌──────────────────────┐
│   OpenEMR FHIR      │ ──── GET requests ──▶ │   ETL Pipeline       │
│   Source System     │                        │   (Python)           │
│                     │                        │                      │
│ · Patient resources │                        │ · Extract            │
│ · Condition records │                        │ · Transform          │
│ · SNOMED CT codes   │                        │ · SNOMED enrichment  │
└─────────────────────┘                        │ · Load               │
                                               └──────────┬───────────┘
┌─────────────────────┐                                   │
│   Hermes Terminology│ ◀──── concept lookups ────────────┤
│   Server (SNOMED)   │                                   │
│                     │                                   ▼
│ · Parent terms      │                        ┌──────────────────────┐
│ · Child terms       │                        │  Primary Care EHR    │
│ · Body site codes   │                        │  Target System       │
└─────────────────────┘                        │                      │
                                               │ · Patient resources  │
                                               │ · Enriched conditions│
                                               │ · Observations (BP)  │
                                               │ · Procedures         │
                                               └──────────────────────┘
```

---

## Pipeline Tasks

### Task 1 — Parent SNOMED Term Migration
Extract a patient's condition from OpenEMR. Retrieve its **parent SNOMED CT concept** via the Hermes Terminology API. Create a new Patient resource and post a standardized Condition record (with parent terminology) to the target EHR.

**Clinical significance:** Parent terms provide higher-level clinical grouping — essential for population health analytics and cross-system reporting.

### Task 2 — Child SNOMED Term Migration
Reuse the patient from Task 1. Query the SNOMED CT **child concept hierarchy** for greater specificity. Transform and post an enriched condition record using the child term.

**Clinical significance:** Child terms capture precise diagnoses — the level of specificity required for billing (ICD-10 crosswalks), clinical decision support, and quality measure reporting.

### Task 3 — Observation Resource Creation
Manually construct and post a **Blood Pressure Panel Observation** resource (LOINC code `85354-9`) with structured systolic/diastolic values, patient reference, and timestamp.

```json
{
  "resourceType": "Observation",
  "code": { "coding": [{ "code": "85354-9", "display": "Blood pressure panel" }] },
  "valueQuantity": { "systolic": 120, "diastolic": 80 },
  "subject": { "reference": "Patient/{id}" },
  "effectiveDateTime": "2024-12-10"
}
```

### Task 4 — Procedure Resource Creation
Construct and post a **Procedure resource** (SNOMED code `428191000124101` — Blood test procedure), linking it to the patient with a performed date.

---

## Key Technical Implementation

### Bearer Token Authentication
```python
def get_access_token_from_file():
    file_path = Path(data_dir / "access_token.json")
    if not file_path.exists():
        print("Error: access_token.json file not found.")
        return None
    try:
        with open(file_path, 'r') as json_file:
            json_data = json.load(json_file)
            return json_data.get("access_token")
    except (json.JSONDecodeError, KeyError) as e:
        print(f"Error reading access token: {e}")
        return None
```

### SNOMED CT Hierarchy Traversal
```python
def expression_constraint(concept_id):
    # ECL query: get all direct children of concept
    search_string = f"<! {concept_id}"
    response = requests.get(f'{BASE_HERMES_URL}/search?constraint={search_string}')
    data = response.json()
    if len(data):
        return data[0]['conceptId'], data[0]['preferredTerm']
```

### FHIR Resource Transformation
```python
# Map source data fields → FHIR-compliant target format
new_condition_dict['code']['coding'][0]['code'] = child_code
new_condition_dict['code']['coding'][0]['display'] = child_pref_term
new_condition_dict['bodySite'][0]['coding'][0]['code'] = site_code
new_condition_dict['bodySite'][0]['coding'][0]['display'] = bodysite_description
new_condition_dict['subject']['reference'] = f"Patient/{patient_resource_id}"
```

### Load with Error Handling
```python
def post_data(file_name, resource_name):
    url = BASE_SERVER_URL + '/' + resource_name
    data = read_data(name_of_the_file=file_name)
    headers = {"Content-Type": "application/json"}
    try:
        response = requests.post(url, json=data, headers=headers)
        if response.status_code in [200, 201]:
            print(f"✓ Posted successfully — {resource_name}")
        else:
            print(f"✗ Failed — {resource_name}. Status: {response.status_code}")
    except requests.exceptions.RequestException as e:
        print(f"Network error: {e}")
```

---

## Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Language | Python 3.7+ | Pipeline scripting |
| Data standard | HL7 FHIR R4 | Interoperability format |
| Terminology | SNOMED CT via Hermes API | Clinical concept standardization |
| Source EHR | OpenEMR FHIR Server | Patient & condition data extraction |
| Target EHR | Primary Care EHR API | Data load destination |
| HTTP client | `requests` | REST API communication |
| Data handling | `json`, `pathlib` | Parsing and file management |
| Documentation | GitHub Pages | Live project site |

---

## FHIR Resources Handled

| Resource Type | Description | FHIR Endpoint |
|--------------|-------------|---------------|
| `Patient` | Demographics, identifiers | `POST /Patient` |
| `Condition` | Diagnoses with SNOMED codes | `POST /Condition` |
| `Observation` | Blood pressure (LOINC 85354-9) | `POST /Observation` |
| `Procedure` | Clinical procedure records | `POST /Procedure` |

---

## Challenges & Solutions

**1. SNOMED CT hierarchy navigation**
Traversing parent-child concept relationships required ECL (Expression Constraint Language) queries — a SNOMED-specific query language. Implemented using the Hermes API's `/search?constraint=` endpoint with ECL syntax (`<!` for direct children).

**2. Missing field handling**
FHIR resources require specific fields that may not exist in source data (e.g., `severity`, `bodySite`). Resolved with graceful placeholder insertion (`"Not available"`) to preserve FHIR structural validity without data loss.

**3. Cross-system patient identity**
Migrating patient records between systems requires creating new resource IDs in the target system while maintaining clinical linkage. Solved by extracting source resource IDs and re-referencing them in all downstream resources.

---

## Project Deliverables

- ✅ Fully functional 4-task ETL pipeline (Python scripts)
- ✅ BPMN process diagrams documenting clinical workflow
- ✅ Use case diagrams for system interaction modeling
- ✅ Live GitHub Pages documentation site
- ✅ Complete technical documentation with code walkthroughs

---

## Healthcare Informatics Competencies Demonstrated

- **FHIR R4 implementation** — hands-on API integration with real FHIR servers
- **Terminology management** — SNOMED CT hierarchy traversal and concept mapping
- **EHR interoperability** — system-to-system data migration following ONC/CMS standards
- **Clinical data governance** — proper handling of patient identifiers and PHI-adjacent data
- **ETL pipeline design** — modular, documented, reproducible data engineering

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/sriramyapanja/FHIR_ETL_Pipeline_Project.git
cd FHIR_ETL_Pipeline_Project

# Install dependencies
pip install requests pathlib

# Add your access token
# Place access_token.json in the /data directory:
# { "access_token": "your_bearer_token_here" }

# Run the pipeline
python main.py
```

> **Note:** API endpoints point to IU Indianapolis course servers. To run against different FHIR endpoints, update `BASE_URL`, `BASE_SERVER_URL`, and `BASE_HERMES_URL` in the configuration.

---

## Project Site

Full documentation including BPMN diagrams, use case models, and team reflections:  
🔗 [sriramyapanja.github.io/FHIR_ETL_Pipeline_Project](https://sriramyapanja.github.io/FHIR_ETL_Pipeline_Project/etl_pipeline.md)

---

## Author

**Sri Ramya Panja** — API Integration & Data Transformation Lead  
MS Health Informatics · Indiana University Indianapolis  
[LinkedIn](https://www.linkedin.com/in/sriramyapanja) · [GitHub](https://github.com/sriramyapanja) · panjasriramya@gmail.com

---

*This project demonstrates healthcare data interoperability skills directly applicable to EHR analyst, clinical informatics, and health IT integration roles in hospital and health system environments.*
