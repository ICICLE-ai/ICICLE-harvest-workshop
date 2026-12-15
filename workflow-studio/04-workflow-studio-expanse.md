# Hands-on 4: Train an AI Model on Expanse with the No-Code Workflow Studio

**What it does:** In this guide you will train an AI model that looks at photos of apple leaves and draws outlines around spots of disease. You will run it on **Expanse**, the San Diego Supercomputer Center's (SDSC) supercomputer, straight from the No-Code Workflow Studio. You won't need a terminal at all.

**How this builds on the earlier labs:** Labs 1–3 each did one part by hand. In [Image Lab](../image-lab/01-no-code-image-lab.md) you prepared pictures, and in [Smart Labeler](../smart-labeler/02-smart-labeler.md) and [ProtoRCD](../protorcd/03-protorcd.md) you labeled objects. Here you chain the next steps into one workflow: train a model on labeled pictures, run it on new pictures, and check its outlines in Smart Labeler.

**You do not need to know how to code.** You will connect blocks on a screen, fill in a few settings and click Run. Go step by step. If something looks different from the pictures, raise your hand and a mentor will help. Trying this after the session? See [Getting help](#getting-help) at the end of this guide.

**Time:** once you click **Verify & launch** (Step 10), the run takes about **60 to 75 minutes**: training about 45 to 60 minutes, inference about 10 minutes, and up to 5 minutes for everything else. Jobs can also wait longer in the shared GPU queue when many people submit at once. That is longer than the session, so **start your full run, then do the [fallback workflow](#fallback-run-inference-with-a-ready-trained-model)** to see results during the session. Come back to your own run's results (Step 11) when it finishes.

## Before you start

1. Open <https://icicleai.tapis.io> in your browser. This is the portal you use to get to everything.
2. Sign in with your Google account, as in [Account setup](../account-setup/00-account-setup.md).
3. From the list of services, choose **No-Code Workflow Studio**.

> Wherever you see **brijesh** in a folder path in this guide or its pictures, replace it with **your own name**: the folder you created under `/users` in [Account setup, Step 11](../account-setup/00-account-setup.md#step-11-create-your-own-folder-on-expanse). For example, `/users/brijesh/experimentation/` becomes `/users/jsmith/experimentation/`. That way your files don't mix with anyone else's.
>
> You type this folder in **four places**: Run defaults (Step 1), the server settings for **Model Training** and for **Model Inference** (Step 7.3), and Run storage (Step 10).
>
> **Common slip:** typing your name differently in one of the four places, such as `jsmith` in one and `JSmith` or `j smith` in another. Pick one spelling, all lowercase with no spaces, and type it exactly the same way every time.

## The big picture

1. **Set your defaults** (Step 1).
2. **Build the workflow** (Steps 2 to 4): snap blocks together on a canvas and save it.
3. **Fill in the settings** (Steps 5 to 8): tell each block where the pictures are and how to work.
4. **Run it on Expanse** (Steps 9 and 10).
5. **Look at your results** (Step 11).
   **Short on time?** Use the [fallback workflow](#fallback-run-inference-with-a-ready-trained-model), which skips training and runs a model that was trained ahead of time.
6. **Optional, after the session:** [Try it later](#try-it-later): change one setting, use your own pictures or try another model.

## Words to know

| Word | What it means |
|---|---|
| **Expanse** | The San Diego Supercomputer Center's (SDSC) supercomputer. Your jobs run there. |
| **Tapis** | The system that sends your work to Expanse and tracks it. |
| **Job** | One piece of work sent to a computer, like training the model. |
| **Queue** | A waiting line for computers. CPU jobs and GPU jobs have separate lines. |
| **GPU** | A special chip that does lots of math at once. It makes AI training much faster. In the settings it's called `cuda`. |
| **Training** | Showing the model lots of examples so it gets better at the task. |
| **YOLO** | "You Only Look Once": the family of fast AI models you'll train. YOLO models can trace outlines (segmentation) in one pass over a picture. |
| **Epoch** | One full pass through all the training pictures. 20 epochs means the model studies every picture 20 times. |
| **Hyperparameter** | A setting you choose before training that controls how the model learns, such as epochs, batch size or learning rate (Step 7.2). |
| **Inference** | Using the trained model to make guesses on new pictures. |
| **Segmentation** | The model traces the exact outline of each sick spot. |
| **Template** | Your saved workflow. You can run it again any time. |

**Workshop settings at a glance:**

| Setting | Value |
|---|---|
| System | `expanse-tapis-static` |
| CPU queue | `tapisShared` |
| GPU queue | `tapisGPUshared` |
| Work dir | `/users/<your-name>/experimentation/` |
| Containers dir | `/demo/workflow/containers` |
| Allocation account | `uot260` |
| Reservation code | `hworkshop` |
| Training pictures | `/demo/workflow/dataset/apple_leaves` |
| Test pictures | `/demo/workflow/dataset/apple_leaves/test/images` |

Your finished workflow will look like this:

![The finished workflow: 6 blocks, 2 Tapis jobs](images/03_workflow_canvas.png)

---

## Build and train your AI model

### Step 1: Set your Run defaults

In this workshop every job runs on **Expanse (SDSC)**. These are the settings every workflow you run will start from. You only set them once.

1. On the Workflow Templates page, click **Run defaults** at the top right.
2. Fill in the boxes exactly as below:

| Setting | Enter |
|---|---|
| **System** | `expanse-tapis-static` |
| **CPU queue** | `tapisShared` |
| **GPU queue** | `tapisGPUshared` |
| **Work dir** | `/users/<your-name>/experimentation/` |
| **Containers dir** | `/demo/workflow/containers` |

3. Click **Save defaults**.

> **Heads up (name 1 of 4):** in the picture the work dir says **brijesh**. Type **your own name** there instead.

![Run defaults: click the button at the top right, then fill in these settings](images/01_run_defaults.png)

### Step 2: Create a new template

On the Workflow Templates page, click **Create New Template**. This opens an empty canvas (the big dotted area).

![Click Create New Template](images/02_create_new_template.png)

### Step 3: Add the blocks and connect them

The panel on the right lists all the blocks (steps) you can use. Drag these onto the canvas on the left:

- **Image Directory** (add **two** of these)
- **Model Training**
- **Visualization**
- **Model Inference**
- **Smart Labeler**

Dots on the **right** of a block are outputs. Dots on the **left** are inputs. To connect two blocks, click an output dot and drag a line to an input dot.

| From this block | Output | To this block | Input |
|---|---|---|---|
| Image Directory #1 (training pictures) | images | Model Training | dataset |
| Model Training | metrics | Visualization | results |
| Model Training | model | Model Inference | model |
| Image Directory #2 (test pictures) | images | Model Inference | images |
| Image Directory #2 (test pictures) | images | Smart Labeler | images |
| Model Inference | annotations | Smart Labeler | resume_annotations |

![Use the blocks on the right to build the workflow on the left](images/03_workflow_canvas.png)

### Step 4: Save your template

1. Click **Save Template** at the top right.
2. In the window that opens, enter a **Template Name** (for example *Apple leaf segmentation (expanse-tapis-static)*) and a short **Description**.
3. For **Allocation account**, enter **`uot260`**. This is the account that pays for your computer time on Expanse, so make sure it's exactly right.
4. Click **Confirm Save**. You'll go back to the canvas.

![Save Workflow Template](images/04_save_template.png)

> **Checkpoint:** your canvas should show **6 blocks** (2 Image Directory, Model Training, Visualization, Model Inference, Smart Labeler) and **6 connections**, matching the table in Step 3. Check that each line ends at the right input: for example, Image Directory #1 goes to **dataset** on Model Training, and Model Training's **model** output goes to Model Inference. Fix any wrong line now; a wiring mistake only shows up after the job has run.

### Step 5: Learn the two settings icons

Every block that runs a job has two icons at its top right:

- **Gear (blue):** changes the **step's settings**.
- **Chip (purple):** changes the **server settings**: which computer runs the step, and how much power it gets.

![The two settings icons on a block](images/05_settings_icons.png)

### Step 6: Point Image Directory #1 at the training pictures

1. Click the gear icon on the first **Image Directory** block (the one connected to Model Training).
2. For the system, pick **`expanse-tapis-static`**.
3. Click **Browse** and find the folder `/demo/workflow/dataset/apple_leaves`, or paste the path into the box and press Enter.
4. Click **Save Configuration**.

![Image Directory: pick the system and the folder](images/06_image_directory_training.png)

### Step 7: Set up Model Training

#### 7.1 Model & data tab

Click the gear icon on the **Model Training** block. On the **Model & data** tab, set:

| Setting | Choose | What it means |
|---|---|---|
| **Task** | Instance segmentation | The model will trace the outline of each sick spot. |
| **Framework** | YOLO (Ultralytics) | The family of AI models to use. |
| **Model** | YOLO11 Nano Seg (yolo11n-seg.pt) | Nano is the smallest and fastest version. |
| **Dataset .yaml** | data.yaml | The file in the dataset folder that describes the pictures. |
| **Experiment name** | leaf_disease_train | Just a name for your run. You can change it. |

> **Keep YOLO11 Nano Seg for today's run.** The **Model** dropdown has other YOLO models, and you can also use a checkpoint from the internet. Save those for later: see [Try it later: use a different YOLO checkpoint](#try-it-later-use-a-different-yolo-checkpoint).

![Model Training: the Model & data tab](images/07_training_model_data.png)

#### 7.2 Hyperparameters tab

Hyperparameters are the settings that control **how** the model learns. The defaults work well, but this is the best place to play around.

> **Tip:** change one setting at a time so you know what made the difference. If you get an "out of memory" error, make **Batch size** smaller, for example 8.

| Setting | Value | What it means |
|---|---|---|
| **Epochs** | 20 | How many times the model studies the whole set of training pictures. |
| **Batch size** | 16 | How many pictures the model looks at in one go. |
| **Early-stopping patience** | 10 | If the model stops improving for this many epochs in a row, training stops early. |
| **Seed** | 42 | A starting number for randomness, so you get the same result if you run it again. |
| **Device** | cuda | Use the GPU. |
| **Image size** | 640 | Pictures are resized to 640 pixels before training. |
| **Optimizer** | auto | The method used to adjust the model as it learns. |
| **Initial learning rate (lr0)** | 0.01 | How big a step the model takes each time it adjusts. |
| **Final LR fraction (lrf)** | 0.01 | The learning rate shrinks to this fraction by the end, so the last changes are small and careful. |

Click **Save Configuration** when you're done.

![Model Training: the Hyperparameters tab](images/07_training_hyperparameters.png)

#### 7.3 Server settings for training and inference

Click the purple chip icon on **Model Training**, enter these values, then click **Save**. Do the **same** on the **Model Inference** block.

> **Name 2 and 3 of 4:** the job working directory in the picture says **brijesh**. On **both** blocks, type your own name, spelled exactly as in Step 1.

| Setting | Enter |
|---|---|
| **Execution system** | `expanse-tapis-static` |
| **Queue** | `tapisGPUshared` |
| **Job working directory** | `/users/<your-name>/experimentation` |
| **Node count** | 1 |
| **Cores per node** | 10 |
| **Memory (MB)** | 16000 |
| **Max runtime (minutes)** | 60 |
| **GPUs** | 1 |

![Run configuration for training and inference](images/07_run_configuration.png)

### Step 8: Set up Model Inference

#### 8.1 Point Image Directory #2 at the test pictures

1. Click the gear icon on the second **Image Directory** block (the one connected to Model Inference and Smart Labeler).
2. Pick **`expanse-tapis-static`** and enter the path to the test pictures, `/demo/workflow/dataset/apple_leaves/test/images`, or click **Browse** to find it.
3. Click **Save Configuration**.

![Image Directory #2: the pictures to test on](images/08_image_directory_test.png)

#### 8.2 Inference settings

Click the gear icon on **Model Inference**. A green banner saying **Matches the connected Model Training step** means everything lines up.

- **Framework:** YOLO (Ultralytics)
- **Task:** Segmentation
- **Confidence threshold:** 0.25. Every guess gets a score from 0 to 1 for how sure the model is. Guesses below 0.25 are thrown away.
- **Image size:** 640 (keep it the same as training)
- **Device:** cuda

Click **Save Configuration**. Remember to set the server settings for this block too (Step 7.3).

![Model Inference settings](images/08_inference_settings.png)

### Step 9: Save a new version

Click **Save New Version** at the top right. **Do this every time you change anything**, otherwise your run will use the old settings.

![Save New Version](images/09_save_new_version.png)

> **Checkpoint:** before you run, check that:
>
> - both Image Directory blocks point at the right folders: training pictures in #1 (Step 6) and test pictures in #2 (Step 8.1),
> - Model Training and Model Inference **both** have their server settings, with queue `tapisGPUshared` and 1 GPU (Step 7.3),
> - the Model Inference block shows the green **Matches the connected Model Training step** banner (Step 8.2),
> - you clicked **Save New Version** after your last change.
>
> The training job can take up to an hour, so a minute spent checking now can save you a rerun.

### Step 10: Run the workflow on Expanse

1. Click the green **Run Workflow** button at the top. A panel opens on the right.
2. Fill it in as below:

| Setting | Enter |
|---|---|
| **Run type** | One job per step |
| **CPU steps** | System `expanse-tapis-static`, queue `tapisShared` |
| **GPU steps** | System `expanse-tapis-static`, queue `tapisGPUshared` |
| **Charge account** | `uot260` |
| **Reservation code** | `hworkshop` (in the same section, just below the charge account) |

> The CPU steps card shows **0 steps**: in this workflow only Model Training and Model Inference run jobs, and both are GPU steps.

![Run workflow: run type, where each step runs, charge account and reservation code](images/10_run_workflow.png)

3. Open **Storage & archive** and check these:

| Setting | Enter |
|---|---|
| **Work dir** | `/users/<your-name>/experimentation` (**name 4 of 4:** replace **brijesh** with your own name, spelled exactly as in Step 1) |
| **Archive system** | `expanse-tapis-static` |
| **Archive dir** | Leave empty. Outputs go to `…/experimentation/wf_runs`. |
| **Containers dir** | `/demo/workflow/containers` |

4. Click **Verify & launch**.

> **How long it takes:** training takes about 45 to 60 minutes and inference about 10 minutes, so expect about **60 to 75 minutes** in all, plus any wait in the GPU queue. While it runs, build the [fallback workflow](#fallback-run-inference-with-a-ready-trained-model).

![Run workflow: storage. Put your own name in the work dir](images/10_run_storage.png)

### Step 11: Watch it run and look at your results

#### 11.1 Check the status

After you click Verify & launch, the page switches to your run. Each block shows a badge with its status, and the run's overall status is at the top right.

| Badge | What it means | What to do |
|---|---|---|
| **PENDING** | The step hasn't started. Its block says what it's **waiting on**, for example "Waiting on: Model Training". | Nothing. It starts by itself when the step before it finishes. |
| **SUBMITTING_JOB** | The job is being sent to Expanse. | Wait. |
| **RUNNING** | The job is running on Expanse, or waiting in the GPU queue. | Wait. Training takes about 45 to 60 minutes. |
| **COMPLETED** | The step finished. | Go on to the next step. |
| **FAILED** | The step stopped with an error. | Click the block and read the logs (see below). |
| **CANCELLED** | The job was stopped before it finished. | Click the block and read the logs. |

![A run in progress: the Image Directory blocks are COMPLETED, Model Training is RUNNING, and the later steps are PENDING](images/11_run_status.png)

- **Click a block to see its status and logs.** For Model Training and Model Inference, look at the bottom of the logs for how many pictures **succeeded** and how many **failed**. If the failed count is 0, that step went well.
- When both jobs are **COMPLETED**, go on to Visualization and Smart Labeler.

> **When to ask for help:** right away if a step shows **FAILED** or **CANCELLED**. Also ask if a step stays on **SUBMITTING_JOB** for more than 10 minutes, or if Model Training is still **RUNNING** after 75 minutes. During the session, raise your hand. After it, see [Getting help](#getting-help). If you're running out of time, use the [fallback workflow](#fallback-run-inference-with-a-ready-trained-model).

#### 11.2 Click Visualization to see how well the model learned

Click the **Visualization** block. It shows your model's report card from training:

- **The four scores at the top** measure how accurate the model is: **higher is better**. **Box** scores check the box around each spot, and **Mask** scores check the traced outline.
- **Training curves** show the model's mistakes (its "loss") after each epoch, so **lower is better**. The blue line is the training pictures and the orange line is pictures the model didn't train on (validation). If both go down, the model is learning.
- Scroll down for more charts and **Training Details**, the settings the run used.

**How to read the scores:** **mAP50** counts a guess as right when it overlaps the real spot by at least half, while **mAP50-95** is much stricter, so its number is always lower. Mask scores are usually lower than Box scores, because tracing an exact outline is harder than drawing a box around it.

![Visualization: the training scores and training curves](images/11_visualization.png)

#### 11.3 Click Smart Labeler to see the inference results

Click the **Smart Labeler** block. It opens the test pictures with the outlines your model drew on them.

1. In **File Explorer** on the left, click a picture to open it.
2. The blue outlines are the spots your model found. You can fix or delete outlines you disagree with.
3. Step through a few pictures. **Where is your model right? Where does it get confused?**

![Smart Labeler: the model's outlines on a test picture](images/11_smart_labeler.png)

> **Checkpoint:** you trained a real AI model on Expanse, then checked its scores and its outlines.

**What next?** Write down your four scores, then try to beat them: train for more **epochs**, pick a bigger **model**, or change the **confidence threshold**. Change **one setting at a time**, so you know what made the difference. See [Try it later](#try-it-later) for how.

---

## Fallback: run inference with a ready-trained model

Use this if your training job won't finish in time, for example because the GPU queue is busy or the session is ending. This workflow skips training: a **Pretrained Model** block hands Model Inference a model that was already trained on the same apple-leaf pictures, saved at `/demo/workflow/weights/best.pt`. Everything else is set up the same way as in the main steps.

**Time:** about 10 to 15 minutes after you click **Verify & launch**: inference about 10 minutes, plus up to 5 minutes for everything else.

### F1: Create the template and add the blocks

1. Go back to the Workflow Templates page and click **Create New Template** (as in Step 2).
2. Drag these **four** blocks onto the canvas: **Pretrained Model**, **Image Directory**, **Model Inference** and **Smart Labeler**.
3. Connect them:

| From this block | Output | To this block | Input |
|---|---|---|---|
| Pretrained Model | model | Model Inference | model |
| Image Directory | images | Model Inference | images |
| Image Directory | images | Smart Labeler | images |
| Model Inference | annotations | Smart Labeler | resume_annotations |

4. Save the template as in Step 4, with a name such as *Apple leaf - inference (expanse-tapis-static)* and allocation account **`uot260`**.

![The fallback workflow: Pretrained Model and Image Directory feed Model Inference, which feeds Smart Labeler](images/13_fallback_workflow.png)

> **Checkpoint:** your canvas should show **4 blocks** and **4 connections**. There is no Model Training or Visualization block in this workflow.

### F2: Point Pretrained Model at the ready-trained weights

1. Click the gear icon on the **Pretrained Model** block.
2. For the system, pick **`expanse-tapis-static`**.
3. For the path, enter `/demo/workflow/weights/best.pt`, or click **Browse** to find it.
4. Click **Save Configuration**.

![Pretrained Model: the system and the path to best.pt](images/13_fallback_pretrained_model.png)

### F3: Set up the other blocks and run

1. **Image Directory:** point it at the test pictures, `/demo/workflow/dataset/apple_leaves/test/images`, as in Step 8.1.
2. **Model Inference:** use the same settings as Step 8.2 (YOLO, Segmentation, confidence 0.25, image size 640, cuda). You won't see the green **Matches the connected Model Training step** banner, because there is no training step here. Set its server settings (the purple chip) as in Step 7.3, with **your own name** in the job working directory, spelled exactly as in Step 1.
3. Click **Save New Version** (Step 9), then run it as in Step 10.
4. When Model Inference shows **COMPLETED**, open **Smart Labeler** and look at the outlines, as in Step 11.3.

> **Checkpoint:** you ran a trained AI model on Expanse and checked its outlines. The training scores (Step 11.2) come from your own full run, so look at those when it finishes.

---

## Try it later

These are optional experiments for after the workshop session. They are **not** part of the steps above. Each one changes your saved template, so try them once your first run has finished.

### Try it later: change one setting and compare

Change **one** setting, click **Save Configuration** and **Save New Version** (Step 9), run the workflow again (Step 10), and compare with your first run.

| Change | Where | What to look for |
|---|---|---|
| **Epochs:** 20 → 40 | Model Training, Hyperparameters tab (Step 7.2) | Scores often go up, but training takes longer. If the orange validation curve stops going down, more epochs won't help. |
| **Model size:** Nano → Small (for example YOLO11 Small Seg) | Model Training, Model & data tab (Step 7.1) | A bigger model can score higher but trains more slowly and needs more GPU memory. |
| **Initial learning rate (lr0):** 0.01 → 0.001 (or 0.02) | Model Training, Hyperparameters tab (Step 7.2) | A smaller learning rate makes smaller, more careful steps: the curves go down more smoothly but more slowly, so it may need more epochs. Too large a rate can make the curves jump up and down. |
| **Image size:** 640 → 960 | Model Training, Hyperparameters tab (Step 7.2), **and** Model Inference (Step 8.2) | Bigger pictures keep more detail, which can help with small spots, but training is slower and uses more GPU memory. Set the same size in both blocks. If you get an "out of memory" error, lower **Batch size** to 8. |
| **Confidence threshold:** 0.25 → 0.5 (or 0.1) | Model Inference (Step 8.2) | Doesn't change the scores. In Smart Labeler you'll see fewer outlines at 0.5 and more at 0.1, including more wrong ones. |

### Try it later: use your own pictures

The model in this guide learns from a prepared set of apple-leaf pictures, not from your own photos. There are two ways to bring in your own:

- **Test the model on your own pictures.** Put your photos in a folder under your work dir on Expanse, point **Image Directory #2** at that folder (Step 8.1), and run again. This works best for pictures like the training set, close-ups of leaves with disease spots. A model trained only on apple leaves won't reliably find diseases on other crops.
- **Train on your own crop**, for example photos of leaves from your own farm. You need the pictures **and** outlines drawn around each spot, which you can make in [Smart Labeler](../smart-labeler/02-smart-labeler.md). The trainer expects them in the YOLO layout shown in the **Dataset the trainer expects** box on the Model & data tab (a `data.yaml` file, with `images/` and `labels/` folders). Point **Image Directory #1** at that folder (Step 6).

Not sure how to get your pictures onto Expanse, or how to turn your labels into that layout? Ask us (see [Getting help](#getting-help)).

### Try it later: use a different YOLO checkpoint

A **checkpoint** is a file of model weights to start training from, such as `yolo11n-seg.pt`. Besides the models in the **Model** dropdown, you can use any YOLO segmentation checkpoint published by Ultralytics.

1. **Find a checkpoint name.** Open the Ultralytics segmentation page, <https://docs.ultralytics.com/tasks/segment>. The **Train** example shows a checkpoint name, for example `yolo26n-seg.pt`. Segmentation checkpoints end in `-seg.pt`.
2. **Open the training settings.** Click the gear icon on the **Model Training** block and stay on the **Model & data** tab.
3. **Choose "Other".** Open the **Model** dropdown and pick **Other checkpoint / my own weights…** at the bottom of the list.

   ![Pick "Other checkpoint / my own weights…" in the Model dropdown](images/12_other_checkpoint_dropdown.png)

4. **Enter the checkpoint.** A new box, **Checkpoint name or path**, appears under the dropdown. Type the name you found, for example `yolo26n-seg.pt`.

   ![Type the checkpoint name in "Checkpoint name or path"](images/12_other_checkpoint_path.png)

5. Click **Save Configuration**, then **Save New Version** (Step 9), then run the workflow again (Step 10).
6. Compare the new **Visualization** scores (Step 11.2) with your first run.

> **If the download fails or is slow:** when you type only a name, the job downloads the weights from the internet when it starts. Expanse compute nodes may not have internet access, and a big download can be slow, so the job may fail at the start of training. If that happens, enter this path in **Checkpoint name or path** instead. It points to weights that are already saved on Expanse:
>
> `/demo/workflow/weights/yolo11n-seg.pt`

---

## Troubleshooting

| Problem | How to fix it |
|---|---|
| My changes didn't show up in the run | Click **Save New Version** before you click Run Workflow. |
| **Out of memory** error | Lower **Batch size** in Model Training (Step 7.2), for example to 8. |
| **No such file or directory** | Check the path for typos, and make sure you replaced **brijesh** with your own name, spelled the same way, in all four places (Steps 1, 7.3 for both blocks, and 10). |
| The job is rejected because of the account | Check that the allocation and charge account are exactly `uot260` (Steps 4 and 10), and that the reservation code is exactly `hworkshop` (Step 10). |
| The folder browser says your session has expired | Log out, log back in at **icicleai.tapis.io**, and try again. |
| Too many or too few outlines | Change the **Confidence threshold** in Model Inference (Step 8.2). |
| Training fails at the start while downloading the model | The compute node may not reach the internet. In Model Training, pick **Other checkpoint / my own weights…** and enter `/demo/workflow/weights/yolo11n-seg.pt` (see [Try it later](#try-it-later-use-a-different-yolo-checkpoint)). |
| Training is still waiting or running when the session ends | Use the [fallback workflow](#fallback-run-inference-with-a-ready-trained-model) to see results now, and check your own run later. |
| A step says **FAILED** | Click it and read the logs, then ask a mentor, or after the session see [Getting help](#getting-help). |

## Getting help

**During the session:** stuck for more than 5 minutes? Raise your hand and a mentor will come help.

**After the session**, when you're experimenting on your own (for example with [Try it later](#try-it-later)):

- **Live help on Zoom:** join the [workshop help meeting](https://osu.zoom.us/j/92702297448?pwd=aeHnrJhxkw4urjEElD4gkAaEQgknq7.1). The link stays active, so you can drop in and get help on the spot.
- **Email:** write to [brundayogananda.1@osu.edu](mailto:brundayogananda.1@osu.edu?cc=subramoni.1@osu.edu), with a copy (cc) to subramoni.1@osu.edu. Say which step you were on, and include a screenshot or the error message from the logs.

Good luck, and have fun!
