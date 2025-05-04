Qupath KI-67 Analysis Wiki

See [HERE] for report. 


# 4. IMPLEMENTATION

## Trained Models

Three YOLOv11 models are trained for this project: one for detecting tonsil and appendix tissue, one for detecting GC and mantle regions, one for detecting LZ and DZ regions. Three separate models were trained as YOLO struggles with detecting objects of vastly different sizes, and in cases where there is a high degree of overlap. The multi-scale predictions problem was made evident by the difference in sizes between, for example, a GC and a tonsil tissue. As another example, the high degree of overlap was observed between GC and LZ as the entirety of the LZ area lies within the area of the GC. Thus, in order to continue using YOLO for optimal results, three models would need to be trained to detect all tissue regions of interest. 
We began by using QuPath to manually annotate all regions (tonsil, appendix, GC, LZ, DZ, and mantle) by assigning the appropriate classes. An example can be found in Figure 2. One important note is that YOLO does not allow for donut-shaped annotations or any annotation with holes. As such, any mantle annotation that would resemble a donut should instead be shaped like a horseshoe, so that it remains a closed polygon. Figure 3 illustrates this point. 
Following this, the annotations were validated by Dr. Ajay Rajaram, to ensure the accuracy and reliability of the data. For the tonsil and appendix dataset, a Groovy script was used to export the whole slide as one large tile. For GC regions (GC, LZ, DZ, mantle), another Groovy script was used to export the annotations as labeled tiles. This is necessary as the slides are very large files, and preserving this information with minimal downsampling is important for accurate segmentation of microscopic regions. This script processes the image by dividing it into smaller patches and filtering the patches based on tissue content to exclude areas with smaller tissue. The final step is labeling the patches according to the annotations shown in Figure 4 using only GC for simplification.

![image4](https://github.com/user-attachments/assets/66471f0e-fa0f-43f0-a3e9-f869edd75c85)

Figure 2: Annotated Regions with Assigned Classes

![image2](https://github.com/user-attachments/assets/afe399e8-adab-48ed-ba9e-5394d6589089)

Figure 3: Mantle Horseshoe Annotation for YOLO Format

![image7](https://github.com/user-attachments/assets/539e5609-965c-4997-ac52-70ad325becaa)

Figure 4: GC Annotation Mask Example


Once we obtain the binary mask images. The next step is to transform the image into You Only Look Once (YOLO) format, since we will be training a YOLO model for this prediction. One intermediate step is required for this: transforming to Common Objects in Context (COCO) format. COCO format is a standardized way to represent object detection data, including information about image segmentation, bounding boxes, and classification. The conversion pipeline is summarized in Figure 5.

Figure 5: Binary Mask Image To YOLO Format

The last step before training is varying the data to simulate different lighting conditions and staining procedures that may be present on WSI scans. This is accomplished using color jittering, as it allows us to randomly adjust the brightness, contrast, and saturation of the images, which mimics how a stain might appear darker, lighter, or with different color casts. 
Then we utilized YOLOv11, the object detection model. We have used a pre-trained YOLO model “YOLOv11n-seg”, a specialized version of YOLOv11. It offers segmentation additional to the object detection which is a better match to our project.
After training all three YOLO models, we can begin the process of performing predictions. The first step is to export the WSI to JPG format, which is necessary because YOLO models typically work with standard image formats like JPG. This will be performed on QuPath with a groovy script and will require that the image be downsampled by a power of 2. Once the JPG is obtained, we can perform predictions for the tonsil & appendix model. For The GC region models, where it is important to detect small objects within the slide, we apply the trained YOLO models using the Patch-Based Inference (PBI) technique. PBI divides the image into smaller, overlapping patches, enabling the model to detect small objects with higher precision. The output of the PBI algorithm is manually parsed into GEOJSON format - compatible within QuPath.
Post-Processing in Qupath

After exporting the GEOJSON file, it can be imported into QuPath by dragging and dropping individual files or using a Groovy script for one or multiple files. The annotations will be superimposed on the WSI to visualize the annotated germinal centers and should look similar to the annotation process used for training the model. This step enables a detailed examination of the annotations. There will be a significant amount of overlap from the detected regions, and potentially some low confidence values. It's important to clean up these detections and perform other small tasks with the Groovy scripts. The purpose of the tonsil and appendix model is to remove all detections made outside of tonsil and appendix regions. Thus, no GC, LZ, DZ, or mantle region will remain outside of the detected tonsil or appendix regions to help save on computations. 
NordiQC determined the following Ki-67 test for LZ, DZ and mantle: "Virtually all B-cells in the dark zones of the germinal centres must show a moderate to strong nuclear staining reaction, while an at least weak to moderate staining reaction must be seen in most B-cells in the light zones. No staining reaction must be seen in the vast majority of mantle zone B-cells". While both the LZ and DZ reside within the GC, no test is conducted across the whole of the GC. However, the detection of this region is more accurate than the detection of the smaller regions within it. As such, it is retained for post-processing to ensure that all LZ and DZ must be within a GC, and to establish some redundancy within the workflow by ensuring no mantle region overlaps with a GC region. 

## Cell Segmentation

Before running InstanSeg for cell segmentation, it is important to standardize the staining vector so all optical densities computed with InstanSeg will produce comparable data. This can also be performed with a Groovy script, which uses a preset value that was found experimentally. The process involved gathering a representative rectangular region of a slide (with a GC, a mantle region, and a section with only glass) and running the Groovy script to automatically estimate stain vectors. Then, the DAB stain (stain 2) was overridden with the vector from a small rectangle taken from a slide stained with only DAB staining using QuPath's "Set stain vector from ROI" functionality. The rectangle in question was set inside of one single nuclei with strong staining.

The next step is quantifying cell nuclei data within the detected regions, in particular LZ, DZ and mantle. Cell segmentation with InstanSeg is applied with a Groovy script or directly from the QuPath InstanSeg extension interface. This will accurately detect and segment all cell nuclei within the desired regions of the WSI in QuPath. It can also be configured to use a computer's GPU (instead of CPU) to speed up computations. 
For this task, we use a pre-trained InstanSeg model (brightfield nuclei) that was specifically trained for detecting nuclei in brightfield microscopy. 
The detected cell nuclei store a variety of information, most notably the diaminobenzidine (DAB) reading for the nuclei under the "DAB: Mean" field. By the DAB Mean - mean optical density of the staining - we can determine if the cell is positive or negative by using a single threshold. A higher mean DAB optical density value generally indicates stronger expression of the target protein in the tissue, as represented by more intense brown staining. It's important to note that the slide staining vectors are normalized based on the established stain vector, ensuring consistent comparisons across different samples.

## Dilution Curves

A dilution curve was produced to find a clear relationship between stain concentration and DAB intensity. From here, the limit of linearity was computed to use as the threshold DAB value for determining cell positivity. Both hospitals produced multiple dilution series. The laboratories of both hospitals made sure to include tissues that were taken from the same tonsils and appendices whenever possible within the same run. After collecting all slides and converting to WSI format, YOLO predictions were used to identify LZ, DZ, and mantle. Manual refinements were made to ensure consistency between slides, and InstanSeg was run to produce all cell nuclei data used for these curves.
Python code was reused from online sources for tasks like converting to YOLO format. Groovy scripts were also adapted from online sources for tasks like exporting tiles and running InstanSeg to suit the specific needs of this project.
Cell Data

For slides not part of the dilution series with a full DAB staining, data will be gathered across both staining practices and contrasted. Unlike the dilution curve data, which is refined with manual annotations, data here is obtained in an automated manner with no manual intervention throughout the pipeline. The specific goals of this portion of the experiment are to visualize quantifiable DAB staining data for LZ, DZ and mantle, and to set acceptable thresholds for flagging incorrectly stained slides. 


# Results

The YOLO library used to train our custom models allows us to assess the quality of the trained models with a variety of metrics. The version of YOLO selected for this project performs segmentation in addition to object detection. One interesting metric is "Segmentation (Mask F1 score)", where YOLO helps quantify the optimal confidence values in order to strike a good balance between confidence and recall values, where a value 
Figures 6.1-6.3 show the relationship between the confidence threshold and the F1 score for the mask predictions of all models. It shows the threshold around 0.327 gives the best trade-off between precision and recall, leading to the highest F1 score (0.75) for the mask predictions.

![image18](https://github.com/user-attachments/assets/7f6fcbad-1eb1-4cc3-bea6-293a197ba0fe)

Figure 6.1: GC & Mantle F1 Mask Curve

![image10](https://github.com/user-attachments/assets/744180df-e37c-4fbd-a5ee-7015931eec02)

Figure 6.2: LZ & DZ Mask F1 Curve

![image3](https://github.com/user-attachments/assets/f7c5fb11-635f-4a1b-ae65-48164181e875)

Figure 6.3: Tonsil & Appendix Mask F1 Curve

![image26](https://github.com/user-attachments/assets/c7d5d73d-b1d3-4175-96df-7d32f692da62)

Figure 7.1: GC & Mantle Precision-Recall Curves

![image2](https://github.com/user-attachments/assets/7ce40ca8-770e-4643-9eb1-3faf51037beb)

Figure 7.2: LZ & DZ Precision-Recall Curves

![image20](https://github.com/user-attachments/assets/8159f2d3-e053-4686-ad36-33041382a0b2)

Figure 7.3: Tonsil & Appendix Precision-Recall Curves

Figures 7.1-7.3 show the precision-recall curve which shows trade-off between precision and recall for the mask predictions. The curve starts at high precision when recall is low, which means the model is highly accurate but it can only identify a small amount of the regions in question. As recall increases, precision gradually declines and eventually reaches a point where all models struggle to maintain accuracy. These figures help inform us about what confidence thresholds to set for the model when performing predictions outside of the training dataset.
Figures 8.1-8.3 show the confusion matrix of the models. It gives a detailed view of how well the model performs in terms of correctly and incorrectly classifying the testing instances. The GC model is extremely accurate (91%) in identifying GCs, with 267 true positives in figure 8.1. There are some false positives (34 instances), where background areas are misclassified as GCs. As for the mantle, accuracy drops significantly as bounding this region is quite difficult. 

![image23](https://github.com/user-attachments/assets/d0c7122c-4aee-4c6d-9ed3-098548c5fbb9)

Figure 8.1: GC & Mantle Confusion Matrix

![image27](https://github.com/user-attachments/assets/c5b9e95b-fdd1-4688-af45-840adf8fb856)

Figure 8.2: LZ & DZ Confusion Matrix

![image9](https://github.com/user-attachments/assets/21b31b8f-f25b-4052-bed9-b696209276e5)

Figure 8.3: Tonsil & Appendix Confusion Matrix

The performance of the detection models was evaluated using several key metrics. The model achieved a Mean Precision of 0.8867, indicating that 88.67% of the positive identifications were correct. The Mean Recall was 0.6573, reflecting the model's ability to identify 65.73% of the actual positive cases. Additionally, the F1-Score was calculated to be 0.7550, providing a balanced measure of the model's precision and recall. These metrics collectively demonstrate the effectiveness of the model in accurately detecting relevant features within the dataset.
Figures 9.1-9.3 show three example subsets of ground truth comparisons with the predicted segmentations. Top shows ground truth annotations for 4x4 tiles, and bottom shows the predictions of the trained models over these same tiles. Each label is made up of a bounding box and a segmentation mask. Each prediction also has a confidence score, such as "germinal_center 0.9," indicating the model's confidence in that prediction. 

![image12](https://github.com/user-attachments/assets/cf204738-385c-4706-ae99-6772f41a6a29)
![image21](https://github.com/user-attachments/assets/1e05361a-f761-4ade-a533-b5a3721fe65e)

Figure 9.1: GC & Mantle Ground Truth vs. Predictions

![image22](https://github.com/user-attachments/assets/a6cea5c0-2446-44ff-aeec-8fb251a57460)
![image24](https://github.com/user-attachments/assets/8c3a3475-a9bf-4b36-9ac4-40edbda0502c)

Figure 9.2: LZ & DZ Ground Truth vs. Predictions

![image17](https://github.com/user-attachments/assets/c61b3ac2-702b-4ec2-b091-ec8b553542e8)
![image25](https://github.com/user-attachments/assets/1e0e8aff-45d8-46ed-be6c-8ee36f4c1db0)

Figure 9.3: Tonsil & Appendix Ground Truth vs. Predictions

Figure 10.1-10.4 shows the model predictions on a single new slide after post-processing within QuPath. The results are very accurate and take only a few minutes to produce from start to finish.

![image1](https://github.com/user-attachments/assets/7a322c37-7c41-4ede-bb2b-9d280f5e3cf7)

Figure 10.1: Reference Image for Ki-67 Slide

![image28](https://github.com/user-attachments/assets/aac62c60-c920-499f-afff-b2b86b7f775c)

Figure 10.2: GC & Mantle Annotation Predictions on Ki-67 Slide

![image11](https://github.com/user-attachments/assets/85906f12-9d32-484f-b36a-efadb9b92e22)

Figure 10.3: LZ & DZ Annotation Predictions on Ki-67 Slide

![image19](https://github.com/user-attachments/assets/a0155b51-a19b-46d9-8c78-66ef792ee071)

Figure 10.4: Tonsil & Appendix Annotation Predictions on Ki-67 Slide

Cell Segmentation
Figures 11.1-11.2 show one example result of cell segmentation with InstanSeg, and cell classification performed with a Groovy script on the InstanSeg-detected cells. The positive cells were classified in red and negative cells in blue.

![image6](https://github.com/user-attachments/assets/835021d4-3e03-4646-886a-5e5f3699ca97)

Figure 11.1: Zoomed-Out Reference Image

![image15](https://github.com/user-attachments/assets/fe34bcfb-336b-4d9d-81ee-5ae5d0130644)
![image5](https://github.com/user-attachments/assets/1517d13a-d440-4ef6-b779-574d18a52d9e)

Figure 11.2: Zoomed-In GC & Mantle Cell Classification - Outlined (left) vs. Filled (right)

Cell Data
Figure 12 shows the DAB value average for each slide in the dataset provided by both hospitals. Each point represents one slide. Each slide is represented at most three times: once for the LZ region, and once for the DZ region, and once for the mantle region. 
Figure 13 shows the cell positivity within each region in a slide, using a DAB threshold of 0.15. In a similar fashion to figure 12, each point represents one slide. 

![image14](https://github.com/user-attachments/assets/d3d6b336-7ad9-4cc0-b968-06f439d446ad)

Figure 12: DAB Mean by Region and Hospital

![image13](https://github.com/user-attachments/assets/39055c7e-a40e-4aeb-b78a-fbd2321b9c37)

Figure 13: Positivity by Slide Regions for values across hospitals and regions

