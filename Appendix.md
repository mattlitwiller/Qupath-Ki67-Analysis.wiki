# Appendix 1

## Appendix 1.1 Local file structure of relevance
```
|____project 
|	|____project.qpproj
|	|____tiles
|	|	|____ germinal_center	
|	|	|	|____Images		Images of tiles	 (jpg)
|	|	|	|	|____…
|	|	|	|____Labels		Labels of tiles (binary masks, png)
|	|	|		|____…
|	|	|____ mantle			Other classes with their images & labels
|	|	|	|____…	
|	|	|____…					
|	|____ yolo				folder with yolo annotations for server
|	| 	|____ germinal_center_mantle	
|	|	|	|____…		val, train, dataset.yaml files
|	|	|____…			Other yolo datasets
|	|____json				intermediate folder for coco annotations
|	|____python_scripts			local python scripts used for preparing training data
|	|	|____prep_data.sh		automates the execution of python scripts
|	|	|____train_val_split.py
|	|	|____bin2coco.py
|	|	|____coco2yolo.py
|	|	|____fix_dataset.py
|	|____…
|____…					Other projects

groovy_scripts					defined as Qupath groovy script directory
|____clean_detections.groovy
|____exportTiles_multiple_classes_roi.groovy
|____instanseg.groovy
|____WSItoJpg.groovy
|____…
```


## Appendix 1.2 Server file structure of relevance (ai.damp.lol)
```
|____jpg					populated by running converting WSI to JPG
|	|____img_folder1			
|	|	|____KI67_0001.jpg
|	|	|____…
|	|____…		
|____python_scripts
|	|____runs				Auto-generated folder to store training output
|	|	|____…
|	|____ pbi_yolo.py			Patch-based inference algorithm
|	|____ predict.sh			Script to predict objects in the desired slide images
|	|____ yolo_model.py			Script to train yolo model
|	|____ yolo11n-seg.pt
|	|____ yolo11n.pt
|	|____ …
|____yolo					Prepared data from local machine
|	|____germinal_center	_mantle	Example model dataset		
|	|	|____…
|	|____…
|____YOLO_model				Outputs of training & predictions
	|____germinal_center_mantle	Latest model output
	|	|____trained_yolo11n_germinal_center_mantle.pt
	|____…
	|____output				Predicted annotations stored here (geojson)
		|____…
```

## Appendix 2. YOLO Model Training Workflow & Implementation (no extension)

### 1 - Annotate objects in Qupath (local)

7 new classifications for annotations were created:

* germinal_center
* light_zone
* dark_zone
* mantle
* tonsil
* appendix
* region_of_interest: used in pre/post-processing to only consider annotations within this region. Recommended shape: rectangle

### 2 - Export annotations (local)
Run "exportTiles_multiple_classes_roi.groovy" in Qupath and modify classNames as needed to export all desired classes. This is intended to export small tiles for GC, LZ, DZ, and mantle regions. Optionally, export only annotations within the annotation named "region_of_interest" if an annotation with this class exists. For tonsil and appendix regions, use "exportTiles_WSI.groovy". 

3 -  Prepare data for YOLO (local)
Run the bash script "prep_data.sh" to convert tile annotations to yolo format. Set "combined_labels" and "separated_labels" arguments in script to convert desired classes

Transfer the exported folder to the ai.damp.lol server for faster computation in future steps. Exported folder should look like this for one model dataset (e.g. GC & mantle):
```
	germinal_center_mantle
	|____dataset.yaml
	|____train
	|	|____labels
	|	|____images
	|____val
	|	|____labels
	|	|____images
	|____…
```

### 4 - Train YOLO model (server)

Note: on the server, this will require a python virtual environment (miniconda recommended for installing packages).

Run yolo_model.py with the following arguments:

python yolo_model.py [combined_detection_classes]

e.g. python yolo_model.py germinal_center_mantle

Set custom training parameters in yolo_model.py (see [here](https://docs.ultralytics.com/modes/train/#resuming-interrupted-trainings:~:text=a%20training%20run.-,Train%20Settings,-The%20training%20settings) for more)
```
   epochs = 200 - number of epochs in training
   imgsz = 640 - expected image size. Will be scaled to match if it not 640
   batch = 16 - training examples at each iteration. Higher → converges faster
   patience = 40 - ends training early if no improvement observed in validation loss in last 15 epochs
```

Results will be stored in "python_scripts/runs/segment" directory

Model will be saved to "YOLO_model/{combined_detection_classes}" directory

### 5 - Perform inference on Qupath slide

### 5.1 - Export WSI as JPG (local)

Run "WSItoJpg.groovy" in Qupath to convert WSI to JPG image
Set downsample appropriately - encountering heap errors means a larger downsample is required. 
Export JPG slide image to the server and place within a folder for performing predictions, e.g.: "jpg/test_slide"

### 5.2 - Perform predictions on JPG slide (server)

Run bash script "predict.sh" 

Pass the folder with JPG images to predict by modifying "batch_folder" with the folder containing desired JPG images and their downsamples. Note: "downsample" parameter should match the downsample of all images within the folder, which should also match the downsample used when exporting from QuPath.

Predictions will be stored in "YOLO_model/output/{date}" directory

### 6 - Visualize predictions in Qupath (local)

Transfer predictions to local machine using scp (see [here ](https://unix.stackexchange.com/questions/188285/how-to-copy-a-file-from-a-remote-server-to-a-local-machine#:~:text=scp%20username%40remote%3A/file/to/send%20/where/to/put)for more). Example usage:

scp mlitwiller@ai.damp.lol:/home/mlitwiller/gc_detection/YOLO_model/output/KI67_1_100_germinal_center78.geojson D:/Qupath/predictions 

Drag & Drop file into Qupath window to visualize annotations predicted by the model. For a large number of predictions, use "import_geojson_annotations.groovy" to import all annotations from a folder. Set the folder with the "dir" field and the annotation types within "annotationList".

### 7 - Post-processing (local)

Some useful groovy scripts & a brief description of their use cases

* "create_roi_from_yolo.groovy": creates an annotation, "region_of_interest" within the tonsil and appendix structures, as this is where the control for GC regions is primarily useful.
* "filter_annotations_ROI_only.groovy": remove all annotations outside of the annotation marked "region_of_interest". Useful for removing predictions that occur in random areas outside of the control section
* "clean_detections.groovy": critical step before running InstaSeg. Cleans results in the following ways:
    - Remove holes (useful for pre-processing and post-processing)
    - Insert donut holes in mantle where a GC was detected (YOLO does not support holes so they must be manually added in some cases)
    - Remove overlap between LZ and DZ
    - Remove small annotations which are usually garbage values
    - Remove all GCs below a predefined confidence threshold
    - Ensure LZ and DZ only exist within a mantle region
    - Merge annotations 
    - Simplify shapes

### 8 - Run InstanSeg (local)

Select desired regions and run InstanSeg (in QP 0.6.0-rc1) for each slide. Below are the settings I've been using:

Alternatively, "instanseg.groovy" can be run to perform batch operations. The default parameters are the same as in the image. 
Ensure the "segmentedClasses" parameter contains all classes to detect with InstanSeg.

Note: there is a bug where occasionally the InstanSeg algorithm will get stuck on a slide and will never finish analyzing. This occurs for the GUI extension and the scripted version. One workaround is to manually cancel the process, modify the annotations ever so slightly, and try again. 

### 9 - Classify Cells (local)

In QuPath, run "cell_classification.groovy" to classify cells as positive or negative. Set "DAB_threshold" for threshold value.

### 10 - Output Results (local)

In QuPath, run "output_description.groovy" to output results. The results can be viewed by selecting the "Ki-67 Assessment" annotation and viewing the "ANNOTATION_DESCRIPTION" for this annotation from the "Annotations" tab.  

### 11 - Export cell data (local)

In QuPath, navigate to Measure > Export Measurements. Select all files with measurements to export. 

This can be achieved by running the "export_measurements.groovy" script. Modify "outputPath" prior to running.

To export cell positivity from cell classification, run "cell_classification_data_export.groovy". Set the "classes" variable with the appropriate regions for data export, and set the "out_path" prior to running.

Note: if scripting, ensure folders "measurements" and "positivity" exist, as export_measurements.groovy and cell_classification_data_export.groovy will populate these respectively. 

### 12 - Display Cell DAB Data (local)

Data can then be processed in R or other languages.

# Appendix 3

PDL1: A protein that acts as a kind of “brake” to keep the body’s immune responses under control. When PD-L1 binds to another protein called PD-1 (a protein found on T cells), it keeps T cells from killing the PD-L1-containing cells, including the cancer cells.