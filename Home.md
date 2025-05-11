Welcome to the Qupath-Ki67-Analysis wiki!

This wiki documents the implementation and results that led to the development of the Ki-67 extension.

See [HERE] for report.

Navigate the wiki pages for a detailed breakdown.

# Enhancing Immunohistochemistry Testing Using Digital Pathology and AI

### Steven Wen, Matthew Litwiller, Dr. Pierre-Olivier Fiset, Dr. Ajay Rajaram, Alfred Cuellar, André Lametti

# Abstract

This project aims to enhance the quality of immunohistochemistry (IHC) testing through the integration of digital pathology and artificial intelligence (AI) tools. We employed Whole Slide Imaging (WSI) to digitize pathology slides and use AI for precise cell detection and analysis. InstanSeg was leveraged within the QuPath tool for cell detection, while YOLOv11 was utilized for detection of germinal center (GC) regions within Ki-67 IHC slides. QuPath was used for cell classification to extract quantitative cell nuclei optical density data for two hospital datasets. The study involved scanning a large number of Ki-67-stained archival slides to ensure robust model performance.

The primary goal for this study was to improve reproducibility and reliability of IHC assessments for Ki-67 control tissue, where the accurate assessment is essential for grading and prognostication.


# Abbreviations


| Abbreviation | Definition                          |
|--------------|--------------------------------------|
| AI           | Artificial Intelligence              |
| COCO         | Common Objects in Context            |
| DAB          | Diaminobenzidine                     |
| DZ           | Dark Zone                            |
| GC           | Germinal Center                      |
| GLEN         | Glen Hospital                        |
| H&E          | Hematoxylin and Eosin                |
| IHC          | Immunohistochemistry                 |
| JGH          | Jewish General Hospital              |
| LZ           | Light Zone                           |
| YOLO         | You Only Look Once                   |
| WSI          | Whole Slide Image / Whole Slide Imaging |

