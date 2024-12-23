**Open POA&M Mapping** refers to the process of aligning active (open) POA&M items with the corresponding fields in the **Open POA&M Items** sheet of the FedRAMP-compliant Excel template. This ensures all active POA&M items are tracked and reported correctly.

------

### Key Components of Open POA&M Mapping

1. **Data Source**:

   - Open POA&M items are pulled from the **`POAM`** database table.
   - These represent issues that are still in progress and have not yet been resolved.

2. **Database Model**:

   - The `POAM` model stores all POA&M items, both active and resolved.

   - Example model:

 ```python
     class POAM(db.Model):
         id = db.Column(db.Integer, primary_key=True)
         controls = db.Column(db.String(255), nullable=True)
         weakness_name = db.Column(db.String(255), nullable=False)
         weakness_description = db.Column(db.Text, nullable=True)
         detector_source = db.Column(db.String(50), nullable=True)
         source_identifier = db.Column(db.String(50), nullable=True)
         asset_identifier = db.Column(db.Text, nullable=True)
         point_of_contact = db.Column(db.String(100), nullable=True)
         resources_required = db.Column(db.String(255), nullable=True)
         remediation_plan = db.Column(db.Text, nullable=True)
         detection_date = db.Column(db.DateTime, nullable=True)
         completion_date = db.Column(db.DateTime, nullable=True)
         planned_milestones = db.Column(db.Text, nullable=True)
         milestone_changes = db.Column(db.Text, nullable=True)
         status_date = db.Column(db.DateTime, nullable=True)
         vendor_dependency = db.Column(db.String(10), nullable=True)
         vendor_checkin_date = db.Column(db.DateTime, nullable=True)
         product_name = db.Column(db.String(255), nullable=True)
         original_risk_rating = db.Column(db.String(50), nullable=True)
         adjusted_risk_rating = db.Column(db.String(50), nullable=True)
         risk_adjustment = db.Column(db.String(10), nullable=True)
         false_positive = db.Column(db.String(10), nullable=True)
         operational_requirement = db.Column(db.String(10), nullable=True)
         deviation_rationale = db.Column(db.Text, nullable=True)
         supporting_documents = db.Column(db.Text, nullable=True)
         comments = db.Column(db.Text, nullable=True)
         auto_approve = db.Column(db.String(10), nullable=True)
         bod_22_01_tracking = db.Column(db.String(10), nullable=True)
         bod_22_01_due_date = db.Column(db.DateTime, nullable=True)
         cve = db.Column(db.String(255), nullable=True)
         service_name = db.Column(db.Text, nullable=True)
         status = db.Column(db.String(20), default="Active")  # Status (Active/Resolved)
     ```

3. **Excel Template Mapping**:

   - Each column in the **Open POA&M Items** sheet corresponds to a field in the `POAM` database model.

   - Example mapping:

     | **Excel Column**               | **Database Field**          | **Description**                           |
     | ------------------------------ | --------------------------- | ----------------------------------------- |
     | A (POAM ID)                    | `POAM.id`                   | Unique ID for the POA&M item              |
     | B (Controls)                   | `POAM.controls`             | Applicable control (e.g., AC-2, SC-12)    |
     | C (Weakness Name)              | `POAM.weakness_name`        | Name of the vulnerability or issue        |
     | D (Weakness Description)       | `POAM.weakness_description` | Detailed description of the weakness      |
     | E (Weakness Detector Source)   | `POAM.detector_source`      | Tool or source that detected the weakness |
     | F (Weakness Source Identifier) | `POAM.source_identifier`    | Plugin ID or other unique identifier      |
     | G (Asset Identifier)           | `POAM.asset_identifier`     | Affected asset(s)                         |
     | ...                            | ...                         | ...                                       |

4. **Excel Population Logic**:

   - During export, the app retrieves active POA&M items (`status="Active"`) and dynamically writes them into the **Open POA&M Items** sheet in the Excel template.

------

### Open POA&M Mapping Logic

#### Data Retrieval

Fetch the active (open) POA&M items from the database:

 ```python
def get_open_poams():
    """
    Fetch all open POA&M items from the database.
    """
    return POAM.query.filter_by(status="Active").all()
```

#### Excel Population Logic

Populate the **Open POA&M Items** tab in the template:

 ```python
from openpyxl import load_workbook
from datetime import datetime

TEMPLATE_PATH = "FedRAMP-POAM-Template.xlsx"

def export_open_poams():
    # Load the Excel template
    workbook = load_workbook(TEMPLATE_PATH)

    # Fetch Open POA&M Items
    open_items = get_open_poams()
    open_sheet = workbook["Open POA&M Items"]

    # Populate Open POA&M Items sheet
    open_row = 6  # Assuming data starts at row 6
    for item in open_items:
        open_sheet[f"A{open_row}"] = item.id  # POAM ID
        open_sheet[f"B{open_row}"] = item.controls  # Controls
        open_sheet[f"C{open_row}"] = item.weakness_name  # Weakness Name
        open_sheet[f"D{open_row}"] = item.weakness_description  # Weakness Description
        open_sheet[f"E{open_row}"] = item.detector_source  # Weakness Detector Source
        open_sheet[f"F{open_row}"] = item.source_identifier  # Weakness Source Identifier
        open_sheet[f"G{open_row}"] = item.asset_identifier  # Asset Identifier
        open_sheet[f"H{open_row}"] = item.point_of_contact  # Point of Contact
        open_sheet[f"I{open_row}"] = item.resources_required  # Resources Required
        open_sheet[f"J{open_row}"] = item.remediation_plan  # Overall Remediation Plan
        open_sheet[f"K{open_row}"] = datetime.strftime(item.detection_date, "%m/%d/%Y") if item.detection_date else ""  # Detection Date
        open_sheet[f"L{open_row}"] = datetime.strftime(item.completion_date, "%m/%d/%Y") if item.completion_date else ""  # Completion Date
        open_sheet[f"M{open_row}"] = item.planned_milestones  # Planned Milestones
        open_sheet[f"N{open_row}"] = item.milestone_changes  # Milestone Changes
        open_sheet[f"O{open_row}"] = datetime.strftime(item.status_date, "%m/%d/%Y") if item.status_date else ""  # Status Date
        open_sheet[f"P{open_row}"] = item.vendor_dependency  # Vendor Dependency
        open_sheet[f"Q{open_row}"] = datetime.strftime(item.vendor_checkin_date, "%m/%d/%Y") if item.vendor_checkin_date else ""  # Vendor Check-in Date
        open_sheet[f"R{open_row}"] = item.product_name  # Vendor Dependent Product Name
        open_sheet[f"S{open_row}"] = item.original_risk_rating  # Original Risk Rating
        open_sheet[f"T{open_row}"] = item.adjusted_risk_rating  # Adjusted Risk Rating
        open_sheet[f"U{open_row}"] = item.risk_adjustment  # Risk Adjustment
        open_sheet[f"V{open_row}"] = item.false_positive  # False Positive
        open_sheet[f"W{open_row}"] = item.operational_requirement  # Operational Requirement
        open_sheet[f"X{open_row}"] = item.deviation_rationale  # Deviation Rationale
        open_sheet[f"Y{open_row}"] = item.supporting_documents  # Supporting Documents
        open_sheet[f"Z{open_row}"] = item.comments  # Comments
        open_sheet[f"AA{open_row}"] = item.auto_approve  # Auto-Approve
        open_sheet[f"AB{open_row}"] = item.bod_22_01_tracking  # Binding Operational Directive 22-01 tracking
        open_sheet[f"AC{open_row}"] = datetime.strftime(item.bod_22_01_due_date, "%m/%d/%Y") if item.bod_22_01_due_date else ""  # BOD 22-01 Due Date
        open_sheet[f"AD{open_row}"] = item.cve  # CVE
        open_sheet[f"AE{open_row}"] = item.service_name  # Service Name
        open_row += 1

    # Save the workbook
    output_path = "Exported_FedRAMP_POAM.xlsx"
    workbook.save(output_path)
    return output_path
```

------

### Example Output in Excel

#### Open POA&M Items Sheet:

| POAM ID | Controls | Weakness Name     | Weakness Description      | Detector Source | Source Identifier | Asset Identifier | Point of Contact | Resources Required | ...  |
| ------- | -------- | ----------------- | ------------------------- | --------------- | ----------------- | ---------------- | ---------------- | ------------------ | ---- |
| 1001    | AC-2     | SQL Injection     | SQL vulnerability in DB   | AWS Inspector   | Plugin-12345      | db1.example.com  | John Doe         | Additional Funding | ...  |
| 1002    | SC-12    | Misconfigured TLS | TLS 1.0 enabled on server | Tenable         | Plugin-67890      | web1.example.com | Jane Smith       | N/A                | ...  |
