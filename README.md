# SiteScope IROS Workshop – Experimental Data

This repository contains the experimental data associated with the SiteScope IROS Workshop study.

The repository provides the 360° images and PDF reports generated during the manual and scheduled robotic workflow trials. The same images can also be accessed through a dedicated SiteScope account for interactive viewing.

## Repository Contents

The data are organized into two folders corresponding to the two evaluated workflows:

- `Manual Workflow`
- `Scheduled Robotic Workflow`

Each workflow folder contains:

- `Images` – 360° images collected during the five experimental runs.
- `Reports` – PDF reports generated from the CP1 image of each run.

The overall structure is:

```text
.
├── Manual Workflow/
│   ├── Images/
│   │   ├── CP1/
│   │   │   ├── Run1.jpg
│   │   │   ├── Run2.jpg
│   │   │   ├── Run3.jpg
│   │   │   ├── Run4.jpg
│   │   │   └── Run5.jpg
│   │   ├── CP2/
│   │   │   ├── Run1.jpg
│   │   │   └── ...
│   │   ├── CP3/
│   │   │   ├── Run1.jpg
│   │   │   └── ...
│   │   └── CP4/
│   │       ├── Run1.jpg
│   │       └── ...
│   └── Reports/
│       ├── CP1Run1.pdf
│       ├── CP1Run2.pdf
│       ├── CP1Run3.pdf
│       ├── CP1Run4.pdf
│       └── CP1Run5.pdf
│
└── Scheduled Robotic Workflow/
    ├── Images/
    │   ├── CP1/
    │   │   ├── Run1.jpg
    │   │   ├── Run2.jpg
    │   │   ├── Run3.jpg
    │   │   ├── Run4.jpg
    │   │   └── Run5.jpg
    │   ├── CP2/
    │   │   ├── Run1.jpg
    │   │   └── ...
    │   ├── CP3/
    │   │   ├── Run1.jpg
    │   │   └── ...
    │   └── CP4/
    │       ├── Run1.jpg
    │       └── ...
    └── Reports/
        ├── CP1Run1.pdf
        ├── CP1Run2.pdf
        ├── CP1Run3.pdf
        ├── CP1Run4.pdf
        └── CP1Run5.pdf
```

## Images

Each workflow contains images from five runs at four predefined capture points:

- CP1
- CP2
- CP3
- CP4

Each capture-point folder contains five images, one from each run.

For example:

```text
Manual Workflow/Images/CP2/Run3.jpg
```

is the image captured at **CP2 during Manual Run 3**.

Similarly:

```text
Scheduled Robotic Workflow/Images/CP2/Run3.jpg
```

is the image captured at **CP2 during Scheduled Robotic Run 3**.

Each workflow contains 20 images, giving a total of **40 images** in the repository.

## Reports

One PDF report was generated for each experimental run.

The **CP1 image** from each run was used as the supporting image for report generation. Each workflow therefore contains five reports:

```text
CP1Run1.pdf
CP1Run2.pdf
CP1Run3.pdf
CP1Run4.pdf
CP1Run5.pdf
```

For example:

```text
Manual Workflow/Reports/CP1Run3.pdf
```

corresponds to the report generated from the CP1 image of **Manual Run 3**.

Similarly:

```text
Scheduled Robotic Workflow/Reports/CP1Run3.pdf
```

corresponds to the report generated from the CP1 image of **Scheduled Robotic Run 3**.

A total of **10 PDF reports** are provided: five from the manual workflow and five from the scheduled robotic workflow.

## View the Data in SiteScope

The experimental images are also available through a dedicated SiteScope account.

SiteScope allows the 360° images to be opened in the interactive panorama viewer and provides access to the associated experimental records.

**SiteScope:** https://sitescope.smart-crg.com/app/projects/iros-workshop-demo

**Username:** iros_demo

**Password:** IROSdemo26!SiteScope

After logging in, open the **IROS Workshop Demo** project to access the experimental data.

The demonstration account is provided for viewing the experimental material associated with this repository.

## Dataset Summary

| Content | Manual Workflow | Scheduled Robotic Workflow | Total |
| --- | ---: | ---: | ---: |
| Runs | 5 | 5 | 10 |
| Capture points per run | 4 | 4 | – |
| 360° images | 20 | 20 | 40 |
| PDF reports | 5 | 5 | 10 |

## Associated Paper

This repository accompanies the IROS Workshop paper:

**SiteScope: An End-to-End Schedule-Driven Robotic Workflow for Construction Progress Monitoring**

Aklile T. Mengiste, Samuel A. Prieto, and Borja García de Soto.


