# Radiology Teaching Atlas

Interactive, specialist-level **multi-system radiology teaching atlas** designed for **radiology specialists, MSK fellows, and residents**, hosted live on GitHub Pages.

## Live Atlas Hub
**[Open the Radiology Teaching Atlas Hub](https://ashrafmansour192-del.github.io/radiology-teaching-atlas/)**

| Series | Module | Direct Link | Status |
| :--- | :--- | :--- | :--- |
| **Series 01** | **MRI Shoulder (v3.1)** | [Open MRI Shoulder](https://ashrafmansour192-del.github.io/radiology-teaching-atlas/shoulder/) | Live (3D 35 meshes + 143 images) |
| **Series 02** | **Wrist, Hand & Fingers Ultrasound** | [Open Wrist, Hand & Fingers US](https://ashrafmansour192-del.github.io/radiology-teaching-atlas/wrist-hand-us/) | Live (45 high-res images) |
| **Series 03–06** | MRI Knee · Spine · Neuro · Body / Abdomen | Coming soon via the same Hub | Roadmap |

## Architecture & Core Features
- **Single Master Hub (`/`):** Shared dark/light PACS theme (`localStorage` key `atlas-theme`), top module-switcher strip across live modules, and roadmap cards for upcoming systems.
- **High-Resolution External Asset Libraries:** Peer-reviewed, open-access clinical images stored cleanly under `shoulder/assets/images/` (143 JPEGs: 116 continuous 3T DICOM slices + 27 clinical figures), `shoulder/assets/models/shoulder_3d.glb` (480 KB, 35 separate anatomical meshes), and `wrist-hand-us/assets/images/` (45 JPEGs). Zero AI-generated fake scans.
- **Interactive 3D Shoulder + Click-to-Identify 3T DICOM (Series 01 Tab 1):** Free 360° rotatable 3D shoulder anatomy model with fixed Axial/Coronal/Sagittal slicing planes, layer peeling, and dual test layouts (**Option 1: Side-by-Side Sync** and **Option 2: Single Viewport Mode Tabs**). Both 3D and real 3T MRI start completely silent/unlabelled — **click any structure directly** to reveal only its name and MRI pearl.
- **Full-Screen PACS / US Lightbox:** Click any clinical image (or `🔍 Full-Screen` / `🔍 Zoom`) for full-screen review with **Brightness / Contrast**, **Invert**, **1× / 1.5× / 2× zoom**, and toggleable pins.
- **Multimodal Pathology Cards (Tab 3):** Structured **Definition**, interactive modality tabs (**X-ray · CT / DECT · MRI/MRA · Ultrasound / Power Doppler**) with modality-linked descriptions, grading tables, and **click-to-expand inline SVG diagrams**.
- **Interactive Diagnostic Tools & Unlabelled Cases:** Copyable reporting templates, calculators (e.g., Median Nerve CSA & WFR in Series 02), interactive anatomical SVG maps, 6 unlabelled case challenges per module, and curated external references.

---

## Module Highlights

### Series 01 — MRI Shoulder (v3.1) · `shoulder/`
- **Interactive 3D Right Shoulder (`shoulder_3d.glb`, 35 separate meshes, ~480 KB):** Bones (humerus, scapula, clavicle), rotator cuff muscles, biceps tendons & sheath, superficial muscles (deltoid heads, pec major/minor), subacromial/subdeltoid bursae, glenoid labrum, joint capsules, and ligaments (**SGHL, MGHL, IGHL, CHL, CA, AC/CC, transverse humeral, suprascapular/spinoglenoid**). Supports **Free 3D Rotate**, **Fixed Axial / Coronal / Sagittal slicing planes**, optional free-rotate cut plane, anatomy presets, layer peeling, Hide/Isolate, and **silent Click-to-Identify**.
- **Dual Test Layouts (live switcher in Tab 1):**
  - **Option 1 · Side-by-Side Sync:** 3D model + real 3T MRI next to each other with bidirectional click sync.
  - **Option 2 · Single Viewport Tabs:** One large frame switching cleanly between `3D Anatomy` and the 5 real 3T MRI sequences.
- **5 continuous single-patient 3T DICOM volumes (116 slices total)** in true radiological PACS orientation (`Left = R, Right = L` for axial/coronal; `S/I/A/P` for sagittal), defaulting to **Click-to-Identify Mode** (with optional `All Pins` and `Hidden` modes), preloaded slice cache, quick-jump pills, **Scroll vs. W/L drag**, **6 fps Cine**, **Zoom (1×/1.5×/2×)**, and **Invert**:
  - **Axial PD FS** (28 slices, Right shoulder, 3T Siemens Prisma, `Sup → Inf`)
  - **Axial T1 FS MRA** (26 slices, Left shoulder, 3T Siemens Skyra, `Sup → Inf`)
  - **Oblique Coronal PD FS** (21 slices, Left shoulder, 3T GE MR750w, `Ant → Post`)
  - **Oblique Coronal T2 FS** (23 slices, Left shoulder, 3T Siemens Skyra, `Ant → Post`)
  - **Oblique Sagittal T1 Y-View** (18 slices, Right shoulder, 3T Siemens Skyra, `Med → Lat`)
- Normal variants & pitfalls (Buford complex, sublabral foramen/recess, bare area, humeral head flattening, Assaki tubercle, LHBT pulley).
- Multimodal pathology (27 clinical pathology/variant figures): Bankart / Bony Bankart, True Hill-Sachs Impaction, full-thickness supraspinatus tear, Goutallier 0–4, subscapularis/LHBT pulley, ALPSA, HAGL, SLAP, adhesive capsulitis, AC joint pathology, and spinoglenoid paralabral cyst.

### Series 02 — Wrist, Hand & Fingers Ultrasound · `wrist-hand-us/`
- ESSR probe setup & anisotropy collapsible guide, **Volar Wrist (4 slices)**, **Dorsal Wrist (4 slices)**, and **Finger / Thumb (4 slices)** sweep viewer.
- Interactive **6 Dorsal Extensor Compartments SVG**, **A1–A5 Pulley SVG**, **8-zone ESSR checklist**, copyable **US report template**, and interactive **Median Nerve CSA & WFR calculator**.
- Variant & pitfall cards: Bifid median nerve + persistent median artery, accessory abductor digiti minimi (aADM) in Guyon’s canal, normal metacarpal bare-area pitfall, fibrolipomatous hamartoma (coaxial-cable sign), and normal thumb MCP UCL MRI reference.
- Multimodal pathology (9 entities): Carpal Tunnel Syndrome, De Quervain & Intersection Tenosynovitis, Trigger Finger / A1 Pulley & Bowstringing, Thumb UCL Tear / Stener Lesion, Ganglion Cyst vs. GCTTS, Rheumatoid Arthritis (OMERACT PD & erosions), Gout (double-contour, tophi, X-ray, DECT, MRI), ECU Subluxation & Tenosynovitis, and Guyon’s Canal Syndrome.

---

## Open-Access Image & 3D Model Attributions
All clinical images and 3D anatomical meshes are sourced from open-access, peer-reviewed PubMed Central articles and open scientific datasets under Creative Commons / Open Access licenses:

### Series 01 — MRI Shoulder (`shoulder/assets/`)
- **3D Model:** **Z-Anatomy / BodyParts3D** (© DBCLS; extracted right-shoulder subset via [human-almanac-3d](https://github.com/Ahmetreis4666/human-almanac-3d)), [z-anatomy.com](https://www.z-anatomy.com/) (CC-BY-SA-4.0)
0. **Akinci D’Antonoli T, et al.** *TotalSegmentator MRI Dataset v300 (3T Multi-Vendor Clinical Shoulder Volumes).* Radiology. 2025. [Zenodo 10.5281/zenodo.22688334](https://doi.org/10.5281/zenodo.22688334) (CC-BY 4.0)
1. **Kadi R, Milants A, Shahabpour M.** *Shoulder Anatomy and Normal Variants.* J Belg Soc Radiol. 2017. [PMC6251069](https://pmc.ncbi.nlm.nih.gov/articles/PMC6251069/) (CC-BY 4.0)
2. **Ashir A, et al.** *Magnetic resonance imaging of the shoulder.* Pol J Radiol. 2020. [PMC7509696](https://pmc.ncbi.nlm.nih.gov/articles/PMC7509696/) (CC-BY-NC)
3. **Yubran AP, et al.** *Rotator cuff tear patterns: MRI appearance and its surgical relevance.* Insights Imaging. 2024. [PMC10899560](https://pmc.ncbi.nlm.nih.gov/articles/PMC10899560/) (CC-BY 4.0)
4. **Ahmad Z, et al.** *Imaging Review of Subscapularis Tendon and Rotator Interval.* Radiol Res Pract. 2022. [PMC8767392](https://pmc.ncbi.nlm.nih.gov/articles/PMC8767392/) (CC-BY 4.0)
5. **Jana M, et al.** *Spectrum of magnetic resonance imaging findings in clinical shoulder instability.* Indian J Radiol Imaging. 2011. [PMC3137866](https://pmc.ncbi.nlm.nih.gov/articles/PMC3137866/) (CC-BY-NC)
6. **Santiago FR, et al.** *Imaging of shoulder instability.* Quant Imaging Med Surg. 2017. [PMC5594016](https://pmc.ncbi.nlm.nih.gov/articles/PMC5594016/) (CC-BY-NC)
7. **Herring A, et al.** *Mimickers of Hill-Sachs Lesions.* Can Assoc Radiol J. 2020. [PMC7415664](https://pmc.ncbi.nlm.nih.gov/articles/PMC7415664/) (CC-BY 4.0)
8. **Ooi MW, et al.** *Rotator cuff assessment on imaging.* J Clin Orthop Trauma. 2021. [PMC8102769](https://pmc.ncbi.nlm.nih.gov/articles/PMC8102769/) (CC-BY-NC)
9. **Farshad-Amacker NA, et al.** *The Primer for Sports Medicine Professionals on Imaging.* Sports Health. 2013. [PMC3548665](https://pmc.ncbi.nlm.nih.gov/articles/PMC3548665/) (CC-BY-NC)
10. **Khayyat G, et al.** *Adhesive capsulitis and ultrasound diagnosis, an inseparable pair.* J Ultrasound. 2022. [PMC10247624](https://pmc.ncbi.nlm.nih.gov/articles/PMC10247624/) (CC-BY 4.0)
11. **Pimenta M, et al.** *The role of MRI and Ultrasonography in Diagnosis and Treatment of Glenohumeral Adhesive Capsulitis.* Mediterr J Rheumatol. 2023. [PMC10201101](https://pmc.ncbi.nlm.nih.gov/articles/PMC10201101/) (CC-BY-NC)

### Series 02 — Wrist, Hand & Fingers Ultrasound (`wrist-hand-us/assets/images/`)
1. **Sahu et al.** *Journal of Ultrasonography.* 2023. [PMC10668937](https://pmc.ncbi.nlm.nih.gov/articles/PMC10668937/) (CC-BY-NC-ND 4.0)
2. **Serhal et al.** *Journal of Ultrasonography.* 2023. [PMC10668945](https://pmc.ncbi.nlm.nih.gov/articles/PMC10668945/) (CC-BY-NC-ND 4.0)
3. **Teh J.** *Journal of Ultrasonography.* 2012. [PMC4603238](https://pmc.ncbi.nlm.nih.gov/articles/PMC4603238/) (CC-BY-NC-ND)
4. **Campbell et al.** *British Journal of Sports Medicine.* 2013. [PMC3812850](https://pmc.ncbi.nlm.nih.gov/articles/PMC3812850/) (CC-BY-NC 3.0)
5. **Saran et al.** *Diagnostics.* 2025. [PMC11899079](https://pmc.ncbi.nlm.nih.gov/articles/PMC11899079/) (CC-BY 4.0)
6. **Lark et al.** *Hand (New York, N.Y.).* 2016. [PMC5480664](https://pmc.ncbi.nlm.nih.gov/articles/PMC5480664/) (Open Access)
7. **Girish et al.** *Arthritis.* 2013. [PMC3621383](https://pmc.ncbi.nlm.nih.gov/articles/PMC3621383/) (CC-BY 3.0)
8. **Vassa et al.** *Polish Journal of Radiology.* 2020. [PMC7509702](https://pmc.ncbi.nlm.nih.gov/articles/PMC7509702/) (CC-BY-NC-ND 4.0)

---
*Educational reference only; not intended for direct patient diagnosis.*
