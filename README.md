# MuseEdit Dataset

## Project Profile

This repository is used for presenting the **MuseEdit** dataset.  
MuseEdit is a multi-task ancient painting editing dataset designed for instruction-guided image editing, region-aware editing, and controllable diffusion-based ancient painting manipulation.

In the current repository, we provide selected visual examples from the MuseEdit dataset. More data samples, annotations, evaluation files, and code will be released at an appropriate time.

## MuseEdit

Instruction-guided editing for ancient paintings is a challenging task in computer vision and generative artificial intelligence. Compared with natural images, ancient paintings usually contain sparse layouts, delicate brush strokes, subtle ink textures, complex spatial composition, and strong artistic style constraints. Existing image editing models often suffer from inaccurate edit-region localization, excessive background changes, structure distortion, and inconsistent visual style when applied to ancient painting editing.

To support research on this problem, we construct **MuseEdit**, a multi-task ancient painting editing dataset. The dataset focuses on natural language instruction-driven editing and covers multiple editing scenarios, including object removal, object replacement, object addition, color alteration, background modification, and tone/style transformation.

Unlike general image editing datasets, MuseEdit emphasizes three key properties:

1. **Ancient painting structure preservation**  
   The original composition, spatial layout, blank areas, ink texture, and brushwork should be preserved as much as possible after editing.

2. **Instruction-guided multi-task editing**  
   Each sample is associated with a natural language instruction, enabling the evaluation of instruction-following ability across different editing tasks.

3. **Region-aware editing supervision**  
   The dataset provides edit-region information such as masks, bounding boxes, and auxiliary metadata, supporting research on region-aware editing and controllable diffusion models.

## Task Types

MuseEdit currently supports the following editing tasks:

| Task Type | Description |
|----------|-------------|
| subject-add | Add a new object or subject into an ancient painting |
| subject-remove | Remove a specified object or region from the painting |
| subject-replace | Replace an existing object with another object |
| color-alter | Modify the color of a specified object or region |
| background-change | Adjust or modify the background region |
| tone-transfer | Change the global tone or visual atmosphere |

## Dataset Content

Each data sample may contain the following components:

- Original ancient painting image
- Editing instruction
- Edited target image
- Edit-region mask
- Bounding box annotation
- Soft mask or auxiliary region prior
- Task type label
- Metadata for image ID, target object, and editing category

The annotations are designed to support both supervised region prediction and diffusion-based image editing evaluation.

## Example Results

The `images/` folder contains selected visual examples from the MuseEdit dataset and related editing results.

These examples illustrate different types of ancient painting editing tasks, including removal, replacement, and color alteration. They are provided for visualization and presentation purposes.

## Research Purpose

MuseEdit is intended to facilitate research on:

- Ancient painting image editing
- Instruction-guided image manipulation
- Region-aware diffusion editing
- Multi-task controllable image editing
- Cultural heritage image generation and restoration
- Evaluation of generative models on artistic image editing tasks

## Code

We will upload the training code, testing code, full dataset, and evaluation scripts at an appropriate time.
