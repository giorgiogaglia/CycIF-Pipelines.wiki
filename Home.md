Welcome to the CycIF-Pipelines wiki!

WholeTissuePipeline: 

OVERVIEW AND EXPLANATION

CODE REQUIRED TO RUN ANALYSIS:
1) RUN_1_makecorestacks
2) RUN_2_segmentstacks
3) RUN_3_CycIF_measurements
4) CycIF_Segmentation_normfit_opencellsizeover5_medianpercell_v2
5) findmininvect
6) saveastiff

 ADDITIONAL CODES
- imagej_basic_ashlar.py : Required if planning to use BaSic Correction
- ReadImageJROI : Required if planning to remove portions of tissue from analysis 
- remove_ROI : Required if planning to remove portions of tissue from analysis 
- RUN_4_CellStateCompare_Path : Required if planning to create graphs from foci analysis 

EXPLANATION:
1) RUN_1_makecorestacks: Creates two stacks; skipping fields that have no cells in first cycle 
        A) Only DAPI channel
        B) All Channels for all cycles  
2) RUN_2_segmentstacks: Creates one stack- all segmented DAPI from all cycles
-Calls on "CycIF_Segmentation_normfit_opencellsizeover5_medianpercell_v2" and "findminivect"
3) RUN_3_CycIF_measurements: Creates one mat file per slide of single cell measurements
4) remove_ROI: Gets saved ROIs from ImageJ and dimensions of the montage used to draw the ROIs 
-creates a matrix in "Incorrect_ROIs.mat" file that has the number corresponding to the field within the ROI 

