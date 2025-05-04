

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
