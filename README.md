# FruitLab
**Comparative computer vision research for fruit recognition and freshness classification**

FruitLab is an academic AI project that examines how handcrafted visual features and transfer learning perform when identifying eight fruit types and their fresh or spoiled condition from photographs. The project turns a controlled 16-class experiment into a local web application that makes the predictions, benchmark results and model behavior accessible through a browser.

## My contribution

I led the four-member project team, coordinating the research workflow and final project delivery. Our shared work included image preparation, model training and evaluation, interpretation of results, and development of the FruitLab web application.

## Research design

![Comparative research workflow](workflow.svg)

All three models were evaluated on the same stratified split of 3,200 images (200 per class): 2,240 training, 480 validation and 480 test images. Model configurations and checkpoints were selected using validation macro-F1 in the reported experiment. Exact-file duplicate checks used MD5; near-duplicate image analysis was not completed.

| Approach | Input representation | Configuration |
| --- | --- | --- |
| Support Vector Machine | 64 × 64 image; 1,796 HOG + HSV features, training-fitted scaling | RBF kernel, C = 5 |
| Random Forest | Same 1,796 HOG + HSV features | 200 trees, minimum 2 samples per leaf |
| MobileNetV2 | 224 × 224 image; learned convolutional features | ImageNet transfer learning, classifier training followed by fine-tuning |

Letterbox preprocessing preserves image aspect ratio. The color histogram is restricted to the valid image area rather than padding; MobileNetV2 uses ImageNet normalization and training-only horizontal flips. Both the fruit type and condition are encoded in a single joint class, allowing the same prediction to be evaluated against either component separately.

## Experimental findings

The following outcomes are reported for the shared 480-image test set, where a correct joint prediction requires both the fruit type and condition to match.

| Model | Joint accuracy | Macro-F1 |
| --- | ---: | ---: |
| SVM | 76.88% | 0.7696 |
| Random Forest | 85.83% | 0.8579 |
| MobileNetV2 | **97.92%** | **0.9792** |

Random Forest outperformed SVM with the same handcrafted representation. MobileNetV2 produced the strongest results in the tested configurations. Its larger image input and ImageNet initialization mean that the comparison measures the complete experimental pipelines, rather than isolating the effect of an algorithm alone. Confusion matrices, per-class results and separate fruit-type/condition accuracy helped distinguish the sources of classification errors.

The test set had been consulted in earlier development; a new independent evaluation and near-duplicate audit are needed before drawing broader conclusions. A later single-image smoke test loaded all three saved checkpoints and reproduced their historical predicted labels on a hash-verified Test image; this verifies the inference workflow, not a new evaluation of the full 480-image set. The model is a single-image classification prototype, not a food-safety assessment or a detector of multiple fruits.

## Application design

The local FruitLab application connects a browser interface to a Python backend through an API. It distinguishes single-image inference using saved models from stored benchmark results and separate training runs. Users can inspect predicted fruit and condition, ranked class scores, model comparisons, confusion matrices and dataset statistics. This gives the experiment a practical interface for exploring and comparing different AI approaches without editing source code.

## Technology

| Area | Technologies |
| --- | --- |
| Languages | Python, JavaScript, HTML, CSS |
| Machine learning | scikit-learn, SVM, Random Forest, HOG, HSV |
| Deep learning | PyTorch, MobileNetV2, transfer learning |
| Evaluation | Stratified data splits, macro-F1, accuracy, confusion matrices |
| Application | Python backend, browser-based interface, API |
| Dataset | [Fresh and Rotten Fruits (Mendeley Data)](https://doi.org/10.17632/bdd69gyhv8.1) |

## Project demonstration

FruitLab was developed and demonstrated as a local academic prototype (Nong Lam University, 2026).

**Single-image prediction** (MobileNetV2): a screenshot from the project's final report.

![FruitLab classification interface](prediction.png)

**Model comparison**: saved results from the reported 480-image test experiment. The timing entries in the original interface have different measurement scopes and are not a directly comparable speed benchmark.

![FruitLab evaluation interface](comparison.png)

