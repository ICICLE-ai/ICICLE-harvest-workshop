# Hands-on 2: Smart Labeling Service for Object Detection

**What it does:** Smart Labeler helps you build an object-detection dataset quickly, starting from zero or just a few examples. You draw boxes yourself, or let AI assistance (SAM3) find the objects for you. Then you review and clean up the boxes and export them as COCO JSON. Behind the annotator is a full few-shot detection pipeline that runs on HPC through Tapis. It works in two ways:
- **Class supports:** the 7-step pipeline you'll see today.
- **ProtoRCD:** proposals, embeddings, and then human-in-the-loop triage.

**Which one to use:** Class supports suits a dataset where you can label a few examples of each class and let the pipeline find the rest. ProtoRCD suits a large set of candidate objects (proposals) where human labelling time is the bottleneck: you only label the ones the system is unsure about.

**Where to find it:** ICICLE services board → **Smart Labeling Service for Object Detection**

**What you'll use:** the shared **Demo Pipeline**, which comes with pre-loaded data. You won't create a pipeline or submit any HPC jobs.

> New to a term such as SAHI, NMS or COCO JSON? See the glossary in the [README](../README.md#glossary).

> To learn about every option in more depth, see the Smart Labeler README: <https://github.com/ICICLE-ai/smart_labeler>

---

## Part A: Open the demo pipeline

### Step 1: Open the service

On the ICICLE services board, click **Smart Labeling Service…** in the left sidebar. You can also click **Smart Labeling Service for Object Detection** under **Tier 1 → Domain-Agnostic AI**.

![Select Smart Labeling Service](images/01_home_select_smart_labeler.png)

### Step 2: Click Get started

On the Smart Labeler home page, click **Get started**. This opens the **Dashboard**.

![Click Get started](images/02_click_get_started.png)

### Step 3: Open the Demo Pipeline

Scroll down the Dashboard to the **Demo Pipelines** section. On the **Demo Pipeline** card (ID 2), click **Open Pipeline**.

![Open the Demo Pipeline](images/03_dashboard_open_demo_pipeline.png)

> The other cards are pipelines that people have already built, for example tree cover, plant disease, Apple_cider_rust and a ProtoRCD test. Please use only the **Demo Pipeline** today.

### Step 4: Open the File Explorer and pick an image

The pipeline opens in **Image Annotator**, which is the Annotation step.

1. Click the **File Explorer** tab on the left edge of the canvas.
2. Pick any image. The demo folder has several kinds of data, including:
   - agriculture: orange trees and leaf disease
   - ecology
   - fertilizer pellets, for detecting many small objects at once

![Open the File Explorer](images/04_open_file_explorer.png)

---

## Part B: Get to know the annotator

### Step 5: The controls

Each number on the screenshot matches a row in the table below.

![Annotator controls](images/05_annotator_toolbar.png)

| # | Control | What it does |
|---|---|---|
| 1–4 | Download / Import / Save / Save As | Download annotations to your computer, import a COCO or Default JSON file, save to a Tapis path, or save to a new path. **In this workshop use Download (1) only. Never use Save (3) or Save As (4) on the shared Demo Pipeline.** |
| 5–7 | Zoom in / Zoom out / Reset | Navigate the image. The mouse wheel zooms around the pointer. |
| 8 | **Draw** | Draw a box with two clicks (one corner, then the opposite corner) or by click-dragging. Press **Enter** to finish a box or **Esc** to cancel it. |
| 9 | **Edit box** | Move or resize an existing box |
| 10–11 | Graph mode / Image mode | Graph mode shows charts in later steps. Image mode returns to the picture. |
| 12 | **Line thickness** | Click to cycle the box outline between thin, medium and thick |
| 13 | **Show labels** | Show or hide the label names on the boxes |
| 14 | **AI assist (SAM3)** | Single Click, Exemplar or Text Prompt (see Part C) |
| 15 | File Explorer | Pick a folder and an image |
| 16 | Label for new annotations | Choose a label in advance so new boxes skip the label prompt. You can also type a new label name to start a new class. |
| 17 | Filter by label / flag | Show only boxes that have a given label or flag, such as **Needs Review**. You can also add your own flags. |
| 18 | Confidence | Hide boxes that score below a threshold. **Remove annotations below score** deletes them. |
| 19 | NMS | Merge boxes that overlap by more than the IoU value (0.95 by default) |
| 20 | Annotations list | Click a row to jump to that box. Each row has buttons to flag, edit or delete the box. |
| 21 | Next Step | Go to the next step of the pipeline |

**Try it:** draw two or three boxes by hand with **Draw (8)**, give them a label, and then resize one with **Edit box (9)**.

---

## Part C: AI-assisted annotation (SAM3)

Click **AI assist (14)** to open the **Segmentation Assisted Annotation (SAM3)** dialog. It has three modes:

| Mode | How you use it | Best for |
|---|---|---|
| **Single Click** | Click an object and SAM3 draws the box around it | Precise, one-at-a-time labeling |
| **Exemplar** | Draw one example, then click **Find similar** | Many objects that look alike, when you can't easily name them |
| **Text Prompt** | Type the class name(s) and SAM3 searches the whole image | Labeling everything in one go |

Two settings appear in every mode:
- **Detection Confidence:** the lowest score a detection needs in order to be kept. Raise it to cut false positives, or lower it to catch more objects.
- **Mask Precision:** how tightly the outline follows the object's edges.

### Step 6: Single Click

Enter these values, then click **ENTER**:

| Field | Value |
|---|---|
| Mode | `Single Click` |
| Label | `orange` |
| SAHI | `Disabled` |
| Detection Confidence | `0.3` |
| Mask Precision | `0.3` |

![SAM3 Single Click](images/06_sam3_single_click.png)

Now click on a few oranges. Each click adds a box labeled **orange**, along with its score.

![Single Click result](images/07_single_click_result.png)

### Step 7: Exemplar

Open AI assist again and enter these values, then click **ENTER**:

| Field | Value |
|---|---|
| Mode | `Exemplar` |
| Draw exemplar as | `Box` |
| Label | `orange` |
| Detection Confidence | `0.3` |
| Mask Precision | `0.3` |

![SAM3 Exemplar](images/08_sam3_exemplar.png)

Draw **one** box tightly around a single orange; it is outlined in red and labeled **Exemplar**. Then click **FIND SIMILAR** on the toolbar. SAM3 finds other objects that look like your example.

![Exemplar: Find similar](images/09_exemplar_find_similar.png)

### Step 8: Text Prompt

Open AI assist again and enter these values, then click **ENTER**:

| Field | Value |
|---|---|
| Mode | `Text Prompt` |
| Text Prompt/s | `orange` (to find more than one class, separate them with commas, e.g. `orange, leaf`) |
| SAHI | `Disabled` (turn it on for large images with small or densely packed objects) |
| Detection Confidence | `0.3` |
| Mask Precision | `0.3` |

![SAM3 Text Prompt](images/10_sam3_text_prompt.png)

SAM3 labels every orange it finds across the whole image. Now use the **Confidence (18)** slider to tidy up the results:
1. Drag it to about **0.35**. Boxes that score lower are hidden, and the counter shows something like `79 / 83`.
2. Click **Remove annotations below score** to delete the hidden boxes.
3. Click **NMS (19)** to merge boxes that overlap.

![Text Prompt with a confidence threshold](images/11_text_prompt_confidence.png)

### Step 9 (optional): Explore on your own

- Try **all three modes on different images**, for example leaves, ecology images and fertilizer pellets.
- Turn **SAHI** on and off on a dense image, such as the pellets, and compare how many objects are found.
- Move the **Detection Confidence** and **Confidence** sliders and see what changes.
- Add a second **label**, add a **flag** such as **Needs Review** to a doubtful box, and then use **Filter by label / flag**.
- Change the **line thickness (12)** and turn **label names (13)** on and off.

> Many people use this demo pipeline at the same time. Use **Download (1)** to keep a copy of your work on your computer, and **never click Save (3) or Save As (4)**: they would overwrite everyone's annotations.

---

## Part D (optional): Look through the rest of the pipeline (view only)

You don't need to enter anything here. Click each chip in the top bar, or **Next Step**, and look at what the demo pipeline has already produced.

| Step | What you'll see |
|---|---|
| **Build Class Supports** | Your labeled boxes are turned into an "embedding" for each class. Embeddings are produced by models from the Patra catalog, such as DINOv3 or BioCLIP. |
| **Optimize Patch Size** | Ground-truth boxes compared with predicted boxes at different crop sizes. An **IoU graph** shows which patch size works best. |
| **Configure Detection Job** | The settings for the detection job that runs on HPC: the proposer model, thresholds and SAHI tiling |
| **Visualize Proposals** | The candidate boxes the proposer found. Drag the objectness slider and look at the **Objectness Score Graph** to find a cut-off. |
| **Configure Classification Job** | How each proposal is matched to a class support, and the similarity threshold used |
| **Object Classification** | The final labeled detections. Drag the similarity slider, then **Download** the results as COCO JSON. |

**Why this matters:** you label a handful of examples, and the pipeline labels the rest of the dataset. There's no per-dataset retraining, so the same workflow works for crops, wildlife, drone images or microscopy.

**ProtoRCD (the other workflow):** ProtoRCD pipelines (marked **PROTORCD** on the dashboard) replace these steps with SAM3 proposals, image embeddings and human-in-the-loop triage. You label a small calibration batch, the system decides the confident cases, and it hands the uncertain ones back to you.

---

## Checklist

- [ ] I opened the **Demo Pipeline** from the Dashboard.
- [ ] I picked an image in the **File Explorer**.
- [ ] I drew and edited a box by hand.
- [ ] I used **Single Click**, **Exemplar → Find similar** and **Text Prompt**.
- [ ] I used the confidence threshold, NMS, labels, flags and filters.
- [ ] I looked through the remaining pipeline steps.

## Troubleshooting

| Problem | What to do |
|---|---|
| Nothing happens when I click on the image | Turn on **Draw (8)**. For Single Click, make sure you submitted the SAM3 dialog with **ENTER**. |
| Text Prompt finds too few objects | Lower **Detection Confidence** (for example to 0.2), or turn on **SAHI** for small objects. |
| Too many wrong boxes | Raise the **Confidence** slider, then click **Remove annotations below score**. |
| Boxes overlap each other | Click **NMS (19)**. |
