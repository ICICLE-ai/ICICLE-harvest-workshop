# ICICLE Harvest Workshop: Hands-on Guides

Step-by-step guides for the hands-on sessions. Each guide has its own folder, with its screenshots in `images/`.

| # | Session | Guide | Slides |
|---|---|---|---|
| 0 | Account setup: sign in to ICICLE-Tapis with Google | [account-setup/00-account-setup.md](account-setup/00-account-setup.md) | – |
| 1 | No-Code Image Lab (OpenCV pre-processing) | [image-lab/01-no-code-image-lab.md](image-lab/01-no-code-image-lab.md) | [01-no-code-image-lab.pptx](image-lab/01-no-code-image-lab.pptx) |
| 2 | Smart Labeling Service for Object Detection | [smart-labeler/02-smart-labeler.md](smart-labeler/02-smart-labeler.md) | [02-smart-labeler.pptx](smart-labeler/02-smart-labeler.pptx) |
| 3 | ProtoRCD: Human-in-the-Loop Detection | [protorcd/03-protorcd.md](protorcd/03-protorcd.md) | [03-protorcd.pptx](protorcd/03-protorcd.pptx) |
| 4 | Train an AI model on Expanse with the No-Code Workflow Studio | [workflow-studio/04-workflow-studio-expanse.md](workflow-studio/04-workflow-studio-expanse.md) | [04-workflow-studio-expanse.pptx](workflow-studio/04-workflow-studio-expanse.pptx) |

**Slides:** each session has its own deck next to its guide. The slides follow the guide step by step: each slide title matches a heading in the guide, the text and tables are copied from it, and the footer names the guide file.

## Getting help

**During a session:** raise your hand and a mentor will come to help.

**After the sessions:** you're welcome to keep experimenting on your own. If you get stuck:

- **Live help on Zoom:** join the [workshop help meeting](https://osu.zoom.us/j/92702297448?pwd=aeHnrJhxkw4urjEElD4gkAaEQgknq7.1). The link stays active, so you can drop in and get help on the spot.
- **Email:** write to [brundayogananda.1@osu.edu](mailto:brundayogananda.1@osu.edu?cc=subramoni.1@osu.edu), with a copy (cc) to subramoni.1@osu.edu. Say which guide and step you were on, and include a screenshot or the error message from the logs.

## Glossary

| Term | What it means |
|---|---|
| **Tapis** | The system that sends your work to supercomputers such as Expanse and tracks it. |
| **Expanse** | The San Diego Supercomputer Center's (SDSC) supercomputer, where the workshop jobs run. |
| **HPC** | High-performance computing: large shared computers (supercomputers) for heavy jobs. |
| **SLURM account / allocation** | The project account that pays for computer time on a supercomputer. |
| **GPU** | Graphics processing unit: a chip that does lots of math at once, which makes AI training much faster. In the settings it's called `cuda`. |
| **SAM3** | Segment Anything Model 3, an AI model that finds and outlines objects from a click, an example or a word. |
| **SAHI** | Slicing Aided Hyper Inference: cuts a large image into overlapping tiles so small objects are easier to find. |
| **YOLO** | "You Only Look Once": a family of fast AI models from Ultralytics that find objects (detection) or trace their outlines (segmentation) in one pass over an image. |
| **Epoch** | One full pass through all the training pictures. Training for 20 epochs means the model studies every picture 20 times. |
| **Hyperparameter** | A setting you choose before training that controls how the model learns, such as epochs, batch size or learning rate. The model doesn't learn it from the pictures. |
| **Proposal** | A candidate box the AI thinks *might* contain an object. Proposals still need a label. |
| **Objectness** | A score for how likely a proposal is to be a real object rather than background. |
| **Embedding** | A list of numbers that describes what an image patch looks like, so similar-looking objects get similar numbers. |
| **Class support** | The embedding for one class (for example "rust spot"), built from the examples you labeled. |
| **IoU** | Intersection over Union: how much two boxes overlap, from 0 (not at all) to 1 (exactly). |
| **NMS** | Non-maximum suppression: when boxes overlap a lot (high IoU), keeps the best one and drops the rest. |
| **mAP** | Mean average precision: one accuracy score for a detection model. Higher is better. |
| **COCO JSON** | A standard file format for image labels, read by most AI training tools. |
| **Triage** | In ProtoRCD, the service that decides which proposals it can label on its own and which need a person. |
| **RCD (Resolve, Clear, Defer)** | The three things the ProtoRCD triage does with a proposal: label it on its own (resolve), discard it as background (clear), or hand it to a person (defer). |
| **Calibration batch** | A random set of proposals you label first, so the triage learns how confident it must be. |
| **Ground truth** | Labels checked by a person and trusted as correct. |

**Before you start:** sign in to the ICICLE services board with your Google account by following [account-setup/00-account-setup.md](account-setup/00-account-setup.md). The links to every service are in its left sidebar.
