t-CycIF ASHLAR ANALYSIS PIPELINE 
Step 0: Stitch and register the fields into an "ome.tif" by using Yu-An's "run_ashlar_batch_csv_incell.py"  
Example CSV file in the folder 
https://gist.github.com/Yu-AnChen/f9030c9d6425cb293846a729d1b224ed 
Step 1a:(RUN_Step1_new_fields_preilastik_crops.m) 
-Cut the "ome.tif" into fields of a size specified by the user and cut crops out of each field for Ilastik training. Create full stacks of all cycles and channels. Omits fields that have no cells.   
Step 1B: (changetifffromZtoXhannel_nocrops.ijm) 
-Changes the slices from Z to X for Ilastik processing for Full stacks and Cropped stacks 
Step 2: Create segmentation probabilities using Ilastik
(RUN_ALL_segon.m)Runs segmentation and measurements scripts (Step 3 & 4) 
Step 3:(RUN_Step3_segmentfromilastik.m) Segment based on segmentation
probabilities produce by Ilastik
Step 4: (RUN_Step4_CycIF_measurments_ilastik.m) Makes measurements of
signal and foci segmentation 
