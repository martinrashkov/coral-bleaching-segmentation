# Coral Bleaching Segmentation

Deep learning based pixel level detection of coral bleaching in underwater reef imagery, with a focus on balancing early detection, spatial accuracy, and responsible decision making.

![Coral overlay example 1](/final%20models/images/09_overlay_example_1.png)
![Coral overlay example 2](/final%20models/images/11_overlay_example_3.png)

## Overview

This project develops and evaluates a semantic segmentation pipeline for detecting coral bleaching in underwater images. The work compares three deep learning architectures, U Net, DeepLabV3, and SegFormer, using the same coral reef dataset and a consistent training and evaluation setup.

The project is motivated by the need for faster and more scalable coral reef monitoring. Manual analysis of benthic imagery is time consuming, while automated segmentation can identify potentially bleached regions at pixel level and support conservation monitoring.

A central research question is how evaluation metric choice and model uncertainty communication influence conservation decisions when false negatives can have serious ecological consequences.

## Contributors

- Martin Rashkov
- Petar Goranov
- Matei Laslau
- Vansh Dattwani
- Nishant Daswani
- Nikol Zaharieva

## Research Objective

The primary objective is to develop and evaluate a deep learning pipeline for pixel level coral bleaching detection that balances high recall for ecological monitoring with the potential financial consequences of false positive bleaching detections.

The project therefore evaluates not only model performance, but also the trade off between different types of errors.

The main evaluation criteria are:

1. Bleached coral Intersection over Union
2. Bleached coral Recall
3. Macro mean Intersection over Union
4. Model uncertainty and confidence
5. Qualitative inspection of segmentation results

The project treats metric selection as part of the decision making process rather than as a purely technical choice.

## Dataset

The project uses a coral bleaching dataset containing 658 original image mask pairs.

The original data was divided into:

1. 593 training image mask pairs
2. 65 validation image mask pairs

The training data was augmented to produce 1186 training image mask pairs.

The dataset contains healthy coral, bleached coral, and non coral regions. A major challenge is class imbalance because bleached coral occupies substantially fewer pixels than healthy coral and background regions.

The underwater imagery also contains challenges such as:

1. Variable illumination
2. Colour distortion
3. Image noise
4. Complex reef textures
5. Similar visual patterns between bright sand or reflective surfaces and bleached coral

The dataset and assignment were provided in the context of the Reef Support coral reef conservation challenge.

## Preprocessing

The preprocessing pipeline was designed specifically for underwater imagery.

The images are resized to 512 by 512 pixels and processed using the following sequence:

1. RGB to YCbCr conversion
2. Homomorphic filtering for non uniform illumination
3. Wavelet denoising
4. Anisotropic diffusion for edge preservation
5. Intensity adjustment
6. YCbCr to RGB reconstruction
7. Contrast stretching
8. Colour correction

Data augmentation was then applied to the training set.

The augmentation strategy includes:

1. Random horizontal flipping with probability 0.5
2. Random vertical flipping with probability 0.2
3. Colour jitter applied to the images

Colour jitter changes brightness, contrast, saturation, and hue within controlled ranges.

Random rotation was deliberately excluded because it can increase the class imbalance in the dataset.

## Models

Three semantic segmentation architectures were evaluated.

### U Net

U Net is used as the main high recall baseline. It uses a symmetric encoder decoder architecture with skip connections and a pretrained EfficientNet B0 encoder.

Its main strengths are strong performance with limited training data, efficient training, and good recovery of fine boundaries.

### DeepLabV3

DeepLabV3 uses a CNN backbone with Atrous Spatial Pyramid Pooling and image level context.

It was selected as a mature multi scale segmentation architecture capable of handling variations in texture, lighting, and object size.

### SegFormer

SegFormer uses a Transformer based MiT B2 encoder with a lightweight segmentation head.

It was included to investigate whether a modern architecture with global attention and long range context could improve coral bleaching segmentation compared with CNN based approaches.

The experiments also demonstrate an important limitation of Transformer based models in this setting. SegFormer underperformed the CNN based approaches, which is consistent with the challenge of training data hungry architectures on a relatively small dataset.

## Training

All three models were trained using the same preprocessed and augmented training set and evaluated on the same unseen validation set.

Transfer learning was used because annotated marine imagery is limited and expensive to obtain. The models use encoders pretrained on large datasets and are fine tuned on the coral bleaching data.

The project also applies a 10 to 1 penalty for false negatives in the SegFormer and DeepLabV3 models. This reflects the assumption that missing real bleaching can have more serious ecological consequences than generating a false alarm.

## Evaluation

The main evaluation metrics are:

1. Intersection over Union, which measures spatial overlap between predicted and ground truth regions
2. Recall, which measures how many actual bleached pixels are detected
3. Macro mean Intersection over Union, which provides a more balanced view across classes

Recall is particularly important because a false negative can correspond to an undetected bleaching event.

IoU is also important because excessive false positives can result in inaccurate spatial estimates and potentially unnecessary conservation interventions.

Qualitative evaluation was performed by visually inspecting predicted segmentation masks and identifying common failure modes.

## Results

The final validation results reported in the project report are:

1. U Net has a Bleached IoU of 0.5941, Bleached Recall of 0.8180, and Macro mIoU of 0.683.
2. DeepLabV3 has a Bleached IoU of 0.6608, Bleached Recall of 0.7724, and Macro mIoU of 0.850.
3. SegFormer has a Bleached IoU of 0.4970, Bleached Recall of 0.7595, and Macro mIoU of 0.515.

DeepLabV3 achieved the highest Bleached IoU and Macro mIoU, indicating the strongest overall spatial accuracy.

U Net achieved the highest Bleached Recall, making it the most sensitive model for detecting potential bleaching.

SegFormer underperformed the two CNN based architectures in this setting. This is likely due to the limited size of the available training dataset and the higher data requirements of Transformer based architectures.

## Uncertainty and Explainability

The models produce per pixel bleaching probabilities that can be used to communicate prediction confidence.

An uncertainty region is defined using a bleaching probability between 0.3 and 0.7. Pixels within this range can be flagged for human verification.

The proposed decision framework separates predictions into three categories:

1. High confidence bleaching for targeted conservation action
2. Uncertain regions for human review
3. High confidence healthy regions for normal monitoring

The repository also includes visual outputs such as predicted segmentation masks, bleached only masks, probability heatmaps, and uncertainty masks.

This approach is intended to support human oversight rather than treating model predictions as fully autonomous decisions.

## Key Findings

The project highlights several important findings.

1. U Net provides the highest recall and is well suited to sensitive first pass screening.
2. DeepLabV3 provides the strongest spatial accuracy according to the reported IoU results.
3. SegFormer did not outperform the CNN based models on the available dataset.
4. Preprocessing and augmentation are important when working with a limited coral reef dataset.
5. Optimising for recall increases sensitivity to bleaching but can also increase false positives.
6. Optimising for spatial accuracy can reduce false alarms but may increase the risk of missing subtle bleaching.
7. Evaluation metric choice therefore has direct ecological and economic implications.

The main conclusion is that there is not necessarily one universally best model. The appropriate model depends on the intended decision context and the relative cost of false positives and false negatives.


## Notebooks

### `augmentation.ipynb`

Contains experiments related to data augmentation.

### `baseline_preprocessing_comparison.ipynb`

Compares the baseline model under different data preparation configurations.

### `dataloader_example_masks.ipynb`

Contains examples for loading and working with the image and mask data.

### `preprocessing.ipynb`

Contains the underwater image preprocessing pipeline.

### `notebooks/final_models/unet_baseline.ipynb`

Contains the U Net baseline training and evaluation.

### `notebooks/final_models/deeplabv3_segmentation.ipynb`

Contains the DeepLabV3 segmentation experiments.

### `notebooks/final_models/segformer_segmentation.ipynb`

Contains the SegFormer segmentation experiments, including the uncertainty and evaluation analysis.

## Limitations

The project has several important limitations.

1. The dataset contains only 658 original image mask pairs, which limits generalisation to different reef environments.
2. Image quality and annotation variability can introduce noise and bias.
3. Class imbalance makes bleaching detection more difficult and can affect metric interpretation.
4. The financial impact analysis is based on secondary literature rather than direct economic modelling.
5. A comprehensive hyperparameter search was outside the scope of the project.
6. The models have not been validated through field deployment.

These limitations mean that the results should be interpreted as an evaluation of the proposed approach rather than evidence of production readiness.

## Future Work

Potential future improvements include:

1. Collecting larger and more diverse coral bleaching datasets
2. Improving annotation coverage through citizen science
3. Exploring additional transfer learning strategies
4. Evaluating the models on reefs and imaging conditions not represented in the current dataset
5. Integrating socio economic modelling directly into the evaluation framework
6. Co designing the final decision support system with local fishery managers and affected communities
7. Further investigating uncertainty calibration and human review workflows

## Responsible AI Considerations

Coral bleaching detection has consequences beyond model accuracy.

A high recall model can reduce the risk of missing bleaching but may produce more false positives. False positives can contribute to unnecessary interventions and potential economic impacts for communities dependent on fisheries.

A model with stronger spatial precision can reduce false alarms but may miss subtle bleaching events.

The project therefore treats model selection, metric selection, and uncertainty communication as responsible AI decisions. The objective is to make these trade offs explicit so that stakeholders can choose an approach appropriate to their risk tolerance.

## Acknowledgments

This project was developed as part of the AI for Coral Reefs Challenge in collaboration with Reef Support and FruitPunch AI.

## License
 
This project's code is licensed under the [MIT License](LICENSE).
 
Note this covers the code only. The underlying dataset has its own data terms, independent of the license on this repository.