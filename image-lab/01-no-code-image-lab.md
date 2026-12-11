# Hands-on 1: No-Code Image Lab (OpenCV Image Playground)

**What it does:** No-Code Image Lab lets you try OpenCV pre-processing on your own images without writing any code. You pick operations, chain them into a pipeline, and see the result next to the original. Then you save the pipeline as `operations.json` and run it as a batch job over a whole folder of images.

**Where to find it:** ICICLE services board → **No-Code Image Lab**

> New to a term such as SAHI, NMS or COCO JSON? See the glossary in the [README](../README.md#glossary).

**Workshop data:**

| Setting | Value |
|---|---|
| File source | `Tapis file system` |
| Tapis system | `expanse-tapis-static` |
| Path | `/demo/preprocess` |

---

## Step 1: Open No-Code Image Lab

Sign in to the ICICLE services board. You can open No-Code Image Lab from either of these places:

- **No-Code Image Lab** in the left sidebar, or
- **Tier 1 → Domain-Agnostic CI → No-Code Image Lab**, then the **No-Code Image Lab →** link.

![Open No-Code Image Lab](images/01_home_select_image_lab.png)

## Step 2: Get to know the layout

![Image Lab layout](images/02_image_lab_main.png)

| Area | What it is |
|---|---|
| Left panel | The operation library: Filter, Edge detection, Thresholding, Morphology, Color space and Geometric transform |
| Centre | The **Original** image and the **Processed** image, side by side |
| Right panel | Your pipeline. Steps run from top to bottom, and you can drag them to reorder |
| Top bar | The file-source dropdown, plus the download, import and batch-job buttons |

## Step 3: Switch the file source to Tapis

The file source starts as `Local file system`. Use the dropdown at the top centre of the page to change it to **Tapis file system**.

![Select Tapis file system](images/03_select_tapis_file_system.png)

## Step 4: Open an image

Click **Open image** in the middle of the screen. If an image is already loaded, click **Change image** instead.

![Open image](images/04_open_image.png)

## Step 5: Choose the workshop image from Tapis

In the **Browse Tapis files** dialog:

1. Set **Tapis system** to **`expanse-tapis-static`**.
2. In **Path**, enter **`/demo/preprocess`** and press Enter, or click the search icon.
3. Click an image to load it. For example, pick `DJI_0091_0.bmp`.

![Browse Tapis files](images/05_browse_tapis_files.png)

## Step 6: Build a pre-processing pipeline

**Why pre-process?** The workshop image is a soybean plantation. To manage a soybean crop, growers need to count the beans and pods, ideally per plant, and to measure plant density. Before the images go to training and inference, we enhance the pods so they stand out from the leaves and soil. **HSV adjust** shifts the colours so the pods look different from the foliage, and **Invert** flips the brightness to make them stand out more. That makes the pods easier and more consistent for the model to find.

1. Click any operation in the left panel to add it to the pipeline. For example, add **Color space → HSV adjust** and then **Color space → Invert**.
2. The **Processed** panel updates straight away.
3. Use the controls on each step in the right panel:
   - **Toggle:** turns the step on or off. This is a quick way to compare results with and without it.
   - **Chevron:** opens the step's settings, such as Hue shift, Saturation and Value.
   - **Bin icon:** deletes the step.
   - **Drag handle (⋮⋮):** changes the order of the steps.

![Build a pipeline](images/06_build_pipeline.png)

> Try a few operations to see what each one does: Gaussian blur, then Canny edge, then Otsu threshold, then Morphological close. Notice that changing the order changes the result.

## Step 7: Save, reuse and batch-run the pipeline

Use the three numbered buttons at the top right of the page:

1. **Download `operations.json`:** saves your pipeline to a file.
2. **Import `operations.json`:** loads a pipeline you saved earlier, or one from a colleague.
3. **Configure a batch job:** runs the same pipeline on every image in a folder. You won't configure or submit a batch job in this workshop; it's shown so you know the option exists.

![Export, import and batch](images/07_export_import_batch.png)

---

## Checklist

- [ ] I opened No-Code Image Lab from the services board.
- [ ] I loaded an image from `expanse-tapis-static:/demo/preprocess`.
- [ ] I built a pipeline with at least two steps, then toggled and reordered them.
- [ ] I downloaded my pipeline as `operations.json`.

## Troubleshooting

| Problem | What to do |
|---|---|
| `expanse-tapis-static` isn't in the system list | Make sure you're signed in to the services board, then reopen the dialog. |
| The folder looks empty | Check that the path is exactly `/demo/preprocess`, then click the refresh icon. |
| The Processed panel says "Add a step to see output" | Add an operation, or switch on a step that's turned off. |
