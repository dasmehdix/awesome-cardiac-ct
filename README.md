<p align="center"><img src="assets/banner.svg" alt="Awesome Cardiac CT – From voxels to vessels" width="100%"></p>

<h1 align="center">Awesome Cardiac CT <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a></h1>

<p align="center"><b><i>From voxels to vessels.</i></b></p>

<p align="center">
  <a href="#datasets">Datasets</a> •
  <a href="#papers">Papers</a> •
  <a href="#pretrained-models">Pretrained Models</a> •
  <a href="#challenges--benchmarks">Benchmarks</a> •
  <a href="#software--toolkits">Tools</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg" alt="License: CC0-1.0"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  <a href="https://doi.org/10.5281/zenodo.24948283"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24948283.svg" alt="DOI"></a>
</p>

A curated collection of public datasets, research papers, pretrained models, benchmarks, and open-source software for **Cardiac Computed Tomography (Cardiac CT)** and **Coronary CT Angiography (CCTA)**.

This repository focuses on artificial intelligence and deep learning applications in cardiac CT imaging, including coronary artery segmentation, vessel tracking, plaque analysis, stenosis detection, coronary artery calcium (CAC) scoring, CT-derived fractional flow reserve (CT-FFR), and cardiac anatomy segmentation.

What makes this list different: every entry aims to bring together the **paper, dataset, source code, and downloadable weights**, along with reported metrics and external validation status.

### Scope

| | |
|---|---|
| **Primary focus** | CCTA and coronary artery analysis |
| **Secondary focus** | Cardiac anatomy and cardiovascular imaging biomarkers (chambers, myocardium, valves, aorta, EAT/PAT) |
| **Supporting resources** | Chest CT and non-contrast CT datasets that are useful for cardiac analysis |
| **Out of scope** | Lung cancer, pulmonary nodules, COVID-19, and general lung disease |

### Legend

| Symbol | Meaning |
|:---:|---|
| ✅ | Available |
| ❌ | Not available |
| ⚠️ | Available on request / restricted access |
| — | Not stated by the source |

## Contents

- [Datasets](#datasets)
  - [Coronary CT Angiography (CCTA)](#coronary-ct-angiography-ccta)
  - [Cardiac Anatomy & Aorta](#cardiac-anatomy--aorta)
  - [Non-Contrast Cardiac CT](#non-contrast-cardiac-ct)
  - [Chest CT](#chest-ct)
  - [Synthetic Datasets](#synthetic-datasets)
- [Papers](#papers)
  - [Coronary Artery Segmentation](#coronary-artery-segmentation)
  - [Centerline Extraction & Vessel Tracking](#centerline-extraction--vessel-tracking)
  - [Coronary Artery Labeling](#coronary-artery-labeling)
  - [Lumen Segmentation](#lumen-segmentation)
  - [Plaque Segmentation & Classification](#plaque-segmentation--classification)
  - [Stenosis Detection & Quantification](#stenosis-detection--quantification)
  - [Coronary Artery Calcium Scoring](#coronary-artery-calcium-scoring)
  - [CT-FFR & Hemodynamic Analysis](#ct-ffr--hemodynamic-analysis)
  - [CAD Diagnosis & Risk Prediction](#cad-diagnosis--risk-prediction)
  - [Coronary Anomalies](#coronary-anomalies)
  - [Cardiac Chamber Segmentation](#cardiac-chamber-segmentation)
  - [Aortic Segmentation & Analysis](#aortic-segmentation--analysis)
  - [EAT & PAT Quantification](#eat--pat-quantification)
  - [Image Quality & Artifact Detection](#image-quality--artifact-detection)
  - [CT Reconstruction & Enhancement](#ct-reconstruction--enhancement)
  - [Foundation Models & VLMs](#foundation-models--vlms)
  - [Automatic Radiology Report Generation](#automatic-radiology-report-generation)
- [Pretrained Models](#pretrained-models)
  - [Coronary Arteries](#coronary-arteries)
  - [Coronary Artery Calcium](#coronary-artery-calcium)
  - [Cardiac Structures & Aorta](#cardiac-structures--aorta)
  - [Pericardium](#pericardium)
  - [Foundation Models & VLMs](#foundation-models--vlms-1)
- [Challenges & Benchmarks](#challenges--benchmarks)
- [Software & Toolkits](#software--toolkits)
  - [Vessel Analysis & Centerlines](#vessel-analysis--centerlines)
  - [CFD & Hemodynamics (CT-FFR)](#cfd--hemodynamics-ct-ffr)
  - [Segmentation Frameworks](#segmentation-frameworks)
  - [Viewers & Annotation](#viewers--annotation)
  - [Calcium Scoring & Quantification](#calcium-scoring--quantification)
  - [Synthetic Data & Reconstruction](#synthetic-data--reconstruction)
  - [Python Libraries & Meshing](#python-libraries--meshing)
- [Review Papers](#review-papers)
- [Clinical Guidelines](#clinical-guidelines)
- [Contributing](#contributing)
- [Citation](#citation)
- [License](#license)

---

## Datasets

Datasets are sorted newest first. All numbers are taken from the original source. Please check each dataset's own terms before use.

### Coronary CT Angiography (CCTA)

| Dataset | Year | Cases | Annotation | Format | Access | Paper | Link |
|---|:---:|:---:|---|:---:|:---:|:---:|:---:|
| **ImageCAS-X** – Refined lumen & centerline annotations for ImageCAS | 2026 | 800 | Lumen mask with 14 coronary segment labels, centerlines, surface meshes | NIfTI, VTK | ✅ | [arXiv](https://arxiv.org/abs/2608.30404) | [Zenodo](https://doi.org/10.5281/zenodo.21887809) · [GitHub](https://github.com/kitbransby/ImageCAS-X) · [Project](https://kitbransby.github.io/ImageCAS-X/) |
| **Enriching ImageCAS** – Coronary ostia landmarks and rooted centerline graphs | 2026 | 1,000 | Coronary ostia landmarks (1,000), rooted centerline graphs (999) | — | ✅ | [arXiv](https://arxiv.org/abs/2611.09714) | [Zenodo](https://doi.org/10.5281/zenodo.23243093) · [Project](https://hal9000-lab.github.io/Awakening-ImageCAS/) |
| **MultiD4CAD** – Multimodal Dataset of CT and Clinical Features for Coronary Artery Disease Analysis | 2025 | 118 | EAT & pericoronary adipose tissue segmentations, clinical risk factors (no coronary lumen labels) | — | ⚠️ | [Sci Data](https://doi.org/10.1038/s41597-025-05743-w) | [Zenodo](https://zenodo.org/records/15148653) |
| **CCA-200** – Coronary artery dataset (Yang et al.) | 2023 | 200 (20 public) | Coronary lumen mask | NIfTI | ✅ | [arXiv](https://arxiv.org/abs/2305.04208) | [Hugging Face](https://huggingface.co/datasets/MedHK23/CCA) |
| **ImageCAS** – A Large-Scale Dataset for Coronary Artery Segmentation | 2023 | 1,000 | Coronary artery mask (voxel-level) | NIfTI | ✅ | [CMIG](https://doi.org/10.1016/j.compmedimag.2023.102287) · [arXiv](https://arxiv.org/abs/2211.01607) | [Kaggle](https://www.kaggle.com/datasets/xiaoweixumedicalai/imagecas) · [GitHub](https://github.com/XiaoweiXu/ImageCAS-A-Large-Scale-Dataset-and-Benchmark-for-Coronary-Artery-Segmentation-based-on-CT) |
| **ASOCA** – Automated Segmentation of Coronary Arteries | 2023 | 40 (+20 test without labels) | Lumen mask, centerlines, surface meshes, calcium score & stenosis reports | NRRD, STL, VTP | ⚠️ | [Sci Data](https://doi.org/10.1038/s41597-023-02016-2) · [CMIG](https://doi.org/10.1016/j.compmedimag.2022.102049) | [Grand Challenge](https://asoca.grand-challenge.org/) · [UKDS](https://reshare.ukdataservice.ac.uk/855916/) · [UNSW](https://www.unsw.edu.au/research/svmg/resources/asoca-dataset) |
| **VMR** – Vascular Model Repository, coronary models | 2023 | 31 coronary CT models | Centerlines, segmentations, 3D models, meshes, CFD simulation results (incl. pediatric Kawasaki aneurysms, CABG grafts) | SimVascular project | ✅ | [J Med Devices](https://doi.org/10.1115/1.4025983) | [VMR](https://www.vascularmodel.com/) · [GitHub](https://github.com/SimVascular/vascularmodel) |
| **ImageALCAPA** – Anomalous Left Coronary Artery from the Pulmonary Artery | 2022 | 30 | Myocardium, LV, RV, PA, aorta, LCA, RCA | — | ✅ | [IEEE BIBM](https://doi.org/10.1109/BIBM55620.2022.9994951) | [Kaggle](https://www.kaggle.com/datasets/xiaoweixumedicalai/imagealcapa) · [GitHub](https://github.com/XiaoweiXu/ImageALCAPA-A-3D-Computed-Tomography-Image-Dataset-for-Automatic-Segmentation-of-ALCAPA) |
| **CCTA Mosaic Projection View dataset** (Ohio State) – coronary atherosclerosis detection | 2019 | 500 (300 / 100 / 100) | Normal vs. diseased label per artery | 2D images | ✅ | [J Digit Imaging](https://doi.org/10.1007/s10278-019-00267-3) | [Mendeley Data](https://data.mendeley.com/datasets/fk6rys63h9/1) |
| **CLS12** – Rotterdam Coronary Artery Stenoses Detection and Quantification Framework | 2013 | 48 (18 train / 30 test) | Lumen contours, stenosis detection & grading | — | ❌ | [MedIA](https://doi.org/10.1016/j.media.2013.05.007) | No longer available |
| **CAT08** – Rotterdam Coronary Artery Algorithm Evaluation Framework | 2009 | 32 (8 train / 24 test) | Centerlines of 4 vessels per scan | — | ❌ | [MedIA](https://doi.org/10.1016/j.media.2009.06.003) | No longer available |

<details>
<summary><b>ImageCAS details</b></summary>

- **Source:** Guangdong Provincial People's Hospital, China (2012–2018), Siemens 128-slice dual-source scanner
- **Population:** 1,000 patients (414 female, 586 male), adults (> 18 years)
- **Image size:** 512 × 512 × (206–275) voxels; in-plane resolution 0.29–0.43 mm², slice spacing 0.25–0.45 mm
- **Official split:** provided in [`imageCAS_data_split.xlsx`](https://github.com/XiaoweiXu/ImageCAS-A-Large-Scale-Dataset-and-Benchmark-for-Coronary-Artery-Segmentation-based-on-CT/blob/main/imageCAS_data_split.xlsx) (paper: 4-fold cross-validation, 750 train / 250 test)
- **Access:** public on Kaggle; the GitHub release is available on request by email
- **Note:** duplicate cases (folders ending in `(1)`) were removed in the April 2023 update. The original labels were reported to be inaccurate by ImageCAS-X (DSC 41.8% vs. refined labels); consider using the ImageCAS-X annotations.

</details>

<details>
<summary><b>ImageCAS-X details</b></summary>

- **Source:** 800 of the 1,000 ImageCAS scans (200 excluded for motion, step artefacts, poor contrast, etc.). CCTA volumes are **not** included: download them from [ImageCAS on Kaggle](https://www.kaggle.com/datasets/xiaoweixumedicalai/imagecas)
- **Annotations:** voxel-wise lumen mask with 14 segment classes (LM, LAD, LCx, D1, D2, OM1, OM2, IM, RCA, R-PDA, R-PLA, L-PDA, L-PLA, Other), centerlines with bifurcation/end flags, surface meshes, and scan-level descriptors (disease status, dominance, image quality)
- **Annotation process:** semi-automatic initialization, manually corrected slice by slice by four analysts with lead-analyst review (~470 hours in total)
- **Population:** 388 diseased / 412 non-diseased; image quality graded per scan
- **Official split:** 560 train / 80 val / 160 test; the test set was annotated twice for inter-observer analysis (DSC 92.8%)
- **Formats:** masks `.nii.gz`, centerlines and meshes `.vtk`, descriptors `.xlsx`
- **Extras:** benchmark code (MIT) and pretrained weights for the benchmarked methods are released

</details>

<details>
<summary><b>Notes on other CCTA datasets</b></summary>

- **ASOCA:** 20 normal and 20 diseased training cases (GE LightSpeed 64, ECG-gated), annotated by 3 experts with majority voting; the 20 test images have no public labels. Access is on request via Grand Challenge or the UK Data Service.
- **CCA-200:** only the 20 training cases are public; the 180 test cases are not released.
- **MultiD4CAD:** CCTA of 40 non-CAD and 78 CAD patients from Palermo, Italy. Access requires signing a data use agreement.
- **Enriching ImageCAS:** annotations only; download the CCTA images from ImageCAS. Open-weight localization models are released with the paper.
- **VMR:** the only public source found that pairs coronary CT images with CFD-ready geometry and simulation results. It also contains 40 image-free CTCA models derived from ASOCA.
- **CCTA Mosaic Projection View dataset:** 2D images of straightened coronary arteries (18 views per artery), not 3D volumes.
- **CAT08 / CLS12:** the original Rotterdam challenge website is offline and the data are no longer distributed. Listed for historical reference, since many papers report results on them.
- **Not listed:** *AAOCA* (Shiri et al., Nat Commun 2025): data restricted to IRB-approved requests; only code and 5 sample cases are on [GitHub](https://github.com/AI-in-Cardiovascular-Medicine/AAOCA). *PCCTA120* (Tu et al., IJCARS 2025): announced but not publicly released.

</details>

### Cardiac Anatomy & Aorta

| Dataset | Year | Cases | Annotation | Format | Access | Paper | Link |
|---|:---:|:---:|---|:---:|:---:|:---:|:---:|
| **AI-CVM Cardiac-CT** (CCT-FM, ImageCAS-based) | 2026 | 1,000 (+20 MM-WHS labels) | 14 structures: 4 chambers, LAA, LV myocardium, coronary arteries, aorta, pulmonary arteries & veins, SVC, IVC, epicardial & pericardial fat | NIfTI | ⚠️ | [arXiv](https://arxiv.org/abs/2607.11287) | [Hugging Face](https://huggingface.co/datasets/AI-CVM/Cardiac-CT) · [Website](https://ai-cvm.org/cardiac-ct-dataset/) |
| **AortaSeg-60** (Lausanne) | 2026 | 60 | Aorta masks (automatic, TotalSegmentator) across aneurysm, dissection, normal, venous and non-contrast groups | NIfTI | ✅ | — | [Zenodo](https://zenodo.org/records/18147026) |
| **CADS** – Comprehensive Anatomical Dataset and Segmentation | 2025 | 22,022 CT | 167 structures incl. chambers, myocardium, pericardium, aorta, pulmonary artery (mostly model-generated) | NIfTI | ⚠️ | [Nat Commun](https://doi.org/10.1038/s41467-026-78732-1) · [arXiv](https://arxiv.org/abs/2507.22953) | [Hugging Face](https://huggingface.co/datasets/mrmrx/CADS-dataset) |
| **CARE-WHS** – Whole Heart Segmentation track (CARE 2024–2025, successor of MM-WHS) | 2025 | 94 CT (40 / 30 / 54) + 132 MRI | LV, RV, LA, RA, myocardium, aorta, pulmonary artery | — | ⚠️ | — | [Challenge page](https://zmic.org.cn/care_2025/track3/) |
| **Public Cardiac CT Dataset featuring the Left Atrial Appendage** (ImageCAS-based) | 2025 | 998 | Myocardium, 4 chambers, aorta, pulmonary artery, LAA, coronary arteries, pulmonary veins | NIfTI | ✅ | [arXiv](https://arxiv.org/abs/2510.06090) | [GitHub](https://github.com/Bjonze/Public-Cardiac-CT-Dataset) |
| **TAVRP-PL** – TAVR Planning Pseudo-label CT dataset | 2025 | 578 | Aorta, aortic root, valve, LV, annulus, iliac arteries (pseudo-labels) | — | ✅ | [arXiv](https://arxiv.org/abs/2507.16573) | [Zenodo](https://doi.org/10.5281/zenodo.16274177) |
| **AortaSeg24** – Aortic Branches and Zones Segmentation Challenge | 2024 | 100 (50 train released) | 23 classes: 13 aortic branches + 10 SVS/STS aortic zones | — | ⚠️ | [arXiv](https://arxiv.org/abs/2502.05330) | [GitHub](https://github.com/mirthAI/AortaSeg24) · [Grand Challenge](https://aortaseg24.grand-challenge.org/) |
| **Type B Aortic Dissection CTA Collection** (Graz) | 2024 | 40 | True lumen, false lumen, main aortic branches | NRRD, STL | ✅ | [Sci Data](https://doi.org/10.1038/s41597-024-03284-2) | [figshare](https://doi.org/10.6084/m9.figshare.22269091) |
| **SAROS** – Sparsely Annotated Region and Organ Segmentation | 2024 | 900 CT | 13 body regions incl. pericardium and mediastinum (every 5th slice) | NIfTI | ✅ | [Sci Data](https://doi.org/10.1038/s41597-024-03337-6) | [TCIA](https://doi.org/10.25737/SZ96-ZG60) · [GitHub](https://github.com/UMEssen/saros-dataset) |
| **TotalSegmentator** dataset (v2.0.1) | 2023 | 1,228 | 117 classes incl. heart, aorta, LAA, pulmonary veins, great vessels | NIfTI | ✅ | [Radiol AI](https://doi.org/10.1148/ryai.230024) · [arXiv](https://arxiv.org/abs/2208.05868) | [Zenodo v2](https://zenodo.org/records/10047292) · [Zenodo v1](https://zenodo.org/records/6802614) · [GitHub](https://github.com/wasserth/TotalSegmentator) |
| **AVT** – Multicenter Aortic Vessel Tree CTA dataset | 2022 | 56 | Aortic vessel tree mask | NRRD | ✅ | [Data in Brief](https://doi.org/10.1016/j.dib.2022.107801) | [figshare](https://doi.org/10.6084/m9.figshare.14806362) |
| **Thoracic aorta CT dataset** (Saitta et al.) | 2022 | 465 (395 / 70) + 9 aneurysms | Thoracic aorta and proximal pulmonary arteries | NIfTI | ⚠️ | [J Digit Imaging](https://doi.org/10.1007/s10278-021-00535-1) | [Zenodo](https://zenodo.org/records/5992286) |
| **ImageTBAD** – Type-B Aortic Dissection CTA | 2021 | 100 | True lumen, false lumen, false lumen thrombus | — | ✅ | [Front. Physiol.](https://doi.org/10.3389/fphys.2021.732711) | [Kaggle](https://www.kaggle.com/datasets/xiaoweixumedicalai/imagetbad) · [GitHub](https://github.com/XiaoweiXu/Dataset_Type-B-Aortic-Dissection) |
| **Multi-structure CCTA segmentation** (Baskaran et al.) | 2020 | 206 (144 / 42 / 20) | Ascending & descending aorta, SVC, IVC, pulmonary artery, coronary sinus, RV wall, LA wall | — | ✅ | [PLOS ONE](https://doi.org/10.1371/journal.pone.0232573) | [Dryad](https://doi.org/10.5061/dryad.9s4mw6mc9) |
| **ImageCHD** – Congenital Heart Disease CT | 2020 | 110 | LV, RV, LA, RA, myocardium, aorta, PA + 16 CHD types | — | ✅ | [MICCAI](https://doi.org/10.1007/978-3-030-59719-1_8) · [arXiv](https://arxiv.org/abs/2101.10799) | [Kaggle](https://www.kaggle.com/datasets/xiaoweixumedicalai/imagechd) · [GitHub](https://github.com/XiaoweiXu/ImageCHD-A-3D-Computed-Tomography-Image-Dataset-for-Classification-of-Congenital-Heart-Disease) |
| **CHD68** – Whole Heart and Great Vessel Segmentation in Congenital Heart Disease | 2019 | 68 | LV, RV, LA, RA, myocardium, aorta, PA (14 CHD types) | — | ✅ | [arXiv](https://arxiv.org/abs/1907.05273) | [GitHub](https://github.com/XiaoweiXu/Whole-heart-and-great-vessel-segmentation-of-chd_segmentation) |
| **MM-WHS** – Multi-Modality Whole Heart Segmentation (CT part) | 2017 | 60 CT (20 train / 40 test) | LV, RV, LA, RA, LV myocardium, ascending aorta, pulmonary artery | — | ⚠️ | [TPAMI](https://ieeexplore.ieee.org/document/8458220/) · [MedIA](https://doi.org/10.1016/j.media.2016.02.006) | [Website](https://zmiclab.github.io/zxh/0/mmwhs/) |

<details>
<summary><b>Notes on cardiac anatomy & aorta datasets</b></summary>

- **LAA dataset:** labels only, for the ImageCAS scans. Labels were generated semi-automatically (LAA model, refined ImageCAS coronaries, TotalSegmentator-derived chambers and veins), not drawn manually.
- **TAVRP-PL:** CT scans from the TotalSegmentator dataset with pseudo-labels for TAVR planning, not manual expert annotations.
- **AortaSeg24:** 100 CTA scans of uncomplicated type B dissection; only the 50 training cases are released, through a Data Use Agreement (DocuSign) linked on GitHub.
- **TotalSegmentator:** routine clinical CT with mixed protocols (not ECG-gated). v2 moved the heart chamber classes to the separate `heartchambers_highres` task; the v1 dataset (1,204 CTs, 104 classes) still includes chamber labels. No coronary labels are in the public dataset.
- **AVT:** cases from KiTS19 (20), RIDER Lung CT (18), and Dongyang Hospital (18). AVT is the training set of the [SEG.A. 2023](https://multicenteraorta.grand-challenge.org/) challenge.
- **ImageCHD:** patients aged 1 month to 40 years; no official split.
- **AI-CVM Cardiac-CT:** expert labels for the ImageCAS scans (improved coronary labels plus 13 other structures). Hosted on Hugging Face with manual approval; the authors state it will be openly released once the paper is accepted. MM-WHS images are not redistributed.
- **CHD68:** a different, smaller CHD dataset from the same group as ImageCHD; distributed via the authors' Kaggle page.
- **CARE-WHS:** multi-center, with an unseen center in the test set; registration on the challenge website.
- **CADS / AortaSeg-60:** labels are mostly generated by models, not drawn manually. CADS access requires accepting terms on Hugging Face.
- **Baskaran et al.:** the contents of the Dryad archive (images and/or masks) could not be checked.
- **Saitta et al.:** available on motivated request to the corresponding author.
- **MM-WHS:** the official website says maintenance has ended; the dataset is requested by signing an agreement and emailing the organizers. The MRI part (60 scans) is out of scope.

</details>

### Non-Contrast Cardiac CT

| Dataset | Year | Cases | Annotation | Format | Access | Paper | Link |
|---|:---:|:---:|---|:---:|:---:|:---:|:---:|
| **Epicardial fat CT dataset** (Siriapisith et al.) | 2021 | 220 non-contrast + 40 contrast | 3D epicardial fat (EAT) segmentation | — | ✅ | [PeerJ CS](https://doi.org/10.7717/peerj-cs.806) | [figshare](https://doi.org/10.6084/m9.figshare.17039813.v2) |
| **COCA** – Stanford AIMI Coronary Calcium and chest CTs | — | — | Gated: CAC segmentations & scores · Non-gated: CAC scores | DICOM, XML | ⚠️ | — | [Stanford AIMI](https://aimi.stanford.edu/datasets/coca-coronary-calcium-chest-ct) |
| **Cardiac Fat Database** (Visual Lab, UFF) | 2016 | 20 (~1,000 slices) | Epicardial & mediastinal (paracardial) fat | PNG, DICOM | ✅ | CMPB 2016 | [Website](https://visual.ic.uff.br/en/cardio/ctfat) |
| **COCA Calcium Segmentations** (Ching et al.) | 2026 | 203 (non-gated COCA) | Calcium masks, 8 classes: LM, LAD, LCx, RCA, PDA, aortic valve, mitral valve, thoracic aorta | NRRD | ✅ | [IJIST](https://doi.org/10.1002/ima.70311) | [GitHub](https://github.com/datadoc1/COCASegmentations) |
| **Coronary arteries in non-contrast CT** (Bujny et al.) | 2025 | 6 (orCaScore) | Manual coronary trees from 2 raters + model predictions (meshes) | STL | ✅ | [arXiv](https://arxiv.org/abs/2403.02544) | [Zenodo](https://zenodo.org/records/14743855) |
| **orCaScore** – Coronary Calcium Scoring Challenge | 2016 | 72 (32 train / 40 test) | Per-artery calcium lesions (LAD, LCX, RCA) | — | ⚠️ | [Med Phys](https://doi.org/10.1118/1.4945696) | [Grand Challenge](https://orcascore.grand-challenge.org/) |

<details>
<summary><b>Notes on non-contrast datasets</b></summary>

- **COCA:** two sets: gated coronary calcium scoring CT and non-gated chest CT. The official page does not state the number of scans, and other sources disagree (e.g. 425 gated + 199 non-gated, or 787 scans in total). Dataset DOI: [10.71718/ge5g-ds80](https://doi.org/10.71718/ge5g-ds80).
- **COCA Calcium Segmentations:** labels only, 1,649 manually annotated calcium instances; the CT images must be downloaded from Stanford AIMI COCA.
- **orCaScore:** 4 hospitals and 4 scanner vendors; each patient has a non-contrast calcium scoring CT and a CCTA.
- **Cardiac Fat Database:** labeled EAT and paracardial fat. Images are windowed to [-200, -30] HU. Paper: Rodrigues et al., *A novel approach for the automated segmentation and volume quantification of cardiac fats on computed tomography*, Comput Methods Programs Biomed, 2016.
- **Epicardial fat CT dataset:** labeled by a cardiovascular radiologist.

</details>

### Chest CT

Chest CT datasets are included only when they are useful for cardiac analysis (e.g. CAC, cardiac anatomy, EAT).

| Dataset | Year | Cases | Annotation | Format | Access | Paper | Link |
|---|:---:|:---:|---|:---:|:---:|:---:|:---:|
| **DeepCAC2** – Coronary calcium annotations for the National Lung Screening Trial | 2026 | 125,582 series (26,170 participants) | AI-generated heart & CAC segmentations, CAC score and risk category | DICOM SEG/SR, JSON | ✅ | [arXiv](https://arxiv.org/abs/2603.24633) | [Zenodo](https://doi.org/10.5281/zenodo.24402972) · [MHub model](https://mhub.ai/models/deepcac2) |
| **PatchChestCT** – Patch-level finding masks for CT-RATE | 2026 | 2,201 | 3D patch-level masks for 9 findings incl. coronary artery calcification and pericardial effusion | NPZ | ✅ | — | [Zenodo](https://zenodo.org/records/19707049) · [GitHub](https://github.com/SadVoxel/PatchChestCT) |
| **TotalSegmentator pleural & pericardial effusion** training set | 2026 | 600 | Manual pleural and pericardial effusion masks | NIfTI | ✅ | — | [Zenodo](https://zenodo.org/records/20272295) |
| **CT-RATE** – Chest CT volumes with radiology reports | 2024 | 25,692 scans (21,304 patients) | Radiology reports, 18 abnormality labels (incl. coronary artery wall calcification) | NIfTI | ⚠️ | [arXiv](https://arxiv.org/abs/2403.17834) | [Hugging Face](https://huggingface.co/datasets/ibrahimhamamci/CT-RATE) |
| **RadGenome-ChestCT** – Grounded vision-language dataset (CT-RATE-based) | 2024 | 25,692 scans | 197-class organ masks (incl. heart, auto-generated), grounded reports, VQA pairs | NIfTI, CSV | ✅ | [arXiv](https://arxiv.org/abs/2404.16754) | [Hugging Face](https://huggingface.co/datasets/RadGenome/RadGenome-ChestCT) |
| **Pericardial effusion chest CT** (University Hospital Basel) | 2022 | 316 train + 200 test | Pericardial effusion segmentation, trained nnU-Net model | — | ✅ | [Diagnostics](https://doi.org/10.3390/diagnostics12051045) | [Zenodo train](https://zenodo.org/records/6384747) · [Zenodo test](https://zenodo.org/records/8328230) |
| **RAD-ChestCT** (Duke) | 2021 | 3,630 | 84 abnormality labels × 52 locations from reports (incl. cardiomegaly, CAD, pericardial effusion, valve replacement) | NPZ, CSV | ⚠️ | [MedIA](https://doi.org/10.1016/j.media.2020.101857) | [Zenodo](https://zenodo.org/records/6406114) · [Website](https://cvit.duke.edu/resource/rad-chestct-dataset/) |
| **SegTHOR** – Segmentation of Thoracic Organs at Risk | 2019 | 60 (40 train / 20 test) | Heart, aorta, trachea, esophagus | — | ⚠️ | [arXiv](https://arxiv.org/abs/1912.05950) | — |

<details>
<summary><b>Notes on chest CT datasets</b></summary>

- **DeepCAC2:** non-gated low-dose chest CT. Annotations only, generated by the DeepCAC2 model and **not verified by experts**. Download the images from the [NCI Imaging Data Commons](https://doi.org/10.7937/TCIA.HMQ8-J677) (NLST).
- **CT-RATE:** non-contrast chest CT from Istanbul Medipol University; 20,000 training and 1,304 validation patients. Access requires accepting the terms on Hugging Face. The paper was published in Nature Biomedical Engineering (2026).
- **RadGenome-ChestCT:** built on CT-RATE images; organ masks are generated automatically.
- **PatchChestCT:** annotations only; the CT images come from CT-RATE.
- **RAD-ChestCT:** about 10% of the full Duke cohort is released; access on request.
- **SegTHOR:** radiotherapy planning CT (with or without contrast) of lung cancer and Hodgkin lymphoma patients; requires registration on the challenge platform.

</details>

<!-- Candidates to verify: TotalSegmentator NLST segmentations (Zenodo 13900142), SEG.A. 2023 test set, 4D-CTA abdominal aortic aneurysm (Zenodo 15477710), Aortic valve in non-contrast CT (Zenodo 13236390, v2 16601454), Pediatric-CT-SEG (TCIA, heart label unverified), 4D CTA AAA 20 patients (Zenodo 19182977), AAA-100 meshes (Zenodo 10932957), heart meshes: Strocchi (Zenodo 3890034), Rodero (4590294), Solis-Lemus (19351401), Kjeldsberg LA (13829891), Bi-Atrial ImageCAS (21900735), Tautz mitral valves (2702813) -->

### Synthetic Datasets

| Dataset | Year | Cases | Annotation | Format | Access | Paper | Link |
|---|:---:|:---:|---|:---:|:---:|:---:|:---:|
| **GIMM synthetic coronary angiograms** – DRRs rendered from ImageCAS CCTA | 2026 | 26,205 multi-view image pairs | Sparse & dense 3D-to-2D correspondence labels (RCA / LCA) | PNG, JSON | ✅ | [arXiv](https://arxiv.org/abs/2606.28474) | [Google Drive](https://drive.google.com/drive/folders/1JXRTGlTbWIbb-hvGqmrZnPXJZs86otZr) · [GitHub](https://github.com/medipixel/GIMM) |

Synthetic chest CT with heart and great vessel masks can also be generated with MAISI (see [Synthetic Data & Reconstruction](#synthetic-data--reconstruction)).

---

## Papers

Papers are listed newest first. Columns:
**Dataset** = data used for training/testing · **Code** / **Weights** = publicly available · **Ext. Val.** = external validation reported · **Metrics** = main reported results and the test set they were measured on.

### Coronary Artery Segmentation

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [ImageCAS-X: a dataset and benchmark for coronary artery segmentation and centerline extraction in coronary CT angiography](https://arxiv.org/abs/2608.30404) | arXiv | 2026 | ImageCAS-X | [✅](https://github.com/kitbransby/ImageCAS-X) | [✅](https://doi.org/10.5281/zenodo.21887809) | ❌ | Best (CAS-Net): DSC 91.2%, clDice 93.3%, HD95 2.99 mm (ImageCAS-X test, n=160); 8 methods benchmarked |
| [An Automated Framework Integrating Deep Learning and Anatomical Reasoning for Cardiac Phenotyping From CCTA](https://github.com/HarryTRAN207/CardiacCT-Research) (coronary segmentation, vessel labeling, PCAT, EAT, CAC) | In preparation | 2026 | ImageCAS, ImageCAS-X, COCA; external: MultiD4CAD, Visual Lab | [✅](https://github.com/HarryTRAN207/CardiacCT-Research) | ⚠️ | ✅ | ImageCAS Dice 83.5% (4 splits); ImageCAS-X lumen Dice 91.3%, clDice 94.0% (test, n=160); 4 main vessels correctly labeled in 87.1% |
| [Global–Local Feature Fusion and SIREN-enhanced geometric supervision for coronary artery segmentation in CCTA](https://doi.org/10.1016/j.compmedimag.2026.102809) | CMIG | 2026 | ImageCAS (1,000); private (200) | ❌ | ❌ | ❌ | Dice 83.1%, clDice 87.1% (ImageCAS, 5-fold CV) |
| [C2R: A Coarse-to-Refine Centerline-Aware Multi-Task Learning Framework for Coronary Artery Segmentation in CCTA](https://doi.org/10.1109/CVIDL70130.2026.11637838) | CVIDL | 2026 | ImageCAS | ❌ | ❌ | ❌ | Dice 89.8%, clDice 89.7% (ImageCAS) |
| [A Semi-Supervised 3D CCTA Coronary Artery Segmentation Approach Based on Perturbation Consistency and Discrepancy-Aware Weighting](https://doi.org/10.3390/app16168035) (PCDW-Net) | Appl Sci | 2026 | ASOCA; private (40) | ❌ | ❌ | ❌ | Dice 85.4% with 20% labels (ASOCA) |
| [A novel hybrid segmentation method coupled with deep learning for coronary artery extraction from coronary CT angiography](https://doi.org/10.1007/s10554-026-03643-7) | Int J Cardiovasc Imaging | 2026 | Private (457 train, 5 centers); ASOCA (external) | ❌ | ❌ | ✅ | Dice 0.92 (internal), 0.82 (ASOCA) |
| [Optimising Generalisable Deep Learning Models for CT Coronary Segmentation: A Multifactorial Evaluation](https://doi.org/10.1007/s10278-025-01677-2) | J Imaging Inform Med | 2026 | ASOCA (train); GeoCAD (70, external) | ❌ | ❌ | ✅ | Dice 0.85–0.90 (ASOCA hold-out), 0.79–0.82 (GeoCAD) |
| [Geometric-topological deep transfer learning for precise vessel segmentation in 3D medical volumes](https://doi.org/10.1038/s41746-025-02061-8) (FlowAxis) | npj Digit Med | 2026 | ASOCA, ImageCAS, HaN-Seg, private head & neck CTA | ❌ | ❌ | — | Dice +4.2–7.3% over baselines; lower topology (Betti) error on ASOCA |
| [Semi-supervised coronary artery segmentation based on latent information cross-supervision](https://doi.org/10.1016/j.bspc.2025.109182) (LIS-Net) | BSPC | 2026 | ASOCA; ImageCAS subset (200); private (152) | [⚠️](https://github.com/YueZhang1029/LIS-Net) | ❌ | ❌ | Dice 79.5% (ASOCA), 76.6% (ImageCAS) |
| [A topology-preserving three-stage framework for fully-connected coronary artery extraction](https://doi.org/10.1016/j.media.2025.103578) (CorSegRec) | MedIA | 2025 | ASOCA; private (100) | ❌ | ❌ | ❌ | Dice 88.5% (ASOCA, 5-fold CV) |
| [ImageCAS: A Large-Scale Dataset and Benchmark for Coronary Artery Segmentation based on Computed Tomography Angiography Images](https://doi.org/10.1016/j.compmedimag.2023.102287) | CMIG | 2023 | ImageCAS | ⚠️ | ❌ | ❌ | Dice 82.96% (ImageCAS, 4-fold CV) |

### Centerline Extraction & Vessel Tracking

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [Beyond Segmentation: Enriching ImageCAS with Coronary Ostia Landmarks, Rooted Centerline Graphs, and Open-Weight Localization Models](https://arxiv.org/abs/2611.09714) | arXiv | 2026 | ImageCAS (1,000); test on ImageCAS, CAT08, ASOCA (58) | [✅](https://github.com/AAMIASoftwares-research/HCATOstiaLocalizationRelease) | [✅](https://doi.org/10.5281/zenodo.23399623) | ✅ | Ostia median error 0.70–0.87 mm; centerlines cover 99.5% of ASOCA reference length |
| [SeqSeg: Learning Local Segments for Automatic Vascular Model Construction](https://doi.org/10.1007/s10439-024-03611-z) – aorta / aortofemoral; coronary weights added later | Ann Biomed Eng | 2025 | VMR (41 CT + 44 MR); AVT (external) | [✅](https://github.com/numisveinsson/SeqSeg) | [✅](https://zenodo.org/records/15020477) | ✅ | Dice +0.017 / +0.029 over 2D / 3D nnU-Net (VMR CT test); +0.065 Dice on AVT |
| [SIRE: Scale-invariant, rotation-equivariant estimation of artery orientations using graph neural networks](https://doi.org/10.1016/j.media.2025.103467) (SIRE) | MedIA | 2025 | ASOCA (40), VMR, in-house AAA | [✅](https://github.com/Dieuwertje97/SIRE) | ❌ | ✅ | ASOCA tracking recall ≥0.9 with ≤15 seeds; trained on aorta, transfers to coronaries |
| [Multi-Resolution 3D Convolutional Neural Networks for Automatic Coronary Centerline Extraction in Cardiac CT Angiography Scans](https://doi.org/10.1109/ISBI48211.2021.9434002) (AuCoTrack) | ISBI | 2021 | CAT08; in-house CCTA (43) | — | — | ✅ | CAT08 OV 93.6%, OT 96.4% |
| [Branch-Aware Double DQN for Centerline Extraction in Coronary CT Angiography](https://doi.org/10.1007/978-3-030-59725-2_4) (BEACCE) | MICCAI | 2020 | CAT08 | [✅](https://github.com/PerceptionComputingLab/BEACCE) | ❌ | — | Full coronary tree from a single seed (deep reinforcement learning) |
| [DeepCenterline: A Multi-task Fully Convolutional Network for Centerline Extraction](https://doi.org/10.1007/978-3-030-20351-1_34) (DeepCenterline) | IPMI | 2019 | In-house CCTA (620) | — | — | — | Patient-level success 88.8% vs. 54.3% for minimal-path baseline |
| [Coronary artery centerline extraction in cardiac CT angiography using a CNN-based orientation classifier](https://doi.org/10.1016/j.media.2018.10.005) (CNNTracker) | MedIA | 2019 | CAT08 | [✅](https://github.com/iolag/CNNTracker) | ❌ | — | CAT08 tracking with a single seed point |

### Coronary Artery Labeling

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [LWT-ARTERY-LABEL: A Lightweight Framework for Automated Coronary Artery Identification](https://arxiv.org/abs/2508.06874) | EMBC | 2025 | Coronary Atlas (380 train), GeoCAD (70), orCaScore (72, external) | — | — | ✅ | F1 93.2% (GeoCAD), 93.3% (orCaScore) |
| [Topology-Preserving Automatic Labeling of Coronary Arteries via Anatomy-aware Connection Classifier](https://arxiv.org/abs/2307.11959) (TopoLab) | MICCAI | 2023 | orCaScore (72, labels released); in-house (1,200) | ⚠️ labels only | ❌ | ❌ | Weighted F1 87.2% (orCaScore), 92.2% (in-house) |
| [Automated Coronary Arteries Labeling Via Geometric Deep Learning](https://arxiv.org/abs/2212.00386) | ISBI | 2023 | In-house CCTA (141, 13 SCCT segments) | — | — | ❌ | Weighted F1 0.805 (5-fold CV) |
| [Graph attention networks for segment labeling in coronary artery trees](https://doi.org/10.1117/12.2581219) | SPIE MI | 2021 | In-house CCTA (71) | — | — | — | F1 92.4% |
| [CPR-GCN: Conditional Partial-Residual Graph Convolutional Network in Automated Anatomical Labeling of Coronary Arteries](https://arxiv.org/abs/2003.08560) (CPR-GCN) | CVPR | 2020 | In-house CCTA (511) | ❌ | ❌ | ❌ | mF1 0.955 (5-fold CV) |
| [Automated anatomical labeling of coronary arteries via bidirectional tree LSTMs](https://doi.org/10.1007/s11548-018-1884-6) (TreeLab-Net) | IJCARS | 2019 | In-house CCTA (436) | — | — | ❌ | AUC >97% for LM/LAD/LCX/RCA |

### Lumen Segmentation

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [World of Forms: Deformable geometric templates for one-shot surface meshing in coronary CT angiography](https://doi.org/10.1016/j.media.2025.103582) (WoF) – coronary lumen, LV, myocardium, pericardium meshes | MedIA | 2025 | Private CCTA; MM-WHS (external) | [✅](https://github.com/RoelvH97/WoF) | ❌ | ✅ | — |
| [Segmentation and Vascular Vectorization for Coronary Artery by Geometry-Based Cascaded Neural Network](https://doi.org/10.1109/TMI.2024.3435714) | IEEE TMI | 2025 | CCA-200 (200), ASOCA (40) | [✅](https://github.com/csuzbw/Geometry_Segmentation_for_Coronary_Artery) | ❌ | — | Dice 0.778 (CCA-200), 0.895 (ASOCA) |
| [Automated segmentation of normal and diseased coronary arteries – The ASOCA challenge](https://doi.org/10.1016/j.compmedimag.2022.102049) (ASOCA) | CMIG | 2022 | ASOCA (40 train / 20 test) | [✅](https://github.com/ramtingh/ASOCA_MICCAI2020_Evaluation) (evaluation) | ❌ | — | Challenge summary; Dice / HD leaderboard |
| [Graph Convolutional Networks for Coronary Artery Segmentation in Cardiac CT Angiography](https://arxiv.org/abs/1908.05343) | GLMI | 2019 | Rotterdam stenosis framework (78 segments) | — | — | ❌ | Dice 0.75 / 0.73 (healthy / diseased) |

### Plaque Segmentation & Classification

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [ViTAL-CT: Vision Transformers for High-Risk Plaque Classification in Coronary CTA](https://doi.org/10.1007/978-3-032-04978-0_65) (ViTAL-CT) | MICCAI | 2025 | SCOT-HEART (3,068 coronary arteries) | [✅](https://github.com/JZCambridge/ViTAL-CT-MICCAI25) | ❌ | ❌ | High-risk plaque AUC 0.82 (segmentation-free) |
| [PlaqueViT: a vision transformer model for fully automatic vessel and plaque segmentation in coronary computed tomography angiography](https://doi.org/10.1007/s00330-025-11410-w) (PlaqueViT) | Eur Radiol | 2025 | SCAPIS (463 train / 123 test); Linköping external (28) | ❌ | ❌ | ✅ | Plaque Dice 0.55, ICC 0.93 vs. expert; plaque detection sens 97% / spec 76% |
| [Automatic Coronary Artery Plaque Quantification and CAD-RADS Prediction using Mesh Priors](https://doi.org/10.1109/TMI.2023.3326243) (FanCNN) | IEEE TMI | 2024 | Private (2,407 CCTA, 3 centers); CLS12 | [✅](https://github.com/RoelvH97/FanCNN) | ❌ | ✅ | Plaque volume ICC 0.85 (total); CAD-RADS weighted κ 0.75 (hold-out, n=300), 0.71 (external, n=658) |
| [Deep learning–based atherosclerotic coronary plaque segmentation on coronary CT angiography](https://doi.org/10.1007/s00330-022-08801-8) | Eur Radiol | 2022 | 308 patients (3,035 plaques); external 50 | — | — | ✅ | Total plaque ICC 0.88; external 0.62 → 0.94 after transfer learning |
| [Deep learning-enabled coronary CT angiography for plaque and stenosis quantification and cardiac risk prediction: an international multicentre study](https://doi.org/10.1016/S2589-7500(22)00022-X) | Lancet Digit Health | 2022 | 11 sites, 921 train; external 175; IVUS 50; SCOT-HEART 1,611 | ⚠️ | ❌ | ✅ | Total plaque volume ICC 0.964 (0.949 vs. IVUS); TPV ≥238.5 mm³ → MI HR 5.36 |

### Stenosis Detection & Quantification

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [Diagnostic accuracy in coronary CT angiography analysis: artificial intelligence versus human assessment](https://doi.org/10.1136/openhrt-2024-003115) – commercial: Cleerly AI-QCT | Open Heart | 2025 | PACIFIC-1 trial (208 patients), invasive QCA reference | ❌ | ❌ | ✅ | Per-patient AUC 0.91 (AI) vs. 0.77–0.79 (readers) |
| [AI Evaluation of Stenosis on Coronary CTA, Comparison With Quantitative Coronary Angiography and Fractional Flow Reserve: A CREDENCE Trial Substudy](https://doi.org/10.1016/j.jcmg.2021.10.020) – commercial: Cleerly AI-QCT | JACC CVI | 2023 | CREDENCE (303 patients, 848 vessels) with QCA + FFR | — | — | ✅ | ≥50% stenosis per-patient sens 94% / spec 68%; ICC 0.73 vs. QCA |
| [Automatic CAD-RADS Scoring Using Deep Learning](https://arxiv.org/abs/2010.01963) | MICCAI | 2020 | Private (2,867 patients) | ❌ | ❌ | — | AUC 0.923 (needs invasive work-up), 0.914 (CAD yes/no) |
| [CNN-CASS: CNN for Classification of Coronary Artery Stenosis Score in MPR Images](https://arxiv.org/abs/2001.08593) (CNN-CASS) | CVWW | 2020 | Private curved MPR (708 train / 105 test) | [✅](https://github.com/ucuapps/CoronaryArteryStenosisScoreClassification) | ❌ | ❌ | 3-class stenosis patient-level accuracy 80% |
| [Performance of a deep learning algorithm for the evaluation of CAD-RADS classification with CCTA](https://doi.org/10.1016/j.atherosclerosis.2019.12.001) | Atherosclerosis | 2020 | Single-center (288) | — | — | ❌ | CAD-RADS 0 vs. >0 accuracy 86%; 0–2 vs. 3–5 accuracy 71% |
| [Deep Learning Analysis of Coronary Arteries in Cardiac CT Angiography for Detection of Patients Requiring Invasive Coronary Angiography](https://doi.org/10.1109/TMI.2019.2953054) | IEEE TMI | 2020 | 187 patients (137 with invasive FFR) | ❌ | ❌ | ❌ | AUC 0.81 artery-level, 0.87 patient-level |
| [A Recurrent CNN for Automatic Detection and Classification of Coronary Artery Plaque and Stenosis in Coronary CT Angiography](https://doi.org/10.1109/TMI.2018.2883807) (RCNN) | IEEE TMI | 2019 | Single-center (163) | ❌ | ❌ | ❌ | Plaque type accuracy 0.77; stenosis significance accuracy 0.80 |
| [Structured learning algorithm for detection of nonobstructive and obstructive coronary plaque lesions from computed tomography angiography](https://doi.org/10.1117/1.JMI.2.1.014003) | J Med Imaging | 2015 | Private (42 patients) | ❌ | ❌ | ❌ | Per-segment sensitivity 93%, specificity 95%, AUC 0.94 (10-fold CV) |

### Coronary Artery Calcium Scoring

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [A Manually Annotated, Open-Source Dataset for Coronary, Aortic, and Valvular Calcium Segmentation in Non-Gated Chest CT](https://doi.org/10.1002/ima.70311) | IJIST | 2026 | COCA non-gated (203) | [✅](https://github.com/datadoc1/COCASegmentations) | ❌ | ❌ | YOLOv8m-Seg baseline: mask mAP50 14.4% (internal split, n=42) |
| [Deep Learning of Coronary Calcium Scores From PET/CT Attenuation Maps Accurately Predicts Adverse Cardiovascular Events](https://doi.org/10.1016/j.jcmg.2022.06.006) | JACC CVI | 2023 | 9,543 CT (train); external PET/CT 4,331 | — | — | ✅ | MACE HR up to 3.2 across CAC categories; <6 s per scan |
| [Learning coronary artery calcium scoring in coronary CTA from non-contrast CT using unsupervised domain adaptation](https://doi.org/10.3389/fcvm.2022.981901) | Front Cardiovasc Med | 2022 | NLST (1,687), cardiac NCCT (200), CCTA (200 unlabeled, 313 test) | [✅](https://github.com/qurAI-amsterdam/CACscoringUsingDomainAdaptation) | ❌ | ❌ | CAC on CCTA: sensitivity 0.41 → 0.80 |
| [Deep convolutional neural networks to predict cardiovascular risk from computed tomography](https://doi.org/10.1038/s41467-021-20966-2) (DeepCAC) | Nat Commun | 2021 | FHS, NLST, PROMISE, ROMICAT-II (20,084 individuals) | [✅](https://github.com/AIM-Harvard/DeepCAC) | ✅ | ✅ | High agreement with manual CAC; independent predictor of cardiovascular events |
| [Automated coronary calcium scoring using deep learning with multicenter external validation](https://doi.org/10.1038/s41746-021-00460-1) | npj Digit Med | 2021 | Stanford gated & non-gated, MESA; external 4 sites (303) | ⚠️ | ❌ | ✅ | Gated κ 0.89; non-gated external κ 0.58–0.80 |
| [Deep Learning for Automatic Calcium Scoring in CT: Validation Using Multiple Cardiac CT and Chest CT Protocols](https://doi.org/10.1148/radiol.2020191621) | Radiology | 2020 | 7,240 participants, 6 CT protocols | [✅](https://github.com/qurAI-amsterdam/calcium-scoring) | [⚠️](https://grand-challenge.org/algorithms/calcium-scoring-in-ct-showing-the-heart/) | ✅ | CAC ICC 0.85–0.99; risk-category κ 0.92 |
| [Automatic Calcium Scoring in Low-Dose Chest CT Using Deep Neural Networks With Dilated Convolutions](https://doi.org/10.1109/TMI.2017.2769839) | IEEE TMI | 2018 | NLST (1,744 LDCT) | [✅](https://github.com/qurAI-amsterdam/calcium-scoring) | [⚠️](https://grand-challenge.org/algorithms/calcium-scoring-in-ct-showing-the-heart/) | ❌ | CAC F1 0.89; risk-category κ 0.91 |

<!-- Candidates to verify: DeepCAC2, S2CAC -->

### CT-FFR & Hemodynamic Analysis

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [Physics-informed deep learning surrogate for near-real-time non-invasive coronary fractional flow reserve estimation](https://doi.org/10.1016/j.bspc.2026.111024) | BSPC | 2026 | Synthetic (1,014 idealized LAD stenosis CFD cases) | ❌ | ❌ | ❌ | FFR MAE 0.0017 vs. CFD (synthetic test, n=102); ~59 ms per case |
| [Learning hemodynamic scalar fields on coronary artery meshes: A benchmark of geometric deep learning models](https://doi.org/10.1016/j.compbiomed.2025.110477) | Comput Biol Med | 2025 | Synthetic (1,500 bifurcations); private (105 CCTA geometries) | ⚠️ | ❌ | ❌ | Best (LaB-GATr): vFFR accuracy 0.79 vs. CFD; 0.71 vs. invasive FFR (small subset) |
| [Deep vectorised operators for pulsatile hemodynamics estimation in coronary arteries from a steady-state prior](https://doi.org/10.1016/j.cmpb.2025.108958) | CMPB | 2025 | Private (74 CCTA-derived coronary models) | [✅](https://github.com/sukjulian/deep-vectorised-operators) | ❌ | ❌ | Pulsatile velocity & pressure disparity 0.368 (test, n=15) |
| Non-invasive complete hemodynamic model to investigate the effects of multi-stenosis in patient-specific coronary arteries – CFD study (not AI) | ESM 2025 | 2025 | 1 patient-specific CCTA + virtual stenoses | ❌ | — | ❌ | Simulated iFR 0.80 (70% LAD), 0.76 (70% RCA) |
| [Diagnostic Accuracy of a Machine-Learning Approach to Coronary CT Angiography-Based Fractional Flow Reserve: Result From the MACHINE Consortium](https://doi.org/10.1161/CIRCIMAGING.117.007217) – commercial: Siemens | Circ CVI | 2018 | 5 centers (351 patients, 525 vessels) with invasive FFR | — | — | ✅ | AUC 0.84 vs. CCTA 0.69; r = 0.997 vs. CFD CT-FFR |

### CAD Diagnosis & Risk Prediction

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [An Attention-Based Multi-Modal Network Framework for Cardiovascular Disease Detection and Grading](https://doi.org/10.48084/etasr.19001) (HARM-Net) | ETASR | 2026 | MultiD4CAD (CCTA + clinical), MIMIC-IV, UK Biobank, Cleveland | ❌ | ❌ | ❌ | MultiD4CAD: accuracy 93.2%, F1 91.7%, AUC 0.967 |
| [Inflammatory risk and cardiovascular events in patients without obstructive coronary artery disease: the ORFAN multicentre, longitudinal cohort study](https://doi.org/10.1016/S0140-6736(24)00596-8) (ORFAN) – commercial: Caristo AI-Risk | Lancet | 2024 | ORFAN (40,091 patients, 8 UK hospitals) | — | — | ✅ | FAI-Score raised in 3 arteries: cardiac mortality HR 29.8; AI-Risk very-high MACE HR 4.68 |
| [Machine learning to predict the long-term risk of myocardial infarction and cardiac death based on clinical risk, coronary calcium, and epicardial adipose tissue: a prospective study](https://doi.org/10.1093/cvr/cvz321) | Cardiovasc Res | 2020 | EISNER (1,912; 14.5-year follow-up) | — | — | ❌ | XGBoost + DL-EAT + CAC AUC 0.82 vs. ASCVD 0.77 |
| [A novel machine learning-derived radiotranscriptomic signature of perivascular fat improves cardiac risk prediction using coronary CT angiography](https://doi.org/10.1093/eurheartj/ehz592) (FRP) | Eur Heart J | 2019 | 167 fat biopsies; CRISP-CT + SCOT-HEART (5,487) | — | — | ✅ | Fat radiomic profile external C-statistic 0.77 for 5-year MACE |
| [Deep learning analysis of the myocardium in coronary CT angiography for identification of patients with functionally significant coronary artery stenosis](https://doi.org/10.1016/j.media.2017.11.008) | MedIA | 2018 | 166 patients with invasive FFR | — | — | ❌ | LV myocardium features → AUC 0.74 for functionally significant stenosis |

<details>
<summary>Notes</summary>

- **HARM-Net:** multimodal severity grading (imaging, ECG, EHR, demographics). The paper describes MultiD4CAD as 450 patients, while the public release contains 118 CCTA scans.

</details>

### Coronary Anomalies

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [AI-based detection and classification of anomalous aortic origin of coronary arteries using coronary CT angiography images](https://doi.org/10.1038/s41467-025-58362-9) | Nat Commun | 2025 | Private (Bern; 2,376 patients, 4,128 CCTA) | [✅](https://github.com/AI-in-Cardiovascular-Medicine/AAOCA) | ✅ | ✅ | — |
| [A computational approach for intramural length estimation in anomalous aortic origin of a coronary artery](https://doi.org/10.3389/fcvm.2025.1721523) | Front Cardiovasc Med | 2025 | Surgical AAOCA CTA (58) | — | — | ❌ | Intramural length RMSE 3.4 mm vs. surgery (radiologists 3.2 mm) |
| [Automatic 3D Segmentation and Identification of Anomalous Aortic Origin of the Coronary Arteries Combining Multi-view 2D Convolutional Neural Networks](https://doi.org/10.1007/s10278-023-00950-6) | JIIM | 2024 | Single-center CTA (124) | ❌ | ❌ | ❌ | Dice 0.95 aortic root, 0.84 coronaries; AAOCA accuracy 1.0 (n=13 test) |
| [Deep learning reconstruction for coronary CT angiography in patients with origin anomaly, stent or bypass graft](https://doi.org/10.1007/s11547-024-01846-3) | Radiol Med | 2024 | 6,063 train; 812 external test (100 origin anomalies) | — | — | ✅ | Automatic CPR reconstruction success 97% in origin anomalies |
| [Predicting recurrent chest pain in patients with myocardial bridging using explainable machine learning](https://doi.org/10.1186/s12880-026-02265-8) – myocardial bridging | BMC Med Imaging | 2026 | Multicenter CCTA (174) | — | — | — | AUC 0.804 (independent test) |

### Cardiac Chamber Segmentation

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [A Unified Framework for Comprehensive Cardiac CT Segmentation and Phenotyping: Human-in-the-Loop Data Annotation, Vision Foundation Model Development, Multicenter Evaluation and Clinical Validation](https://arxiv.org/abs/2607.11287) (CCT-FM) | arXiv | 2026 | AI-CVM Cardiac-CT (1,000 train, 598 external test); 60k unlabeled CT for pretraining | [✅](https://github.com/AI-in-Cardiovascular-Medicine/CCT-FM) | ❌ | ✅ | 14 structures (chambers, LAA, myocardium, coronaries, great vessels, EAT/PAT); mean Dice 96.3% with CTAug (5 external sets) |
| [Transformer-based cardiac substructure segmentation from contrast and non-contrast computed tomography for radiotherapy planning](https://doi.org/10.1016/j.phro.2026.101011) (SMIT-HeartSubSeg) | phiRO | 2026 | Private MSKCC RT planning CT (180 lung cancer pts; contrast + non-contrast) | [✅](https://github.com/The-Veeraraghavan-Lab/SMIT-HeartSubSeg) | ❌ | ✅ | 9 substructures (chambers, great vessels); HD95 6.6 mm (lung), 10.0 mm (external breast cohort, n=65) |
| [Clinical Validation and Prospective Deployment of an Automated Deep Learning-Based Coronary Segmentation and Cardiac Toxicity Risk Prediction System](https://arxiv.org/abs/2511.14971) (ROCardS) | arXiv | 2025 | Private BWH/DFCI RT planning CT (560 train); Cedars-Sinai external (283) | [✅](https://github.com/AIM-Harvard/ROCardS) | ✅ | ✅ | Heart Dice 0.95, LAD Dice 0.87; AI LAD V15 associated with MACE |
| [Deep learning-based whole-heart segmentation in 4D contrast-enhanced cardiac CT](https://doi.org/10.1016/j.compbiomed.2021.105191) | Comput Biol Med | 2022 | 1,509 patients (21,605 3D images) | ❌ | ❌ | ❌ | Dice 0.89 |
| [Fully automatic cardiac four chamber and great vessel segmentation on CT pulmonary angiography using deep learning](https://doi.org/10.3389/fcvm.2022.983859) | Front Cardiovasc Med | 2022 | 200 CTPA + 20 external | ❌ | ❌ | ✅ | External Dice >0.87 (non-myocardial structures) |
| [Automated MSCT Analysis for Planning Left Atrial Appendage Occlusion Using Artificial Intelligence](https://doi.org/10.1155/2022/5797431) | J Interv Cardiol | 2022 | 583 MSCT | ❌ | ❌ | ❌ | LA/LAA Dice 0.94; ostium diameter error −0.8 mm |
| [Deep learning from dual-energy information for whole-heart segmentation in dual-energy and single-energy non-contrast-enhanced cardiac CT](https://doi.org/10.1002/mp.14451) | Med Phys | 2020 | 18 DECT + 290 non-contrast CT | ❌ | ❌ | — | Dice 0.897 on virtual non-contrast |
| [Automatic segmentation of multiple cardiovascular structures from cardiac computed tomography angiography images using deep learning](https://doi.org/10.1371/journal.pone.0232573) | PLOS ONE | 2020 | 206 CCTA (multicenter registry) | ❌ | ❌ | — | Median Dice 0.820 overall; aorta 0.969 |
| [Unsupervised Bidirectional Cross-Modality Adaptation via Deeply Synergistic Image and Feature Alignment for Medical Image Segmentation](https://arxiv.org/abs/2002.02255) (SIFA) – MR→CT domain adaptation | IEEE TMI | 2020 | MM-WHS (cardiac MR ↔ CT) | [✅](https://github.com/cchen-cc/SIFA) | [✅](https://www.dropbox.com/sh/787kmmuhvh3e3yb/AAC4qxBJTWwQ1UMN5psrN96ja?dl=0) | — | Unsupervised cardiac substructure segmentation on CT without CT labels |
| [Evaluation of algorithms for Multi-Modality Whole Heart Segmentation: An open-access grand challenge](https://doi.org/10.1016/j.media.2019.101537) (MM-WHS) | MedIA | 2019 | MM-WHS (60 CT + 60 MRI) | — | ❌ | — | Challenge summary: 10 CT algorithms from 12 groups |

### Aortic Segmentation & Analysis

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [AortaExplorer: AI-driven analysis of the aorta in CT images](https://doi.org/10.1007/s11517-026-03535-x) | MBEC | 2026 | TotalSegmentator-based; validated on Danish population cohorts | [✅](https://github.com/RasmusRPaulsen/AortaExplorer) | ✅ (TotalSegmentator) | ✅ | Aortic diameters compared with expert readings in >10,000 CTA scans |
| [AI-based diagnosis of acute aortic syndrome from noncontrast CT](https://doi.org/10.1038/s41591-025-03916-z) (iAorta) | Nat Med | 2025 | 3,350 train; 7 external cohorts (18,463); real-world (137,525) | — | — | ✅ | Real-world sens 0.91–0.94, spec 0.99 |
| [A CT-based deep learning system for automatic assessment of aortic root morphology for TAVI planning](https://arxiv.org/abs/2302.05378) | arXiv | 2023 | 310 CT train; 178 TAVI candidates | — | — | — | Aortic root Dice 0.93; annulus diameter bias 0.52 mm |
| [Fully automated guideline-compliant diameter measurements of the thoracic aorta on ECG-gated CT angiography using deep learning](https://doi.org/10.21037/qims-21-142) | QIMS | 2021 | 405 ECG-gated CTA | ❌ | ❌ | ❌ | 87% of measurements within 5 mm of radiologist |
| [Automatic Detection of the Aortic Annular Plane and Coronary Ostia from Multidetector Computed Tomography](https://doi.org/10.1155/2020/9843275) – TAVI planning | J Interv Cardiol | 2020 | 344 MDCT train; 100 validation | ❌ | ❌ | — | Coronary height R² = 0.8 vs. manual |
| [Fully automatic segmentation of type B aortic dissection from CTA images enabled by deep learning](https://doi.org/10.1016/j.ejrad.2019.108713) | Eur J Radiol | 2019 | 276 TBAD CTA | ❌ | ❌ | ❌ | Dice true lumen 0.93, false lumen 0.91 |

### EAT & PAT Quantification

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [Deep learning for opportunistic, end-to-end automated assessment of epicardial adipose tissue in pre-interventional, ECG-gated spiral computed tomography](https://doi.org/10.1186/s13244-024-01875-6) | Insights Imaging | 2024 | 1,502 TAVR patients (contrast-enhanced ECG-gated CT) | [✅](https://github.com/ukb-rad-cfqiai/EAT_Assessment) | ⚠️ | — | EAT Dice 91.3%; end-to-end density MAD 2.2 HU |
| [Deep learning analysis of epicardial adipose tissue to predict cardiovascular risk in heavy smokers](https://doi.org/10.1038/s43856-024-00475-1) | Commun Med | 2024 | FHS, PROMISE, NLST (2,164 development); NLST outcomes (24,090) | [✅](https://github.com/AIM-Harvard/DeepHeart) | — | ❌ | Heart Dice 0.95; EAT density adjusted HR 1.78 for CV mortality |
| [AI-derived epicardial fat measurements improve cardiovascular risk prediction from myocardial perfusion imaging](https://doi.org/10.1038/s41746-024-01020-z) | npj Digit Med | 2024 | 8,781 patients, 4 sites (SPECT/PET attenuation CT) | — | — | ✅ | EAT volume ρ 0.91 vs. expert (external); <2 s per scan |
| [Deep-Learning for Epicardial Adipose Tissue Assessment With Computed Tomography: Implications for Cardiovascular Risk Prediction](https://doi.org/10.1016/j.jcmg.2022.11.018) | JACC CVI | 2023 | ORFAN (3,720 CCTA); SCOT-HEART (1,558) | ❌ | ❌ | ✅ | CCC 0.970 vs. human; HR 1.28/SD for all-cause mortality |
| [Standardized measurement of coronary inflammation using cardiovascular computed tomography: integration in clinical care as a prognostic medical device](https://doi.org/10.1093/cvr/cvab286) (CaRi-Heart / FAI-Score) – commercial: Caristo | Cardiovasc Res | 2021 | 3,912 CCTA (US 2,040; Europe 1,872) | ❌ | ❌ | ✅ | ΔC-statistic +0.085 (US), +0.149 (EU) |
| [Fully Automated CT Quantification of Epicardial Adipose Tissue by Deep Learning: A Multicenter Study](https://doi.org/10.1148/ryai.2019190045) | Radiol AI | 2019 | 850 non-contrast CAC CT (multi-cohort) | ❌ | ❌ | — | R = 0.974 vs. experts; 1.57 s per scan |

<!-- Candidates to verify: FAnCNN -->

### Image Quality & Artifact Detection

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [Clinical evaluation of a motion correction software based on partial angle reconstruction in coronary CT angiography](https://doi.org/10.1007/s10554-026-03678-w) – commercial: Canon CLEAR Motion Cardiac | Int J Cardiovasc Imaging | 2026 | Private (62 patients, HR > 70 bpm) | ❌ | ❌ | ❌ | Diagnostic-quality patients 64.5% → 80.6% (reader 1), 69.4% → 88.7% (reader 2) |
| [Deep Learning-Based Cardiac CT Coronary Motion Correction Method with Temporal Weight Adjustment: Clinical Data Evaluation](https://doi.org/10.1007/s10278-025-01683-4) (TW-MoCoNet) | J Imaging Inform Med | 2026 | Private (114 CCTA, multi-center) | ❌ | ❌ | ❌ | Per-patient interpretability 73.1% → 84.6% (n=67) |
| [NoiseNet, a fully automatic noise assessment tool that can identify non-diagnostic CCTA examinations](https://doi.org/10.1007/s10554-024-03130-x) | Int J Cardiovasc Imaging | 2024 | SCAPIS (244 CCTA for development) | ❌ | ❌ | ❌ | Aortic root Dice 0.96; AUC 0.80 (SNR) for non-diagnostic scans |
| [Deep learning-based coronary artery motion estimation and compensation for short-scan cardiac CT](https://doi.org/10.1002/mp.14927) (Deep PAMoCo) | Med Phys | 2021 | Simulated + clinical cardiac CT | ❌ | ❌ | — | CT-value error ~25 HU along artery (vs. up to 300 HU uncorrected) |
| [Motion estimation and correction in cardiac CT angiography images using convolutional neural networks](https://doi.org/10.1016/j.compmedimag.2019.06.001) (CoMPACT) | CMIG | 2019 | 19 clinical (simulated motion) + 12 real-artifact cases | ❌ | ❌ | — | Artifact score 3.08 → 2.28 |
| [Motion artifact recognition and quantification in coronary CT angiography using convolutional neural networks](https://doi.org/10.1016/j.media.2018.11.003) (CoMoFACT) | MedIA | 2019 | 17 clinical CCTA (simulated) + 8 real-artifact cases | ❌ | ❌ | — | Accuracy 93.3% |
| [Automated estimation of image quality for coronary computed tomographic angiography using machine learning](https://doi.org/10.1007/s00330-018-5348-8) | Eur Radiol | 2018 | 297 CCTA | ❌ | ❌ | ❌ | Validation AUC 0.96; test κ 0.67 |

### CT Reconstruction & Enhancement

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [Ability of Deep Learning Image Reconstruction to Preserve Detail and Remove Noise in Coronary Computed Tomography Angiography: A Clinical Analysis](https://doi.org/10.1097/RCT.0000000000001866) – commercial: GE TrueFidelity | J Comput Assist Tomogr | 2026 | Private (19 patients) | ❌ | ❌ | ❌ | High-strength DLIR: higher CNR (P ≤ 0.006) with negligible loss of edge detail |
| [Super-Resolution Deep Learning Reconstruction for Coronary CT Angiography: stenosis assessment and CAD-RADS reclassification](https://doi.org/10.1148/radiol.252163) (SR-DLR) | Radiology | 2026 | 204 participants, 10 hospitals (prospective) | ❌ | ❌ | ✅ | Lesion AUC 0.97 vs. 0.90 (hybrid IR); 20% CAD-RADS reclassified |
| [Improved noise reduction in photon-counting detector CT using prior knowledge-aware iterative denoising neural network](https://doi.org/10.1117/1.JMI.11.S1.S12804) (PKAID-Net) – photon-counting CT | J Med Imaging | 2024 | 10 CCTA on photon-counting CT | ❌ | ❌ | ❌ | Noise −96% vs. FBP, −65% vs. IR |
| [Cycle Consistent Adversarial Denoising Network for Multiphase Coronary CT Angiography](https://doi.org/10.1002/mp.13284) | Med Phys | 2019 | Multiphase CCTA (unpaired low/routine dose) | ⚠️ | ❌ | — | Qualitative: better visual grading |

### Foundation Models & VLMs

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [CORA: Generalizable coronary artery disease assessment and risk stratification from coronary CT angiography using pathology-centric representation learning](https://arxiv.org/abs/2603.24847) (CORA) | arXiv | 2026 | 10,138 unlabeled CCTA (pretraining); plaque/MACE cohort with 2,108 external (8 hospitals); ImageCAS | [✅](https://github.com/Advanced-AI-in-Medicine-and-Physics-Lab/CORA) | ⚠️ encoder only | ✅ | External AUROC: calcified plaque 0.93, non-calcified 0.71; 30-day MACE 0.76 |
| [Generalist foundation models from a multimodal dataset for 3D computed tomography](https://arxiv.org/abs/2403.17834) (CT-CLIP, CT-CHAT) – chest CT | Nat Biomed Eng | 2026 | CT-RATE (25,692 scans) | [✅](https://github.com/ibrahimethemhamamci/CT-CLIP) | ⚠️ | ✅ | Zero-shot multi-abnormality detection incl. cardiomegaly, coronary calcification, pericardial effusion |
| [Cardiac-CLIP: A Vision-Language Foundation Model for 3D Cardiac CT Images](https://arxiv.org/abs/2507.22024) (Cardiac-CLIP) | arXiv | 2025 | ~131k CT (MAE pretraining incl. NLST); 11,106 cardiac CT–report pairs; 6,722 cases from 12 institutions | [✅](https://github.com/Sliver-g/Cardiac-CLIP) | [✅](https://drive.google.com/file/d/1fxvOIYb_xMHYmTlHAvDmcMBPdPn6-uCn/view?usp=drive_link) | ✅ | Functional stenosis AUC 0.782; prospective ACS prediction accuracy 0.802 |

### Automatic Radiology Report Generation

| Paper | Venue | Year | Dataset | Code | Weights | Ext. Val. | Metrics |
|---|:---:|:---:|---|:---:|:---:|:---:|---|
| [A multicenter benchmark and clinically structured metric for coronary CTA report generation](https://arxiv.org/abs/2609.00909) (CSM_CCTA) | arXiv | 2026 | 4 hospitals; 818 patient–report pairs (3,021 CCTA series) | [✅](https://openi.pcl.ac.cn/OpenMedIA/CSM_CCTA) | — | ✅ | Metric vs. radiologist scores r = 0.97; benchmarks 7 open 3D VLMs |
| [Comparative evaluation of large language models for generating CAD-RADS 2.0-compliant diagnostic conclusions in cardiac CT reports](https://doi.org/10.1186/s13244-026-02285-6) | Insights Imaging | 2026 | 196 CCTA reports | ❌ | — | ❌ | Accuracy up to 91.8%; κ 0.63–0.77 |
| [Large Language Models Versus Human Readers in CAD-RADS 2.0 Categorization of Coronary CT Angiography Reports](https://doi.org/10.1007/s10278-025-01704-2) | JIIM | 2025 | 180 internal + 327 external reports | ❌ | — | ✅ | o1 accuracy 90.7% internal, 95.7% external (cardiac radiologist 86.1%) |
| [Leveraging GPT-4o for Automated Extraction and Categorization of CAD-RADS Features From Free-Text Coronary CT Angiography Reports: Diagnostic Study](https://doi.org/10.2196/70967) | JMIR Med Inform | 2025 | 999 Chinese free-text CCTA reports | [✅](https://github.com/lichao312214129/code_for_CAD-RADS) | — | ❌ | CAD-RADS accuracy 0.98–1.00 |
| [Performance of large language models for CAD-RADS 2.0 classification derived from cardiac CT reports](https://doi.org/10.1016/j.jcct.2025.03.007) | JCCT | 2025 | 200 cardiac CT reports | ❌ | — | ❌ | Full CAD-RADS 2.0 incl. modifiers: GPT-4o 93%, Llama3-70b 92.5% |
| [C2RG: Parameter-efficient Adaptation of 3D Vision and Language Foundation Model for Coronary CTA Report Generation](https://doi.org/10.1109/BIBM62325.2024.10821939) (C2RG) | IEEE BIBM | 2024 | 453 CCTA–report pairs (118 subjects) | ❌ | ❌ | ❌ | NLG metrics vs. 6 report-generation baselines |

---

## Pretrained Models

Models with **actually downloadable weights**. ⚠️ = free registration or license key required.

### Coronary Arteries

| Model | Task | Input | Training Data | Code | Weights | Paper |
|---|---|---|---|:---:|:---:|:---:|
| **ImageCAS-X benchmark** (CAS-Net, nnU-Net, Swin-UNETR, ImageCAS baseline, ADE-HTL, 3D-FFR-UNet) | Coronary lumen segmentation | CCTA | ImageCAS-X (800) | [✅](https://github.com/kitbransby/ImageCAS-X) | [✅](https://doi.org/10.5281/zenodo.21887809) | [arXiv](https://arxiv.org/abs/2608.30404) |
| **Awakening ImageCAS** (SwinUNETRv2, nnU-Net ResUNet, ResNet50/101 + DSNT) | Coronary ostia localization | CCTA | ImageCAS (1,000), CAT08, ASOCA | [✅](https://github.com/AAMIASoftwares-research/HCATOstiaLocalizationRelease) | [✅](https://doi.org/10.5281/zenodo.23399623) | [arXiv](https://arxiv.org/abs/2611.09714) |
| **Coronary plaque nnU-Net** (German Heart Center Munich) | Coronary plaque segmentation | CCTA (curved reconstructions) | 1,642 patients | [✅](https://github.com/MM-DHM/nnUNet-Coronary-CTA-Segmentation) | ✅ (link in repo) | [PLOS ONE](https://doi.org/10.1371/journal.pone.0343887) |
| **AAOCA** | Anomalous aortic origin of coronary arteries: detection & risk classification | CCTA | — | [✅](https://github.com/AI-in-Cardiovascular-Medicine/AAOCA) | ✅ (link in repo) | [Nat Commun](https://doi.org/10.1038/s41467-025-58362-9) |
| **TotalSegmentator** `coronary_arteries` | Coronary artery segmentation | CT (contrast or non-contrast) | — | [✅](https://github.com/wasserth/TotalSegmentator) | ⚠️ | — |

### Coronary Artery Calcium

| Model | Task | Input | Training Data | Code | Weights | Paper |
|---|---|---|---|:---:|:---:|:---:|
| **DeepCAC2** | Heart & CAC segmentation, CAC score, risk category | Non-contrast chest CT | Framingham Heart Study (777 gated CT series) | [✅](https://github.com/MHubAI/models/tree/main/models/deepcac2) | [✅](https://mhub.ai/models/deepcac2) | [arXiv](https://arxiv.org/abs/2603.24633) |
| **S2CAC** | Semi-supervised CAC segmentation & scoring | CT | — | [✅](https://github.com/JinkuiH/S2CAC) | ✅ (link in repo) | [MedIA](https://doi.org/10.1016/j.media.2025.103823) |
| **AI-CAC** (Veterans Affairs) | CAC segmentation & scoring | Non-gated non-contrast chest CT | 446 VA chest CTs | [✅](https://github.com/Raffi-Hagopian/AI-CAC) | [✅](https://github.com/Raffi-Hagopian/AI-CAC/releases) | [NEJM AI](https://doi.org/10.1056/AIoa2400937) |
| **SEGMENT-CACS** | Segment-level CAC scoring | Non-contrast cardiac CT | DISCHARGE trial (1,514 patients) | [✅](https://github.com/Berni1557/SEGMENT-CACS) | ✅ (in repo) | [Insights Imaging](https://doi.org/10.1186/s13244-024-01827-0) |
| **DeepCAC** | Heart localization & CAC scoring | Chest CT | — | [✅](https://github.com/AIM-Harvard/DeepCAC) | ✅ (in repo) | [Nat Commun](https://doi.org/10.1038/s41467-021-20966-2) |

### Cardiac Structures & Aorta

| Model | Task | Input | Training Data | Code | Weights | Paper |
|---|---|---|---|:---:|:---:|:---:|
| **TotalSegmentator** `heartchambers_highres` | Myocardium, 4 chambers, aorta, pulmonary artery (high resolution) | CT (contrast or non-contrast) | 1,559 images | [✅](https://github.com/wasserth/TotalSegmentator) | ⚠️ | — |
| **TotalSegmentator** `aortic_sinuses` | LVOT and aortic cusps | CT | — | [✅](https://github.com/wasserth/TotalSegmentator) | ⚠️ | — |
| **TotalSegmentator** `total` | 117 structures incl. heart, aorta, LAA, pulmonary veins, great vessels | CT | TotalSegmentator (1,228) | [✅](https://github.com/wasserth/TotalSegmentator) | ✅ | [Radiol AI](https://doi.org/10.1148/ryai.230024) |
| **CADS** | 167 structures incl. chambers, myocardium, pericardium, aorta | CT | CADS (22,022) | [✅](https://github.com/murong-xu/CADS) | [✅](https://github.com/murong-xu/CADS/releases) | [arXiv](https://arxiv.org/abs/2507.22953) |
| **VISTA3D** (MONAI) | 127 structures incl. heart, aorta, LAA, pulmonary veins | CT | 20+ public datasets | [✅](https://github.com/Project-MONAI/VISTA) | [✅](https://huggingface.co/MONAI/VISTA3D-HF) | [arXiv](https://arxiv.org/abs/2406.05285) |
| **Platipy** cardiac substructures | Whole heart + 17 substructures (chambers, great vessels, coronaries, valves) | Radiotherapy planning chest CT | 300 CT (whole heart), 30-CT atlas | [✅](https://github.com/pyplati/platipy) | [✅](https://zenodo.org/records/6585664) · [atlas](https://zenodo.org/records/6592437) | [Phys Eng Sci Med](https://doi.org/10.1007/s13246-023-01231-w) |
| **CaSuSt** | Heart, 4 chambers, RCA, LAD, LCX | Non-contrast radiotherapy planning chest CT | 160 CT | [✅](https://github.com/LennyN95/CaSuSt) | [✅](https://zenodo.org/records/7836696) | Physica Medica 2022 |
| **ROCardS** | Heart, 4 chambers, LM, LAD, LCX, RCA, PDA (cardiac dose / toxicity risk) | Radiotherapy planning chest CT | 560 CT (BWH/DFCI) | [✅](https://github.com/AIM-Harvard/ROCardS) | [✅](https://github.com/AIM-Harvard/ROCardS/tree/main/ROCardS/data/models) | [arXiv](https://arxiv.org/abs/2511.14971) |
| **ncLVMass-Net** (NTU) | LV myocardium segmentation & LV mass estimation | Non-contrast cardiac CT | 2,021 patients (Taiwan) | [✅](https://github.com/AI-Application-and-Integration-Lab/ncLVMass-Net) | [✅](https://huggingface.co/AI2Lab-NTU/ncLVMass-Net) | — |
| **AortaSeg24 2nd place** (Hierarchical Semantic Learning) | Aortic branches & zones (23 classes) | CTA | AortaSeg24 (50) | [✅](https://github.com/PengchengShi1220/AortaSeg24) | [✅](https://huggingface.co/spc819/AortaSeg24) | [arXiv](https://arxiv.org/abs/2511.14187) |

### Pericardium

| Model | Task | Input | Training Data | Code | Weights | Paper |
|---|---|---|---|:---:|:---:|:---:|
| **TotalSegmentator** `pleural_pericard_effusion` / `trunk_cavities` | Pericardial effusion / pericardium, mediastinum | CT | 600 (effusion) | [✅](https://github.com/wasserth/TotalSegmentator) | ✅ | — |
| **Pericardial effusion nnU-Net** (University Hospital Basel) | Pericardial effusion detection, segmentation, classification | Chest CT | 316 | — | [✅](https://zenodo.org/records/6384747) | [Diagnostics](https://doi.org/10.3390/diagnostics12051045) |

### Foundation Models & VLMs

| Model | Task | Input | Training Data | Code | Weights | Paper |
|---|---|---|---|:---:|:---:|:---:|
| **CT-CLIP** | Zero-shot abnormality detection (incl. cardiomegaly, coronary calcification, pericardial effusion) | Non-contrast chest CT | CT-RATE (25,692 scans) | [✅](https://github.com/ibrahimethemhamamci/CT-CLIP) | [⚠️](https://huggingface.co/datasets/ibrahimhamamci/CT-RATE) | [arXiv](https://arxiv.org/abs/2403.17834) |
| **CT-CHAT** | Chest CT visual question answering | Non-contrast chest CT | CT-RATE | [✅](https://github.com/ibrahimethemhamamci/CT-CHAT) | [⚠️](https://huggingface.co/datasets/ibrahimhamamci/CT-RATE) | [arXiv](https://arxiv.org/abs/2403.17834) |
| **Cardiac-CLIP** | Cardiac CT vision-language model (zero-shot abnormalities, CAC grading, stenosis) | Cardiac CT | ~131k CT + 11,106 CT–report pairs | [✅](https://github.com/Sliver-g/Cardiac-CLIP) | [✅](https://drive.google.com/file/d/1fxvOIYb_xMHYmTlHAvDmcMBPdPn6-uCn/view?usp=drive_link) | [arXiv](https://arxiv.org/abs/2507.22024) |
| **CORA** (encoder) | Pathology-centric CCTA representation (plaque, stenosis, MACE) | CCTA | 10,138 unlabeled CCTA | [✅](https://github.com/Advanced-AI-in-Medicine-and-Physics-Lab/CORA) | [✅](https://drive.google.com/file/d/1ATK9GbN5wt89HkSZRUI2z9WoFGNFfwbb/view?usp=sharing) | [arXiv](https://arxiv.org/abs/2603.24847) |

<details>
<summary><b>Code available, weights not released</b></summary>

- **ImageCAS baseline** – the benchmark and weights are available only on request by email ([GitHub](https://github.com/XiaoweiXu/ImageCAS-A-Large-Scale-Dataset-and-Benchmark-for-Coronary-Artery-Segmentation-based-on-CT)). Weights of a re-trained ImageCAS baseline are included in the ImageCAS-X release.
- **CardiacCT-Research** – coronary segmentation, vessel labeling, PCAT, EAT, and CAC framework; weights on request ([GitHub](https://github.com/HarryTRAN207/CardiacCT-Research))
- **WoF (World of Forms)** – one-shot surface meshing of coronary lumen and LV in CCTA ([GitHub](https://github.com/RoelvH97/WoF) · [MedIA](https://doi.org/10.1016/j.media.2025.103582))
- **GIMM** – multi-view coronary angiography matching trained on CCTA-derived synthetic angiograms; weights on request ([GitHub](https://github.com/medipixel/GIMM))
- **CCT-FM** – cardiac CT foundation model and 14-structure whole-heart segmentation; weights announced but no download link yet ([GitHub](https://github.com/AI-in-Cardiovascular-Medicine/CCT-FM) · [arXiv](https://arxiv.org/abs/2607.11287))
- **CNNTracker** – coronary centerline extraction, trained on CAT08 ([GitHub](https://github.com/iolag/CNNTracker) · [MedIA](https://doi.org/10.1016/j.media.2018.10.005))
- **FanCNN** – coronary plaque quantification and CAD-RADS prediction ([GitHub](https://github.com/RoelvH97/FanCNN) · [arXiv](https://arxiv.org/abs/2310.11297))
- **SMIT-HeartSubSeg** – cardiac substructure segmentation for RT planning CT; the weight download link in the README is currently broken ([GitHub](https://github.com/The-Veeraraghavan-Lab/SMIT-HeartSubSeg) · [phiRO](https://doi.org/10.1016/j.phro.2026.101011))
- **SEG.A. 2023 solution (Wodzinski)** – weights on request; can be run online on [Grand Challenge](https://grand-challenge.org/algorithms/sega_mw/) ([GitHub](https://github.com/MWod/SEGA_MW_2023))

</details>

---

## Challenges & Benchmarks

| Challenge | Venue | Year | Task | Data | Link |
|---|:---:|:---:|---|---|:---:|
| ImageCAS-X benchmark | arXiv | 2026 | Coronary lumen segmentation, centerline extraction (8 methods) | 800 CCTA (560 / 80 / 160) | [GitHub](https://github.com/kitbransby/ImageCAS-X) |
| CARE-WHS (CARE 2024–2025) | MICCAI | 2025 | Multi-center whole heart segmentation (7 structures) | 94 CT + 132 MRI | [Challenge page](https://zmic.org.cn/care_2025/track3/) |
| AortaSeg24 | MICCAI | 2024 | Aortic branches & zones segmentation (23 classes) | 100 CTA (50 / 10 / 40) | [Challenge page](https://aortaseg24.grand-challenge.org/) |
| SEG.A. 2023 | MICCAI | 2023 | Aortic vessel tree segmentation, surface & volume meshing | 56 CTA (AVT) + hidden test set | [Challenge page](https://multicenteraorta.grand-challenge.org/) |
| ASOCA | MICCAI | 2020 | Coronary artery segmentation | 60 CCTA (40 train / 20 test) | [Challenge page](https://asoca.grand-challenge.org/) |
| MM-WHS | MICCAI (STACOM) | 2017 | Whole heart segmentation (7 structures) | 60 CT + 60 MRI | [Challenge page](https://zmiclab.github.io/zxh/0/mmwhs/) |
| orCaScore | MICCAI | 2014 | Coronary artery calcium scoring | 72 patients (32 train / 40 test) | [Challenge page](https://orcascore.grand-challenge.org/) |
| CLS12 | MICCAI | 2012 | Stenosis detection & quantification, lumen segmentation | 48 CCTA (18 train / 30 test) | Offline · [Paper](https://doi.org/10.1016/j.media.2013.05.007) |
| CAT08 | MICCAI | 2008 | Coronary centerline extraction | 32 CCTA (8 train / 24 test) | Offline · [Paper](https://doi.org/10.1016/j.media.2009.06.003) |

---

## Software & Toolkits

### Vessel Analysis & Centerlines

| Tool | Description | Language | Link |
|---|---|:---:|:---:|
| **VMTK** – Vascular Modeling Toolkit | Vessel segmentation, centerline extraction, and geometric analysis | C++ / Python | [GitHub](https://github.com/vmtk/vmtk) · [Docs](https://vmtk.github.io) |
| **SlicerVMTK** | 3D Slicer extension: vesselness filtering, vessel segmentation, centerline extraction, cross-section analysis, stenosis measurement | Python | [GitHub](https://github.com/vmtk/SlicerExtension-VMTK) |
| **Curved Planar Reformat** (SlicerSandbox) | Straightened / curved planar reformation of vessels in 3D Slicer | Python | [GitHub](https://github.com/lassoan/SlicerSandbox) |
| **SlicerHeart** | 3D Slicer extension for cardiac image import, quantification, and valve / implant planning | Python | [GitHub](https://github.com/SlicerHeart/SlicerHeart) |
| **AortaExplorer** | Aorta segmentation by ESC segment, diameters, cross-sectional areas, and tortuosity (built on TotalSegmentator; `pip install`) | Python | [GitHub](https://github.com/RasmusRPaulsen/AortaExplorer) |
| **multimodars** | Fusion and registration of CCTA with IVUS / OCT (pullback registration, centerline alignment) | Rust / Python | [GitHub](https://github.com/yungselm/multimoda-rs) |
| **HCATNetwork** | Graph data structure for coronary artery trees (NetworkX-based) | Python | [GitHub](https://github.com/AAMIASoftwares-research/HCATNetwork) |

### CFD & Hemodynamics (CT-FFR)

| Tool | Description | Language | Link |
|---|---|:---:|:---:|
| **SimVascular** | End-to-end pipeline from image segmentation to patient-specific blood flow simulation | C++ | [GitHub](https://github.com/SimVascular/SimVascular) · [Website](https://simvascular.github.io) |
| **svMultiPhysics** (formerly svFSIplus) | Finite-element multiphysics solver (fluid, solid, FSI) for cardiovascular modeling | C++ | [GitHub](https://github.com/SimVascular/svMultiPhysics) |
| **svZeroDSolver** | Lumped-parameter (0D) solver for blood flow and pressure, e.g. coronary boundary conditions | C++ | [GitHub](https://github.com/SimVascular/svZeroDSolver) |
| **svOneDSolver** | 1D solver for flow and pressure in deformable vessel networks | C++ | [GitHub](https://github.com/SimVascular/svOneDSolver) |
| **CoronaryHemodynamics** | Automated coronary hemodynamics simulation framework based on OpenFOAM | C | [GitHub](https://github.com/alundilong/CoronaryHemodynamics) · [arXiv](https://arxiv.org/abs/2501.08340) |
| **HemeLB** | Lattice-Boltzmann solver for blood flow in complex vascular geometries | C++ | [GitHub](https://github.com/hemelb-codes/hemelb) |

### Segmentation Frameworks

| Tool | Description | Language | Link |
|---|---|:---:|:---:|
| **nnU-Net** | Self-configuring U-Net framework; the baseline used by most cardiac CT segmentation papers | Python | [GitHub](https://github.com/MIC-DKFZ/nnUNet) |
| **MONAI** | PyTorch-based AI toolkit for healthcare imaging, incl. Auto3DSeg | Python | [GitHub](https://github.com/Project-MONAI/MONAI) |
| **MONAI Label** | AI-assisted annotation tool (integrates with 3D Slicer and OHIF) | Python | [GitHub](https://github.com/Project-MONAI/MONAILabel) |
| **TotalSegmentator** | Segmentation of 100+ CT structures, with heart chamber, coronary artery, and aortic sinus tasks | Python | [GitHub](https://github.com/wasserth/TotalSegmentator) |
| **nnUZoo** | nnU-Net v2-based zoo of ~70 CNN, Transformer, and Mamba trainers, incl. MAE pretraining ([arXiv](https://arxiv.org/abs/2503.01306)) | Python | [GitHub](https://github.com/AI-in-Cardiovascular-Medicine/nnUZoo) |
| **CTAug** | Cardiac CT artifact augmentations (calcification, pacemaker wires, metal streaks, step-and-shoot, motion) with MONAI adapters; `pip install ctaug` | Python | [GitHub](https://github.com/AI-in-Cardiovascular-Medicine/CTAug) |
| **platipy** | Imaging toolkit with cardiac substructure segmentation | Python | [GitHub](https://github.com/pyplati/platipy) |
| **MHub.ai** | Containerized, ready-to-run medical imaging AI models (incl. DeepCAC2, TotalSegmentator) | Python | [Website](https://mhub.ai) · [GitHub](https://github.com/MHubAI/models) |

### Viewers & Annotation

| Tool | Description | Language | Link |
|---|---|:---:|:---:|
| **3D Slicer** | Open-source platform for visualization, segmentation, and image computing | C++ | [Website](https://www.slicer.org) · [GitHub](https://github.com/Slicer/Slicer) |
| **ITK-SNAP** | Interactive 3D medical image segmentation tool | C++ | [Website](http://www.itksnap.org) · [GitHub](https://github.com/pyushkevich/itksnap) |
| **MITK** | Medical Imaging Interaction Toolkit | C++ | [Website](https://www.mitk.org) · [GitHub](https://github.com/MITK/MITK) |
| **HolOrama** | Desktop GUI for CCTA viewing and multi-label annotation, centerlines, NIfTI/STL export, and IVUS/OCT–CCTA fusion | Python | [GitHub](https://github.com/AI-in-Cardiovascular-Medicine/HolOrama) |
| **OHIF Viewer** | Web-based DICOM viewer | TypeScript | [Website](https://ohif.org) · [GitHub](https://github.com/OHIF/Viewers) |

### Calcium Scoring & Quantification

| Tool | Description | Language | Link |
|---|---|:---:|:---:|
| **CalciumScoring.jl** | Agatston, spatially weighted, and calcium mass scoring algorithms | Julia | [GitHub](https://github.com/MolloiLab/CalciumScoring.jl) |
| **PyRadiomics** | Radiomics feature extraction (e.g. pericoronary adipose tissue radiomics) | Python | [GitHub](https://github.com/AIM-Harvard/pyradiomics) · [Docs](https://pyradiomics.readthedocs.io) |

Deep learning CAC scoring models (DeepCAC2, AI-CAC, SEGMENT-CACS, S2CAC) are listed under [Pretrained Models](#coronary-artery-calcium).

### Synthetic Data & Reconstruction

| Tool | Description | Language | Link |
|---|---|:---:|:---:|
| **NV-Generate-CTMR** (MAISI-v2) | NVIDIA generative model for synthetic CT / MRI with paired segmentation masks | Python | [GitHub](https://github.com/NVIDIA-Medtech/NV-Generate-CTMR) · [Weights](https://huggingface.co/nvidia/NV-Generate-CT) |
| **MAISI-RT Sandbox** | Educational wrapper around MAISI-v2 with a `ct_chest_cardio` preset (heart, aorta, great vessels) and DICOM RT-STRUCT export | Python | [GitHub](https://github.com/MustafaKadhim/MAISI-v2-Educational-for-Radiotherapy-Research) |
| **ASTRA Toolbox** | GPU-accelerated tomographic reconstruction (FBP, SIRT, SART, CGLS; parallel, fan, and cone beam) | C++ / CUDA / Python | [GitHub](https://github.com/astra-toolbox/astra-toolbox) |

### Python Libraries & Meshing

| Tool | Description | Language | Link |
|---|---|:---:|:---:|
| **SimpleITK** | Simplified interface to ITK for image I/O, filtering, and registration | C++ / Python | [GitHub](https://github.com/SimpleITK/SimpleITK) |
| **pydicom** | Read, modify, and write DICOM files | Python | [GitHub](https://github.com/pydicom/pydicom) |
| **highdicom** | High-level DICOM SEG and Structured Report handling | Python | [GitHub](https://github.com/ImagingDataCommons/highdicom) |
| **nibabel** | Read and write NIfTI and other formats | Python | [GitHub](https://github.com/nipy/nibabel) |
| **PyVista** | 3D visualization and mesh processing (VTK) | Python | [GitHub](https://github.com/pyvista/pyvista) |
| **TetGen** | Tetrahedral mesh generator (Python wrapper available) | C++ | [Website](https://wias-berlin.de/software/tetgen/) · [Python](https://github.com/pyvista/tetgen) |
| **meshio** | I/O for many mesh formats | Python | [GitHub](https://github.com/nschloe/meshio) |

---

## Review Papers

| Paper | Venue | Year | Topic | Link |
|---|:---:|:---:|---|:---:|
| [Towards Fixing Vessel Segmentation Breakage: A Systematic Review](https://doi.org/10.3390/jcm15156077) | J Clin Med | 2026 | Topology-preserving vessel segmentation (coronary, peripheral, abdominal CTA) | [DOI](https://doi.org/10.3390/jcm15156077) |
| [Enhancing CCTA image quality: a review of deep learning approaches for advanced artifact correction and denoising](https://doi.org/10.1007/s10462-025-11311-w) | Artif Intell Rev | 2025 | CCTA artifact correction and denoising | [DOI](https://doi.org/10.1007/s10462-025-11311-w) |
| [A systematic review on deep learning-enabled coronary CT angiography for plaque and stenosis quantification and cardiac risk prediction](https://doi.org/10.1016/j.ejro.2025.100652) | Eur J Radiol Open | 2025 | DL for CCTA plaque, stenosis and risk | [DOI](https://doi.org/10.1016/j.ejro.2025.100652) |
| [Artificial Intelligence in Coronary Artery Calcium Scoring](https://doi.org/10.3390/jcm13123453) | J Clin Med | 2024 | AI for CAC scoring | [DOI](https://doi.org/10.3390/jcm13123453) |
| [Roadmap on the use of artificial intelligence for imaging of vulnerable atherosclerotic plaque in coronary arteries](https://doi.org/10.1038/s41569-023-00900-3) | Nat Rev Cardiol | 2023 | AI for vulnerable plaque imaging | [DOI](https://doi.org/10.1038/s41569-023-00900-3) |
| [Towards automated coronary artery segmentation: A systematic review](https://doi.org/10.1016/j.cmpb.2022.107015) | CMPB | 2022 | Coronary segmentation | [DOI](https://doi.org/10.1016/j.cmpb.2022.107015) |
| [Artificial Intelligence in Coronary CT Angiography: Current Status and Future Prospects](https://doi.org/10.3389/fcvm.2022.896366) | Front Cardiovasc Med | 2022 | AI in CCTA overview | [DOI](https://doi.org/10.3389/fcvm.2022.896366) |
| [Artificial intelligence in cardiovascular CT: Current status and future implications](https://doi.org/10.1016/j.jcct.2021.03.006) | JCCT | 2021 | AI in cardiac CT overview | [DOI](https://doi.org/10.1016/j.jcct.2021.03.006) |

---

## Clinical Guidelines

| Guideline | Society | Year | Topic | Link |
|---|:---:|:---:|---|:---:|
| [Interpretation and reporting of coronary computed tomographic angiography (2026 update): An expert consensus document of the Society of Cardiovascular Computed Tomography](https://doi.org/10.1016/j.jcct.2026.08.014) | SCCT | 2026 | CCTA interpretation & reporting (replaces 2014) | [DOI](https://doi.org/10.1016/j.jcct.2026.08.014) |
| [Use of AI in Cardiac CT and MRI: A Scientific Statement from the ESCR, EuSoMII, NASCI, SCCT, SCMR, SIIM, and RSNA](https://doi.org/10.1148/radiol.240516) | Multisociety | 2025 | AI in cardiac CT/MRI | [DOI](https://doi.org/10.1148/radiol.240516) |
| [2024 ESC Guidelines for the management of chronic coronary syndromes](https://doi.org/10.1093/eurheartj/ehae177) | ESC | 2024 | Chronic coronary syndromes, role of CCTA | [DOI](https://doi.org/10.1093/eurheartj/ehae177) |
| [Artificial Intelligence and Machine Learning for Cardiovascular Computed Tomography (CCT): A White Paper of the Society of Cardiovascular Computed Tomography (SCCT)](https://doi.org/10.1016/j.jcct.2024.08.003) | SCCT | 2024 | AI/ML in cardiac CT | [DOI](https://doi.org/10.1016/j.jcct.2024.08.003) |
| [Standards for quantitative assessments by coronary computed tomography angiography (CCTA): An expert consensus document of the SCCT](https://doi.org/10.1016/j.jcct.2024.05.232) | SCCT | 2024 | Quantitative plaque & stenosis | [DOI](https://doi.org/10.1016/j.jcct.2024.05.232) |
| [CAD-RADS™ 2.0 – 2022 Coronary Artery Disease-Reporting and Data System](https://doi.org/10.1016/j.jcct.2022.07.002) | SCCT/ACR/ACC/NASCI | 2022 | CAD-RADS 2.0 reporting | [DOI](https://doi.org/10.1016/j.jcct.2022.07.002) |
| [2021 AHA/ACC/ASE/CHEST/SAEM/SCCT/SCMR Guideline for the Evaluation and Diagnosis of Chest Pain](https://doi.org/10.1161/CIR.0000000000001029) | AHA/ACC | 2021 | Chest pain evaluation | [DOI](https://doi.org/10.1161/CIR.0000000000001029) |
| [SCCT 2021 Expert Consensus Document on Coronary Computed Tomographic Angiography](https://doi.org/10.1016/j.jcct.2020.11.001) | SCCT | 2021 | CCTA clinical use | [DOI](https://doi.org/10.1016/j.jcct.2020.11.001) |
| [Computed tomography imaging in the context of TAVI/TAVR: An expert consensus document of the SCCT](https://doi.org/10.1016/j.jcct.2018.11.008) | SCCT | 2019 | TAVI/TAVR planning CT | [DOI](https://doi.org/10.1016/j.jcct.2018.11.008) |
| [CAC-DRS: Coronary Artery Calcium Data and Reporting System. An expert consensus document of the SCCT](https://doi.org/10.1016/j.jcct.2018.03.008) | SCCT | 2018 | CAC reporting | [DOI](https://doi.org/10.1016/j.jcct.2018.03.008) |
| [2016 SCCT/STR guidelines for coronary artery calcium scoring of noncontrast noncardiac chest CT scans](https://doi.org/10.1016/j.jcct.2016.11.003) | SCCT/STR | 2017 | CAC on non-gated chest CT | [DOI](https://doi.org/10.1016/j.jcct.2016.11.003) |
| [SCCT guidelines for the performance and acquisition of coronary computed tomographic angiography](https://doi.org/10.1016/j.jcct.2016.10.002) | SCCT | 2016 | CCTA acquisition | [DOI](https://doi.org/10.1016/j.jcct.2016.10.002) |

---

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request.

## Citation

If you find this repository useful in your research, please cite it:

> Özel, M., & Kılıçarslan, B. *Awesome Cardiac CT: A Curated Repository of Datasets, Research Papers, Pretrained Models, and Open-Source Tools for Cardiac and Coronary CT Analysis.* Zenodo. https://doi.org/10.5281/zenodo.24948283

```bibtex
@misc{ozel_awesome_cardiac_ct,
  author    = {Özel, Mehdi and Kılıçarslan, Burak},
  title     = {Awesome Cardiac CT: A Curated Repository of Datasets, Research Papers, Pretrained Models, and Open-Source Tools for Cardiac and Coronary CT Analysis},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24948283},
  url       = {https://doi.org/10.5281/zenodo.24948283}
}
```

The DOI always resolves to the latest version. Citation metadata is also available in [CITATION.cff](CITATION.cff) (GitHub: *"Cite this repository"* button).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under [CC0 1.0 Universal](LICENSE). The licenses of the listed datasets, models, papers, and software are **not** affected and remain those set by their original authors. Always check the original license before use.
