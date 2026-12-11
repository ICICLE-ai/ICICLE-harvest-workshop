# Hands-on 3: ProtoRCD — Human-in-the-Loop Object Detection

**What it does:** ProtoRCD is the human-in-the-loop workflow inside the Smart Labeling Service. **RCD** stands for **Resolve, Clear and Defer**, the three things the triage does with each proposal: label it on its own (resolve), discard it as background (clear), or hand it to you (defer). It labels a large set of object proposals with as little human effort as possible:

1. **SAM3** finds candidate objects (*proposals*) in every image.
2. **DINOv3** and **BioCLIP** turn each proposal into an embedding.
3. A **triage** service asks you to label a small random *calibration batch*. It then auto-labels every proposal it is confident about and sends only the uncertain ones back to you, in small rounds.

In the example run below, a person labelled **93** proposals and the triage decided the other **1,193** on its own. These automatic decisions are **not ground truth**: they are the triage's best guesses. The spot-check in Step 8, with its 95% range for the triage's accuracy, is how you judge whether to trust them.

**Where to find it:** ICICLE services board → **Smart Labeling Service for Object Detection** → **Get started** (Dashboard)

**What you'll use:** proposals and embeddings that have already been computed, on a zebra/giraffe wildlife dataset. ProtoRCD was developed on animal datasets like this one, so the same workflow suits **animal husbandry**, for example counting or identifying livestock in drone or camera images. You won't submit any HPC jobs. You'll go straight to labelling.

> New to a term such as SAHI, NMS or COCO JSON? See the glossary in the [README](../README.md#glossary).

> For the full ProtoRCD reference, including how to run the proposal and embedding jobs yourself, see the Smart Labeler README: <https://github.com/ICICLE-ai/smart_labeler#how-to-run-a-protorcd-pipeline>

---

## Part A: Create a ProtoRCD pipeline

### Step 1: Click New Pipeline

Open the Smart Labeler **Dashboard** (Services board → Smart Labeling Service → **Get started**) and click **+ New Pipeline**, in the top right.

![New Pipeline](images/01_dashboard_new_pipeline.png)

### Step 2: Fill in the New Pipeline form

| # | Field | Value |
|---|---|---|
| 1 | Pipeline Name | `HIL pipeline <your name>` |
| 2 | SLURM Account | `uot260` (the workshop's Expanse allocation) |
| 3 | Detection approach | **ProtoRCD (human-in-the-loop)** |
| – | Description | Optional, for example `trial 1` |
| 4 | | Click **Create & Open** |

![Create a ProtoRCD pipeline](images/02_create_protorcd_pipeline.png)

> The detection approach **cannot be changed later**. If you pick Class supports by mistake, create a new pipeline.

---

## Part B: Point the pipeline at the precomputed files

### Step 3: Use the existing proposals and embeddings

The **Configure ProtoRCD jobs** page has two job cards: **Proposal generation** (SAM3) and **Embedding generation** (DINOv3 + BioCLIP). **Don't submit either job.** For this workshop, the outputs of both jobs already exist on Expanse.

Scroll down, expand **Already have proposals and embeddings?**, and enter these values:

| # | Field | Value |
|---|---|---|
| 1 | HPC system | `Expanse - Authenticated (SDSC)` |
| 2 | Image directory | `/demo/protorcd/images` |
| 3 | Proposals file | `/demo/protorcd/detect/proposals.coco.json` |
| 4 | DINOv3 embeddings | `/demo/protorcd/embed/dinov3_box.npz` |
| 5 | BioCLIP embeddings | `/demo/protorcd/embed/bioclip_box.npz` |
| 6 | Export directory | `/shared/output/<yourname>`, replacing `<yourname>` with your own name, for example `/shared/output/priya` |
| 7 | | Click **Use these files** |

![Use existing proposals and embeddings](images/03_use_existing_files.png)

Then click **Continue to human in the loop →** at the bottom of the page.

> **What the two jobs would have done:**
> - **Proposal generation** runs SAM3 over every image and writes `proposals.coco.json`.
> - **Embedding generation** crops every proposal and embeds it with DINOv3 and BioCLIP, writing one `.npz` file per model.
>
> Both jobs run on HPC through Tapis. Each card has a **Run it yourself** option, which gives you scripts to run on a login node instead.

---

## Part C: Human in the loop

### Step 4: Start a labelling session

| # | Field | Value |
|---|---|---|
| 1 | Classes | Type `zebra` and press **Enter**, then type `giraffe` and press **Enter**. **Background** is always available. |
| 2 | Rounds | `10` (the number of review rounds you plan to do; you can add more later) |
| | Batch size | `20` (proposals per round) |
| | Calibration batch | `50` (labelled once, at the start) |
| | Seed | `0` (the same seed gives the same batches) |
| 3 | | Click **Start session** |

![Start a labelling session](images/04_start_labelling_session.png)

> If you see **Continue where you left off** on the right, it means you already have a session in progress. Click **Resume session** to go back to it. If you start a new session instead, the old one is discarded.

### Step 5: Get to know the labelling screen

![Calibration batch](images/05_calibration_batch.png)

| # | Control | What it does |
|---|---|---|
| 1 | **Class picker** | Pick a class (**Background**, **zebra** or **giraffe**), then click crops to give them that class. The numbers **0 / 1 / 2** are keyboard shortcuts. Use **Add a class** if you spot a new kind of object. |
| 2 | **Rest are background** | Marks every crop you haven't labelled yet as Background |
| 3 | **Submit calibration labels** | Becomes active once every crop in the batch has a label |
| 4 | **Images / Crops** and **Crop context** (Tight / Some / Wide) | Switch between cropped proposals and full images, and choose how much surrounding area to show around each crop |
| 5 | **Progress cards** | Show the current round, how many you've labelled, how many were auto-decided, how many are still deferred, and the spot-check accuracy |

### Step 6: Label the calibration batch

Pick **zebra**, then click every zebra crop. Pick **giraffe**, then click every giraffe crop. Anything else, such as the safari vehicle or empty ground, should be **Background**. The card's border and tag change colour as you label.

![Label crops](images/06_label_crops.png)

When the counter shows **50 / 50 labelled**, click **Submit calibration labels** (1).

![Submit calibration labels](images/07_submit_calibration.png)

> **Why calibration matters:** these 50 random labels tell the triage how confident it needs to be before it decides on its own. Label them carefully.

### Step 7: Work through the deferred rounds

After calibration, the triage:
- **resolves** (auto-labels) every proposal it is sure about,
- **clears** proposals it is sure are background, and
- gives you a batch of 20 of the proposals it is **least sure** about.

Label each batch in the same way and submit it. Keep watching the progress cards. **Still deferred** drops quickly while **Auto-decided** climbs. Carry on until the page says **Nothing left to review**. In the example run, that took only **3 rounds**.

---

## Part D: Check, review and export

### Step 8: Choose what to do with the results

![Triage finished](images/08_triage_finished.png)

| # | Option | What it does |
|---|---|---|
| 1 | **Check the automatic decisions:** set a Sample size (for example `50`), then click **Draw a sample** | You label a random sample of the triage's own decisions. The page then reports the agreement and a 95% range for the triage's accuracy. Do this before you use the labels: the auto-decisions are not ground truth. If the accuracy is not good enough, add more rounds. |
| 2 | **Review in the annotator:** click **Open in the annotator** | Opens the full images so you can confirm, fix, flag or delete every box. Keep both checkboxes ticked. Auto-decided boxes are flagged **auto-decided**, and undecided ones are added as `unknown` with a **Needs Review** flag. |
| 3 | **Export as is:** click **Download COCO** or **Save next to the embeddings on HPC** | Gives you a COCO file of every labelled object. Your labels take priority, then spot-check corrections, then the triage's decisions. |

The **Rounds** table at the bottom shows how many proposals you labelled, how many were auto-labelled, how many were cleared and how many were still deferred after each round.

### Step 9: Review the triage results in the annotator

The annotator opens with a review file in your export directory. Open the **File Explorer** to move between images. Then:

- Use **Filter by flag → Auto-Decided** (1) to step through only the boxes the triage labelled on its own.
- **Confirm** a box by removing its flag, or fix its label or outline with **Edit box**.
- Flag anything doubtful as **Needs Review**, and delete wrong boxes.
- **Save** writes your edits to the review file, and **Download** exports COCO or JSON.

All the annotator controls are explained in [Hands-on 2: Smart Labeler](../smart-labeler/02-smart-labeler.md#part-b-get-to-know-the-annotator).

![Review in the annotator](images/09_review_in_annotator.png)

---

## Checklist

- [ ] I created a **ProtoRCD** pipeline.
- [ ] I pointed it at the precomputed proposals and embeddings, using my own export directory.
- [ ] I started a session with the classes `zebra` and `giraffe`.
- [ ] I labelled and submitted the 50-crop calibration batch.
- [ ] I worked through the deferred rounds until **Nothing left to review**.
- [ ] I drew a spot-check sample and/or reviewed the auto-decided boxes in the annotator.
- [ ] I downloaded a COCO file.

## Troubleshooting

| Problem | What to do |
|---|---|
| **Use these files** reports a path error | Check each path against the table in Step 3. They're case-sensitive. The system must be `Expanse - Authenticated (SDSC)`. |
| **Continue to human in the loop** is greyed out | Click **Use these files** first and wait for the paths to be checked. |
| **Submit calibration labels** is greyed out | Every crop needs a label. Use **Rest are background** for the ones that are left. |
| Crops load slowly ("Loading images 24 / 40") | Wait for the progress bar to finish, or click **Refresh**. |
| I can't tell what a crop is | Switch **Crop context** to **Wide**, or switch to **Images** to see it in the full picture. |
| Save fails with a 403 error | You don't have write access to that folder. Use `/shared/output/<yourname>`. |
