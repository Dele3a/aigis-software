# AIGIS SOFTWARE - Complete Product Design & UI Specification v1.0

**Date:** January 16, 2026  
**Version:** Full Platform (Demo + Complete Vision)  
**Status:** Product Blueprint for Development

---

## Executive Summary

AIGIS is a **complete structural intelligence platform** that transforms raw field data into a **4D digital twin** (3D + time) of physical structures, delivering:

1. **Automatic 4D reconstruction** from photos/videos (drone/camera).
2. **AI pathology detection & precise localization** on the 3D model.
3. **IoT sensor fusion** for real-time structural health monitoring (SHM).
4. **Finite Element Method (FEM) simulation** for pathology evolution and intervention impact.
5. **Normative engineering intelligence** with standards traceability (Eurocode, ACI, etc.).
6. **Decision support** for maintenance, repair, and replacement (MR&R) planning.

**Demo v1** (4 weeks): Core detection + 2D mapping + reports.  
**Full Platform v2** (12-18 months): 4D digital twin + FEM + IoT.

---

## 1. System Architecture & Data Flow

```
Raw Inputs → Processing → Digital Twin → Analysis → Outputs
├── Photos/Videos (drone/camera) → 3D Reconstruction → Pathology Mapping → FEM Simulation → Reports
├── IoT Sensors (strain, vibration) → Real-time Fusion → SHM Dashboard → Alerts
└── Engineering Rules → Normative Assessment → Decision Support
```

**Core Principle:** Every output traces back to raw data + engineering rules (no black box AI).

---

## 2. Complete Feature Matrix

| Module | Demo v1 (4 weeks) | Full Platform v2 |
|--------|-------------------|------------------|
| **Structure Management** | Basic (name, type, material) | Full hierarchy + BIM import |
| **Data Ingestion** | Photo upload | Drone video + IoT streams |
| **Digital Twin** | 2D photo grid | 4D reconstruction (3D + time) |
| **Pathology Detection** | Cracks (YOLOv8s) | 10+ types + segmentation |
| **Spatial Mapping** | Photo grid | 3D model projection |
| **Engineering Rules** | EN 13577 crack severity | Multi-standard + risk indices |
| **FEM Simulation** | - | COMSOL/PyFEM integration |
| **IoT/SHM** | - | Real-time sensor fusion |
| **Reporting** | PDF reports | Interactive dashboards + BIM export |

---

## 3. User Roles & Permissions

| Role | Capabilities |
|------|--------------|
| **Field Inspector** | Data capture (photos, videos, IoT), inspection tagging |
| **Structural Engineer** | Review results, validate pathology, run simulations |
| **Asset Manager** | Portfolio view, maintenance planning, reports |
| **Admin** | Users, standards, model management |

---

## 4. Complete UI Flow & Screens

### 4.1 Loading Screen
**Purpose:** Brand introduction and status.

**Elements:**
- AIGIS logo (dark blue metallic).
- Tagline: "Structural Intelligence Platform".
- Loading animation (structure model assembling).
- Version: "v1.0 Demo".

**Interactions:**
- Auto-progresses to Dashboard when app initializes.
- Shows version and build number.

---

### 4.2 Main Dashboard
**Purpose:** Overview of all managed structures.

**Layout:**
- **Top Navigation Bar:**
  - Logo "AIGIS" (left, clickable → Dashboard)
  - Menu items: Dashboard | Structures | Inspections | Reports | Simulations | Settings
  - User profile (right corner) + Sign out

- **Left Sidebar:**
  - Quick stats cards:
    - Total Structures
    - Total Inspections
    - Alerts/Pending Actions
    - Storage Used
  - Collapsible navigation

- **Main Content Area:**
  - Title: "Your Structures"
  - Project cards (grid layout, responsive):
    - Each card shows:
      - Structure photo (thumbnail)
      - Name
      - Type (Bridge Deck, Pavement, etc.)
      - Last inspection date
      - Severity indicator (red/yellow/green)
      - Action buttons: View | Edit | Inspect

- **Right Sidebar:**
  - Recent activity feed (last 5 events)
  - Quick actions: + New Structure | + New Inspection
  - Notifications

**Interactions:**
- Click project card → Structure Detail Page
- "+ New Structure" → New Structure form
- Click inspection timestamp → Inspection Results
- Search bar filters structures by name/type
- Sorting options: by date, severity, name

---

### 4.3 Structure Detail Page
**Purpose:** Manage one structure's digital twin and history.

**Layout:**
- Top section: Structure name, type, location, year built, materials
- **Tab Navigation (5 tabs):**

#### Tab 1: Overview
- 3D model viewer (placeholder for digital twin in v2)
- Pathology heatmap (intensity = damage density)
- Key metrics: Total pathologies, severity breakdown, safety status
- Last 3 inspections summary

#### Tab 2: Inspections
- Timeline of inspection campaigns
- Table: Date | Inspector | # Images | # Pathologies | Severity | Download Report
- Sorting, filtering, export options
- Comparison tool: Select 2 inspections → side-by-side view

#### Tab 3: Sensors (v2)
- Live IoT data display:
  - Strain gauges (current strain, threshold alert)
  - Accelerometers (vibration, frequency)
  - Temperature probes (ambient and internal)
- Real-time graphs (24h, 7d, 30d trends)
- Alarm log

#### Tab 4: Simulations (v2)
- List of completed FEM simulations
- Scenario comparison (Do Nothing vs. Repair vs. Replace)
- Stress contours, deformation results
- Time-evolution predictions

#### Tab 5: Reports
- Generated documents (PDF list)
- Download, email, share options
- Report version history

---

### 4.4 New Structure Form
**Purpose:** Define a new asset.

**Form Fields:**
```
Section 1: Basic Info
├── Name (text input, required)
├── Type (dropdown: Bridge Deck, Pavement, Building, Tunnel, required)
├── Location (GPS picker or text address)
├── Construction Year (year input)

Section 2: Materials & Geometry
├── Main Material (dropdown: Concrete, Asphalt, Steel, Mixed)
├── Dimensions (optional)
│   ├── Length (m)
│   ├── Width (m)
│   ├── Height (m)
├── Components (optional, array)
│   ├── Component Name
│   ├── Component Type
│   ├── Dimensions

Section 3: Advanced (Optional)
├── BIM File Upload
├── Environmental Exposure (dropdown: Urban, Coastal, Marine, Industrial)
├── Usage Class (light, standard, heavy traffic)

Section 4: Metadata
├── Owner/Operator (text)
├── Responsible Engineer (text)
├── Standards to Apply (multi-select: EN13577, ACI, AASHTO)
```

**Buttons:**
- Cancel (return to Dashboard)
- Save Draft
- Create Structure (save and proceed)

**Validations:**
- Required fields marked with *
- Date must be < today
- GPS coordinates validated
- File upload max 500MB

---

### 4.5 New Inspection
**Purpose:** Capture field data for analysis.

**Multi-Step Workflow:**

#### Step 1: Session Info
```
Form:
├── Inspection Date (date picker, default = today)
├── Inspector Name (text, autocomplete from past)
├── Weather Conditions (dropdown: Clear, Cloudy, Rainy)
├── Equipment Used (multi-select: Smartphone, DSLR, Drone, GoPro)
├── Notes (textarea, optional)
├── GPS Reference Point (optional, for drone flights)
```

#### Step 2: Data Upload
- **Main drag-and-drop zone:**
  - "Drop inspection photos/videos here or click to browse"
  - Accepts: JPG, PNG, MP4, AVI
  - Max file size: 100 MB per file
  - Progress bar for each upload

- **File list:**
  - Shows uploaded files with thumbnails
  - Delete option per file
  - Estimated storage

- **Optional metadata per file:**
  - Camera distance (m) — for scale calibration
  - GPS coordinates (auto-filled if available)
  - Timestamp (auto-extracted from EXIF)

#### Step 3: Analysis Options
```
├── Detection Confidence Threshold (slider: 0.3 - 0.95, default 0.7)
├── Pathology Types to Detect (multi-select)
│   ├── Cracks
│   ├── Spalling
│   ├── Corrosion
│   └── Other
├── Standards to Apply (multi-select)
│   ├── EN 13577
│   ├── ACI Standards
│   └── Custom Rules
├── Generate 3D Model (checkbox, v2 feature)
├── Estimate grid size (3x3, 4x4, 5x5)
```

#### Step 4: Review & Submit
- Summary of uploaded files
- Estimated processing time (10 min for 10 photos)
- Buttons: Back | Cancel | Start Analysis

**During Analysis:**
- Progress bar with status (Uploading → Processing → Detecting → Mapping → Generating Report)
- Live logs of detected issues
- Estimated time remaining

---

### 4.6 Inspection Results & Dashboard
**Purpose:** Review automatic analysis with interactive visualization.

**Layout: 3-Column (Left Sidebar, Main, Right Details)**

#### Left Column: Summary Stats
```
Cards:
├── Total Pathologies Detected: 12
├── Severity Distribution (Pie Chart)
│   ├── Negligible: 3 (25%)
│   ├── Minor: 5 (42%)
│   ├── Moderate: 3 (25%)
│   ├── Severe: 1 (8%)
├── Overall Condition: 🟡 MODERATE
├── Recommended Priority Action
│   └── "Schedule repair within 3-6 months"
├── Confidence Score: 87%
├── Processing Time: 2m 14s
```

#### Center Column: Damage Inventory Table
```
Table (sortable, filterable):
┌─────┬──────────┬──────────┬────────────┬──────────┬──────────────────┐
│ ID  │ Image    │ Type     │ Severity   │ Location │ Confidence       │
├─────┼──────────┼──────────┼────────────┼──────────┼──────────────────┤
│ 1   │ Photo_01 │ Crack    │ Moderate   │ B2       │ 92%              │
│ 2   │ Photo_01 │ Crack    │ Minor      │ C3       │ 87%              │
│ 3   │ Photo_02 │ Spalling │ Severe     │ A1       │ 94%              │
│ 4   │ Photo_03 │ Crack    │ Negligible │ B1       │ 81%              │
└─────┴──────────┴──────────┴────────────┴──────────┴──────────────────┘

Columns sortable by clicking header.
Rows expandable (click → details panel opens on right).
Filter buttons: All | Cracks | Spalling | Corrosion
```

#### Right Column: Image Viewer & Details
```
Primary: Image Display
├── Selected image (full size, responsive)
├── 3x3 or 4x4 grid overlay with labels (A1-C3)
├── Bounding boxes around detected pathologies (colored by severity)
│   ├── Red: Severe
│   ├── Orange: Moderate
│   ├── Yellow: Minor
│   ├── Green: Negligible
├── On hover: Show pathology details (type, confidence, dimensions)

Secondary: Pathology Details Panel
├── When a table row is selected:
│   ├── Pathology Type: Crack
│   ├── Severity: Moderate
│   ├── Estimated Width: 1.5 mm
│   ├── Estimated Length: 450 mm
│   ├── Grid Location: B2
│   ├── Confidence: 92%
│   ├── Recommended Action: "Repair within 3-6 months"
│   ├── Standard Reference: EN 13577:2011
│   └── [View on Map] button → shows location on 3D model
```

**Bottom Actions:**
```
├── [Download PDF Report] → generates and downloads PDF
├── [Export CSV] → exports damage table
├── [Re-analyze] → re-run detection with different settings
├── [Compare to Previous] → side-by-side with last inspection
└── [Save & Archive] → mark inspection as complete
```

---

### 4.7 PDF Report (Generated Document)
**Purpose:** Professional, legally compliant inspection report.

**Report Structure (A4, Portrait):**

```
═══════════════════════════════════════════════════════════════════
                    AIGIS STRUCTURAL ASSESSMENT REPORT
═══════════════════════════════════════════════════════════════════

Header Section:
┌─────────────────────────────────────────────────────────────────┐
│ AIGIS Software | Structural Intelligence Platform              │
│ Report Generated: January 16, 2026 | Report ID: INS-2026-0142  │
└─────────────────────────────────────────────────────────────────┘

Section 1: STRUCTURE INFORMATION
├── Name: Pont de Champs-sur-Marne
├── Type: Bridge Deck
├── Location: Champs-sur-Marne, Île-de-France, France
├── GPS: 48.8564° N, 2.8560° E
├── Construction Year: 1985
├── Main Material: Reinforced Concrete
├── Last Inspection: January 14, 2026
└── Inspection Duration: 45 minutes

Section 2: INSPECTION SUMMARY
├── Inspector: Jean Dupont
├── Number of Images Processed: 12
├── Total Pathologies Detected: 12
├── Overall Condition Rating: 🟡 MODERATE
├── Confidence Score: 87%
└── Processing Time: 2m 14s

Section 3: SEVERITY SUMMARY
┌──────────────────┬─────────┬──────────────────────────┐
│ Severity Level   │ Count   │ Recommendation           │
├──────────────────┼─────────┼──────────────────────────┤
│ Negligible       │ 3 (25%) │ Monitor during next visit│
│ Minor            │ 5 (42%) │ Inspect within 12 months │
│ Moderate         │ 3 (25%) │ Repair within 3-6 months │
│ Severe           │ 1 (8%)  │ Urgent - Repair now      │
└──────────────────┴─────────┴──────────────────────────┘

Severity Distribution Chart (Pie):
    Negligible: 25% 🟢
    Minor: 42% 🟡
    Moderate: 25% 🟠
    Severe: 8% 🔴

Section 4: PATHOLOGY INVENTORY
[Detailed table of all detected damages]
┌────┬─────────┬──────────┬────────────┬──────────┬─────────────────────┐
│ ID │ Image   │ Type     │ Severity   │ Location │ Recommended Action  │
├────┼─────────┼──────────┼────────────┼──────────┼─────────────────────┤
│ 1  │ Photo_01│ Crack    │ Moderate   │ B2       │ Repair 3-6 months   │
│ 2  │ Photo_01│ Crack    │ Minor      │ C3       │ Monitor 12 months   │
│ 3  │ Photo_02│ Spalling │ Severe     │ A1       │ Urgent repair       │
│ 4  │ Photo_03│ Crack    │ Negligible │ B1       │ Monitor             │
│ 5  │ Photo_04│ Crack    │ Moderate   │ C2       │ Repair 3-6 months   │
│ 6  │ Photo_05│ Crack    │ Minor      │ A2       │ Monitor 12 months   │
│ 7  │ Photo_06│ Spalling │ Minor      │ B3       │ Monitor 12 months   │
│ 8  │ Photo_07│ Crack    │ Minor      │ C1       │ Monitor 12 months   │
│ 9  │ Photo_08│ Crack    │ Moderate   │ A3       │ Repair 3-6 months   │
│ 10 │ Photo_09│ Crack    │ Negligible │ B1       │ Monitor             │
│ 11 │ Photo_10│ Corrosion│ Minor      │ C3       │ Monitor 12 months   │
│ 12 │ Photo_11│ Crack    │ Minor      │ B2       │ Monitor 12 months   │
└────┴─────────┴──────────┴────────────┴──────────┴─────────────────────┘

Section 5: SPATIAL MAPPING
[Page shows images with grid overlays and marked damages]
- Image 1: Photo_01.jpg
  └─ Grid overlay (3x3) showing location B2, C3 with damage boxes
- Image 2: Photo_02.jpg
  └─ Grid overlay (3x3) showing location A1 with damage box
- [Additional images...]

Section 6: DETAILED DAMAGE ANALYSIS

Damage #1: Crack in B2 of Photo_01
├── Type: Longitudinal Crack
├── Severity: MODERATE
├── Estimated Width: 1.5 mm
├── Estimated Length: 450 mm
├── Confidence Score: 92%
├── Photo Location: Grid B2
├── Assessment: Crack width exceeds 1 mm threshold per EN 13577
├── Recommended Action: "Repair within 3-6 months"
├── Estimated Cost Impact: Medium
└── Reference Standard: EN 13577:2011, Section 5.3

[Detailed analysis for all pathologies...]

Section 7: EXECUTIVE SUMMARY & RECOMMENDATIONS

Overall Assessment:
The structure shows MODERATE damage levels consistent with its age
and environmental exposure. The severe spalling at location A1 in
Photo_02 requires urgent attention within the next month.

Priority Actions:
1. URGENT (This Month): Address spalling at A1 - risk of further deterioration
2. HIGH (3-6 Months): Repair moderate cracks (B2, C2, A3)
3. MEDIUM (12 Months): Monitor minor cracks and schedule follow-up inspection

Maintenance Plan:
├── Immediate: Structural evaluation of spalling area
├── 3-6 Months: Crack repair using epoxy injection
├── 6-12 Months: Follow-up visual inspection
└── Annual: Full inspection recommended

Maintenance Cost Estimate:
├── Urgent (Spalling): €3,000 - €5,000
├── Moderate (Cracks): €2,000 - €3,500
├── Minor (Monitoring): Included in annual inspection
└── Total Estimated Cost: €5,000 - €8,500

Section 8: METHODOLOGY & STANDARDS
├── Detection Method: AI-powered image analysis (YOLOv8s)
├── Severity Classification: EN 13577:2011 (Concrete Inspection)
├── Localization Method: Photo grid mapping (3x3 grid per image)
├── Confidence Threshold: 70% (detections shown)
└── Report Generated: AIGIS Software v1.0

Section 9: LIMITATIONS & DISCLAIMERS
├── This report is based on visual analysis of surface conditions
├── IoT sensor data not included in this analysis (v2 feature)
├── Full structural capacity assessment requires FEM simulation (v2 feature)
├── Professional engineer review recommended before major interventions
├── AIGIS recommendations complement but do not replace professional judgment

Section 10: NEXT STEPS
├── Schedule follow-up inspection in 6 months
├── Contact structural engineer for spalling assessment
├── Monitor crack development between inspections
├── Consider IoT sensor installation for continuous monitoring

═══════════════════════════════════════════════════════════════════
Report Generated By: AIGIS Software v1.0
Date: January 16, 2026
Inspector: Jean Dupont
===================================================================
```

---

### 4.8 Digital Twin Viewer (Full Platform v2)
**Purpose:** Explore the 4D model and pathology layers.

**Layout: 3D Canvas + Control Panels**

**Central 3D Viewport:**
- Interactive 3D model of structure (mesh from photogrammetry)
- Multiple viewing modes:
  - Solid model
  - Wireframe
  - Textured (original photos applied)
  - Pathology heatmap (intensity = damage density)

**Top Toolbar:**
```
├── View Modes: [Solid] [Wireframe] [Textured] [Heatmap]
├── Layer Toggles: [Cracks ✓] [Spalling ✓] [Corrosion] [All Pathologies ✓]
├── Display Options: [Labels] [Measurement Tools] [Grid] [Annotations]
├── Screenshot/Export buttons
└── Help
```

**Left Control Panel:**
```
Section 1: Navigation
├── Orbit (mouse drag)
├── Pan (middle mouse)
├── Zoom (scroll or +/-)
├── Reset View button
├── Pre-set views: Front | Back | Top | Bottom | Isometric

Section 2: Time Slider (for temporal evolution)
├── Timeline showing inspections over time
├── Drag slider to see model evolution
├── Opacity slider for historical comparison

Section 3: Pathology Layers
├── Cracks
│   ├── Severity filter: All | Negligible | Minor | Moderate | Severe
│   ├── Color-coded by severity (green → red)
│   ├── Count: 45 total
├── Spalling
│   ├── Severity filter (same)
│   ├── Count: 8 total
├── Corrosion
│   ├── Count: 3 total
└── [Custom Layer Editor] (v2 advanced)
```

**Right Details Panel:**
```
When pathology marker is clicked:

Pathology Details:
├── ID: CRACK_001
├── Type: Longitudinal Crack
├── Severity: MODERATE
├── First Detected: Jan 10, 2026 (Inspection #3)
├── Last Updated: Jan 16, 2026 (Inspection #5)
├── 3D Location: (X: 12.5m, Y: 5.2m, Z: 0.3m)
├── Estimated Dimensions:
│   ├── Length: 1250 mm
│   ├── Width: 2.1 mm
│   └── Depth: Est. 5 mm (FEM estimate)
├── Trend: ⬆️ Growing (2% per month)
├── Recommended Action: Repair within 3-6 months
├── Confidence Score: 92%
└── [View in Simulation] [Generate Report] [Add Note]
```

**Bottom Timeline:**
```
Inspection Campaign Timeline:
[Jan 5] —— [Jan 10] —— [Jan 15] —— [Jan 16]
  #1         #2         #3         #4
  5 cracks   8 cracks   12 cracks  15 cracks
  (1 new)    (4 new)    (3 new)
```

**Measurement & Annotation Tools:**
- Distance tool (click 2 points → distance shown)
- Area tool (draw polygon → area calculated)
- Note tool (add text annotations with timestamps)
- Section view (cut through model, show internal structure)

---

### 4.9 FEM Simulation Interface (Full Platform v2)
**Purpose:** Predict pathology evolution and intervention impact.

**Left Panel: Scenario Builder**
```
Scenario 1: Current State (Baseline)
├── Load Case: Design Live Load
├── Material Degradation: 2% annual loss (EN 13577)
├── Pathologies: All detected (from latest inspection)
└── Projection: 5 years, 10 years, 20 years

Scenario 2: No Intervention
├── [Copy from Scenario 1]
├── Result: Stress increase 15% in 5 years
├── Prediction: Safety factor drops to 1.2 (threshold: 1.5)
└── Recommendation: Urgent intervention required

Scenario 3: Repair Cracks
├── Intervention: Epoxy injection in all cracks
├── Cost: €3,500
├── Timeline: Month 3
├── New Material Properties: Restored crack stiffness
├── Result: Stress increase 5% in 5 years
└── Prediction: Safety factor remains > 1.5

Scenario 4: Full Rehabilitation
├── Intervention: Replace 30% of deck area
├── Cost: €45,000
├── Timeline: Month 6
├── Result: Stress reduced to initial state
└── Safety factor: 2.1 (excellent)
```

**Center: 3D Simulation Results**
```
Visualization modes:
├── Stress Contours (von Mises, Principal, Shear)
├── Deformation (scaled for visibility)
├── Safety Factor Distribution
├── Crack Propagation Overlay
└── Temperature & Strain Fields
```

**Right Panel: Scenario Comparison**
```
Comparison: Scenario 1 vs. Scenario 3

Timeline Comparison (10 years):
┌──────┬────────────────┬──────────────────┐
│ Year │ Scenario 1     │ Scenario 3       │
│      │ No Intervention│ Crack Repair     │
├──────┼────────────────┼──────────────────┤
│ 0    │ SF: 1.5        │ SF: 1.5          │
│ 2    │ SF: 1.4        │ SF: 1.48         │
│ 4    │ SF: 1.3        │ SF: 1.45         │
│ 6    │ SF: 1.2 ⚠️     │ SF: 1.42         │
│ 8    │ SF: 1.1 🔴     │ SF: 1.4          │
│ 10   │ SF: 1.0 ❌     │ SF: 1.38         │
└──────┴────────────────┴──────────────────┘

Cost-Benefit Analysis:
├── Repair Cost: €3,500
├── Avoided Replacement Cost: €45,000
├── ROI: 1185% over 10 years
└── Recommendation: REPAIR NOW
```

**Bottom: Run Simulation**
```
├── [Run Simulation] (starts FEM solver, ~5-10 min)
├── [Cancel]
├── [Export Results] (CSV, STEP file)
└── Progress: 45% complete (6.3 min elapsed)
```

---

### 4.10 IoT/SHM Real-Time Dashboard (Full Platform v2)
**Purpose:** Live monitoring of structural health.

**Top Summary Cards:**
```
┌────────────────────────────────────────────────────────────┐
│ LIVE STRUCTURAL HEALTH STATUS                              │
├────────────────────────────────────────────────────────────┤
│ Overall Health: 🟡 MODERATE (No critical alerts)          │
│ Last Update: 2 minutes ago (automatic every 5 min)        │
└────────────────────────────────────────────────────────────┘

Quick Gauges:
┌──────────────────┬──────────────────┬──────────────────┐
│ MAX STRAIN       │ VIBRATION        │ TEMPERATURE      │
│ 850 µε / 1000µε │ 2.3 mm/s / 5.0   │ 18°C / 25°C     │
│ 🟢 NORMAL       │ 🟡 ELEVATED      │ 🟢 NORMAL       │
└──────────────────┴──────────────────┴──────────────────┘
```

**Sensor Grid:**
```
Structure Plan View (Top-Down):
[Showing sensor locations on structure diagram]
├── Strain Gauge #1 (Deck Mid-Span): 850 µε ← Current
├── Strain Gauge #2 (Pier): 650 µε
├── Accelerometer #1 (Deck): 2.3 mm/s ⬆️ Trending up
├── Accelerometer #2 (Pier): 1.1 mm/s ✓
├── Temperature Probe #1: 18°C
└── Temperature Probe #2: 17°C
```

**Live Data Graphs:**
```
Chart 1: Strain History (24 hours)
┌─────────────────────────────────────────────┐
│ Strain (µε)                                 │
│ 1200 ┤                    .-.-.-.-.-.-.     │
│      │                   /           \      │
│ 900  ┤              .-.-.               .-. │
│      │             /                       │
│ 600  ┤         .--.                        │
│      │        /                            │
│ 300  ┤    .--.                             │
│      │   /                                 │
│ 0    └──────────────────────────────────── │
│      0h   6h   12h   18h   24h             │
│      Threshold: 1000 µε ┄┄┄┄┄┄┄┄ (OK)      │
└─────────────────────────────────────────────┘

Chart 2: Vibration History (7 days)
┌─────────────────────────────────────────────┐
│ Acceleration (mm/s)                         │
│ 5.0 ┤ ┄┄┄┄┄ WARNING LEVEL ┄┄┄┄┄           │
│ 3.0 ┤      ___    ___    ___              │
│ 2.0 ┤     /   \  /   \  /   \             │
│ 1.0 ┤____/     \/ \   \/ \____            │
│ 0.0 └──────────────────────────────────── │
│     Mon Tue Wed Thu Fri Sat Sun            │
└─────────────────────────────────────────────┘

Chart 3: Temperature History (30 days)
[Line graph showing seasonal variation]
```

**Alert Log:**
```
Recent Alerts (Last 7 Days):
┌────┬──────────────┬────────────┬────────────────────────────┐
│ #  │ Time         │ Severity   │ Message                    │
├────┼──────────────┼────────────┼────────────────────────────┤
│ 1  │ Today 14:32  │ 🟡 WARN   │ Vibration elevated to 2.8  │
│ 2  │ Today 10:15  │ 🟢 INFO   │ Heavy truck crossed deck   │
│ 3  │ Yesterday 08 │ 🟢 INFO   │ Temperature peak 22°C      │
│ 4  │ 3 days ago   │ 🟡 WARN   │ Strain spike (wind storm)  │
│ 5  │ 5 days ago   │ 🟢 INFO   │ Sensor #2 recalibrated     │
└────┴──────────────┴────────────┴────────────────────────────┘
```

**Anomaly Detection:**
```
ML-Detected Anomalies:
├── Pattern 1: Morning vibration peaks (7-9 AM) - NORMAL (rush hour)
├── Pattern 2: Temperature correlation with strain - EXPECTED
├── Pattern 3: Accelerometer #1 trending +3% per month - ⚠️ MONITOR
└── [View All Patterns]
```

---

## 5. Data Models & Database Schema

### Core Entities

```yaml
Structure:
  id: uuid (primary key)
  name: string
  type: enum [bridge_deck, pavement, building, tunnel]
  location: Point (GIS)
  year_built: integer
  materials: array[string]
  owner: string
  engineer_responsible: string
  created_at: timestamp
  updated_at: timestamp
  digital_twin_id: uuid (foreign key, nullable v2)
  components: array[Component] (v2)

Component (v2):
  id: uuid
  structure_id: uuid
  name: string
  type: enum [deck, pier, bearing, expansion_joint, ...]
  geometry: GIS polygon/polyline
  material: string
  parent_component_id: uuid (for hierarchies)

Inspection:
  id: uuid
  structure_id: uuid
  date: timestamp
  inspector_name: string
  notes: string
  weather: enum [clear, cloudy, rainy, snowy]
  equipment_used: array[string]
  status: enum [in_progress, completed, archived]
  data_sources: array[DataSource]
  analysis_results_id: uuid (foreign key)
  created_at: timestamp

DataSource:
  id: uuid
  inspection_id: uuid
  type: enum [photo, video, iot_stream, lidar]
  file_path: string
  file_size: integer
  metadata: json {camera_model, fps, resolution, gps, ...}
  upload_timestamp: timestamp

Pathology:
  id: uuid
  inspection_id: uuid
  component_id: uuid (v2, optional)
  type: enum [crack, spalling, corrosion, delamination, ...]
  severity: enum [negligible, minor, moderate, severe]
  confidence_score: float (0-1)
  location_2d: json {image_id, grid_cell, bbox_pixels}
  location_3d: Point (v2, optional)
  dimensions: json {width_mm, length_mm, depth_mm, area_cm2}
  standard_reference: string (e.g., "EN 13577:2011")
  recommended_action: string
  trend: enum [stable, growing, shrinking] (v2)
  created_at: timestamp

DigitalTwin (v2):
  id: uuid
  structure_id: uuid
  version: integer
  mesh_data: binary (3D mesh)
  texture_maps: array[Texture]
  pathology_layers: array[PathologyLayer]
  reconstruction_quality: float (0-1)
  created_from_inspection_id: uuid
  created_at: timestamp

Sensor (v2):
  id: uuid
  structure_id: uuid
  component_id: uuid
  type: enum [strain_gauge, accelerometer, temperature, gps, ...]
  location_3d: Point
  sensor_id: string (device identifier)
  calibration_factor: float
  threshold_warning: float
  threshold_critical: float
  last_reading_timestamp: timestamp
  last_reading_value: float

SensorReading (v2):
  id: uuid
  sensor_id: uuid
  value: float
  unit: string (µε, mm/s, °C, ...)
  timestamp: timestamp (high-frequency, may be stored separately in TimescaleDB)
  is_anomaly: boolean

SimulationScenario (v2):
  id: uuid
  structure_id: uuid
  name: string
  description: string
  load_case: string
  material_degradation_rate: float (% per year)
  interventions: array[Intervention]
  result_data: binary (FEM mesh + results)
  created_at: timestamp

Report:
  id: uuid
  inspection_id: uuid
  report_type: enum [inspection_summary, full_assessment, maintenance_plan]
  generated_at: timestamp
  generated_by: string (user or system)
  file_path: string (PDF)
  file_size: integer
  digital_twin_screenshots: array[string] (v2)
  simulation_results: uuid (v2, foreign key)
```

---

## 6. System Architecture & Tech Stack

### Demo v1 (Current 4-week plan)

**Frontend:**
- Framework: React 18 with TypeScript
- UI Library: Material-UI (MUI) for professional components
- 3D Viewer: Three.js (basic model display)
- State Management: Redux Toolkit
- Forms: React Hook Form
- Styling: Tailwind CSS + custom theme

**Backend:**
- Framework: FastAPI (Python 3.10+)
- ORM: SQLAlchemy with async support
- Database: PostgreSQL with PostGIS (spatial data)
- Task Queue: Celery for async jobs (optional demo)
- Authentication: JWT tokens (basic)

**Vision & AI:**
- Detection: YOLOv8s (PyTorch, fine-tuned on LCW dataset)
- Post-processing: OpenCV, NumPy, Scipy
- Model serving: FastAPI endpoints

**Rules Engine:**
- Framework: Custom Python rules engine
- Standards: EN 13577 encoded as decision trees
- JSON configuration for easy updates

**Reporting:**
- PDF Generation: ReportLab or WeasyPrint
- Data Export: CSV via Pandas
- PDF Templates: Jinja2

**Deployment:**
- Containerization: Docker + Docker Compose
- CI/CD: GitHub Actions (basic)
- Cloud: AWS EC2 or Google Cloud Run (optional)

### Full Platform v2 (12-18 month roadmap)

**Additional Components:**
- 3D Reconstruction: COLMAP + MVS-Net
- FEM Solver: PyFEM or COMSOL API
- Real-Time Communication: WebSockets + Socket.io
- Time-Series DB: TimescaleDB (sensor data)
- Message Queue: RabbitMQ or Redis Streams
- Advanced 3D: Babylon.js or Three.js r3f
- Cloud Scale: Kubernetes + Helm

---

## 7. API Endpoints (Demo v1)

### Structure Management
```
POST /api/v1/structures
├── Create new structure
├── Request: {name, type, location, year_built, materials}
└── Response: {id, created_at, ...}

GET /api/v1/structures
├── List all structures
└── Response: [{id, name, type, last_inspection, ...}, ...]

GET /api/v1/structures/{structure_id}
├── Get structure details
└── Response: {id, name, ..., inspections: [...]}

PUT /api/v1/structures/{structure_id}
├── Update structure
└── Response: {id, updated_at, ...}

DELETE /api/v1/structures/{structure_id}
└── Delete structure (archive)
```

### Inspections
```
POST /api/v1/structures/{structure_id}/inspections
├── Create new inspection
├── Multipart form: images[], metadata
└── Response: {id, status: "in_progress", ...}

GET /api/v1/structures/{structure_id}/inspections
├── List inspections for a structure
└── Response: [{id, date, status, pathology_count, ...}, ...]

GET /api/v1/inspections/{inspection_id}
├── Get inspection results
└── Response: {id, pathologies: [...], summary: {...}, ...}

GET /api/v1/inspections/{inspection_id}/report
├── Download PDF report
└── Response: File (application/pdf)
```

### Analysis
```
POST /api/v1/inspections/{inspection_id}/analyze
├── Trigger analysis (if not auto-run)
├── Request: {confidence_threshold, pathology_types, standards}
└── Response: {id, status: "processing", ...}

GET /api/v1/inspections/{inspection_id}/analysis-status
├── Check analysis progress
└── Response: {progress: 45%, estimated_time: "2m", ...}
```

### Pathologies
```
GET /api/v1/inspections/{inspection_id}/pathologies
├── Get list of detected pathologies
└── Response: [{id, type, severity, location, ...}, ...]

GET /api/v1/pathologies/{pathology_id}
├── Get pathology details
└── Response: {id, type, dimensions, confidence, trend, ...}

PUT /api/v1/pathologies/{pathology_id}
├── Validate/correct pathology (engineer review)
├── Request: {validated: true, corrected_severity, notes}
└── Response: {id, validated_by, validated_at, ...}
```

---

## 8. User Workflows & Interactions

### Workflow 1: Inspector Field Work (Data Capture)

**Time: ~45 minutes**

```
Inspector on Site:
1. Open AIGIS mobile app (future: v2)
2. Select structure (or create if new)
3. Log in with structure password
4. Start new inspection session
   ├── Set date/time (auto-set)
   ├── Enter inspector name
   ├── Take 10-15 photos systematically
   │   ├── Photo 1: Overall view
   │   ├── Photos 2-10: Detailed damage zones
   │   └── Photo 11: Reference scale (ruler/coin)
   └── Optional: record video walkthrough
5. Add notes: "Heavy traffic damage visible, weathering on south face"
6. Upload to server
7. Return to office

Expected Output: 12 images, ~50 MB, plus metadata
```

### Workflow 2: Remote Analysis (Automatic)

**Time: ~3 minutes (after upload)**

```
AIGIS Backend Processes:
1. Store images in `/data/inspections/{inspection_id}/`
2. Trigger YOLOv8s inference on GPU
   ├── Load fine-tuned model
   ├── Run detection on each image
   ├── Extract bounding boxes + confidence
   └── Save detection results as JSON
3. Apply rules engine
   ├── For each detection:
   │   ├── Estimate dimensions (pixels → mm)
   │   ├── Map severity (EN 13577 lookup)
   │   └── Determine action
   └── Save assessments
4. Generate spatial mapping
   ├── Divide images into 3x3 grid
   ├── Assign pathology to grid cell
   └── Create overlay images
5. Aggregate summary
   ├── Count pathologies by type & severity
   ├── Generate pie chart
   └── Determine priority action
6. Generate PDF report
7. Notify engineer: "Inspection analysis complete"

Expected Output: Assessment JSON, overlay images, PDF report
```

### Workflow 3: Engineer Review (Quality Control)

**Time: ~20 minutes**

```
Engineer Opens Web Dashboard:
1. Dashboard shows "New inspection: Pont de Champs-sur-Marne"
2. Click on inspection → Results page loads
3. Review summary stats (severity distribution, confidence scores)
4. Scan damage table for anomalies
   ├── Notice: "Confidence 62% for spalling in C3?"
   ├── Click row → Image viewer shows photo
   ├── Examine: Detection looks incorrect
   └── Mark as "False Positive" with note
5. Validate severe pathologies manually
   ├── Click "Severe" filter → 1 pathology shown
   ├── Review confidence (94%) and dimensions
   ├── Approve as valid
6. Download PDF report
7. Send to asset manager with recommendation
   ├── Email: "Review attached. Recommend urgent repair within 1 month."

Expected Output: Validated report, false positives corrected, recommendation sent
```

### Workflow 4: Asset Manager Maintenance Planning (v2)

**Time: ~1 hour (planning for multiple structures)**

```
Asset Manager Opens Dashboard:
1. View portfolio (20 bridges across Île-de-France)
2. Filter by urgency: "Show all with SEVERE pathologies"
3. Identify 3 bridges needing urgent repair
4. For each bridge:
   ├── Run FEM simulation: "What if we wait 6 months?"
   ├── Compare cost: Repair now (€3.5K) vs. Replace later (€45K)
   └── Decision: Repair now (ROI: 1185%)
5. Create maintenance plan:
   ├── Q1: Urgent repairs (3 bridges)
   ├── Q2-Q3: Moderate repairs (5 bridges)
   └── Q4: Monitoring only (12 bridges)
6. Generate budget report and present to city council

Expected Output: MR&R plan, cost projections, ROI analysis
```

---

## 9. Success Metrics & KPIs

### Performance Metrics

| Metric | Demo Target | Full Platform |
|--------|-------------|-----------------|
| Detection Accuracy (mAP) | 80% on cracks | 90% multi-type |
| 3D Reconstruction Accuracy | - | <5 cm error |
| Report Generation Time | <30 sec | <2 min (with FEM) |
| API Response Time (p95) | <500 ms | <300 ms |
| Database Query (p95) | <100 ms | <50 ms |
| Processing 10 photos | <2 min | - |
| Processing 100 photos + 3D | - | <30 min |

### User Adoption Metrics

| Metric | Target |
|--------|--------|
| Early adopter customers | 3-5 pilots (Demo v1) |
| Time to first inspection | <30 min (easy) |
| Time to actionable report | <5 min (automated) |
| User satisfaction (NPS) | >50 (good) |
| Report accuracy validation | >90% (engineer agree) |

### Business Metrics

| Metric | Target |
|--------|--------|
| Cost per inspection | <€50/hour labor reduction |
| Cost per report | <€20 software cost |
| ROI for customer (annual) | >300% (typical scenario) |
| Customer retention | >85% (12 months) |
| Platform uptime | 99.5% |

---

## 10. Competitive Advantage

### vs. Traditional Inspection Software [web:38][web:39]
```
AIGIS Advantage:
├── ✓ Automatic pathology detection (vs. manual photo logging)
├── ✓ Multi-type damage in one tool (vs. separate tools)
├── ✓ Standards-based severity (vs. subjective ratings)
├── ✓ 4D digital twin (vs. 2D static reports)
├── ✓ FEM integration (vs. separate engineering tools)
└── ✓ IoT fusion (vs. offline analysis only)
```

### vs. Generic AI Tools [web:45]
```
AIGIS Advantage:
├── ✓ Domain-specific (structures, not general objects)
├── ✓ Engineering-aware (standards, not just classification)
├── ✓ Normative traceability (explains why severity = "moderate")
├── ✓ Integrated workflow (not just API)
├── ✓ Professional output (legal, audit-ready reports)
└── ✓ Time dimension (evolution, not snapshots)
```

---

## 11. Development Roadmap

### Demo v1: Weeks 1-4 (Current)
- ✅ Structure + Inspection management (basic)
- ✅ Photo upload & storage
- ✅ YOLOv8s crack detection
- ✅ 2D grid spatial mapping
- ✅ EN 13577 severity rules
- ✅ PDF report generation
- ✅ Web interface (React)
- ✅ FastAPI backend
- ✅ Docker deployment

### MVP v1.5: Weeks 5-8
- Video frame extraction
- Multi-damage-type detection (spalling, corrosion)
- Comparison between inspections
- Mobile app (iOS/Android, field capture only)
- Authentication & user management
- Database backup & recovery

### Full Platform v2: Months 3-12
- 4D digital twin (photogrammetry)
- 3D model viewer & annotations
- IoT sensor integration & real-time SHM
- FEM simulation (COMSOL/PyFEM)
- Anomaly detection (ML on sensor streams)
- BIM import/export
- Kubernetes deployment
- Multi-tenant support
- Analytics & portfolio management

---

## 12. References & Standards

**Standards Implemented:**
- EN 13577:2011 — Concrete inspection and characterization
- EN 1992-1-1 (Eurocode 2) — Design of concrete structures
- ACI 318 — Building code requirements for reinforced concrete
- AASHTO — Bridge inspection standards (US)

**Technologies Used:**
- YOLOv8 (Ultralytics) — Real-time object detection
- COLMAP — 3D reconstruction from images
- PyFEM / COMSOL — Finite element analysis
- FastAPI — Python web framework
- PostgreSQL + PostGIS — Spatial database
- React + Three.js — Web frontend

---

## Conclusion

**AIGIS is not just an inspection tool—it's a structural intelligence platform.** By combining AI detection, engineering rules, 4D digital twins, FEM simulation, and IoT fusion, AIGIS transforms reactive maintenance into predictive, data-driven decision-making.

**Demo v1** (4 weeks) proves the core concept and acquires first customers.  
**Full Platform v2** (12 months) creates a defensible, scalable business.

---

**Document Version:** 1.0  
**Last Updated:** January 16, 2026  
**Author:** AIGIS Development Team  
**Status:** Ready for Implementation
