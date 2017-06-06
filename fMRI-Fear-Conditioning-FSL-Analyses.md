# Motivation:    

To detail the analysis and model development for analysis of the fMRI Fear Conditioning paradigm (version3/design3 only). Analyses were run on run1 only by MQ but scripts will be analogous for run2 reversal if someone were to set them up. The fMRI fear conditioning paradigm is detailed in the wiki ["fMRI Fear Conditioning Paradigm"](https://github.com/PennBBL/conte/wiki/fMRI-Fear-Conditioning-Paradigm).          

# FSL Model Overview:    

Various FSL feat models were run with the main contrast of interest being activation to aversive face when scream is absent relative to neutral face (CS+u > CS-) or the inverse (CS- > CS+u), as is consistent with most fear conditioning literature.   

For more information on FSL feat see ["FSL Feat wiki"](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT/UserGuide)    

The first-level feat model types focused on for run1 fear conditioning were:   
  * Mini Block    
  * Linear model  
  * Split Half Cue and Outcome  
  * PPI (for 3 ROIs of interest)  

For group-level (higher-level) feat models we focused on:  
  * **Single Group Average** (averaging across all subjects not taking into account diagnostic group)  
  * **Diagnostic Group Difference** (various combinations of the three diagnostic groups)  
  * **Symptom Correlations** (both controlling for diagnostic group and not controlling for diagnostic group)  

Final statistical testing was done using FSL randomise (see: ["FSL Randomise Wiki"](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Randomise/UserGuide))  

# Mini Block:  

The mini block model consists of 12 first-level or subject-level contrasts:  
 * cope1  Aversive face with tone (CS+p)     
 * cope2  Aversive face without tone (CS+u)     
 * cope3  Neutral face (CS-)     
 * cope4  Aversive face with tone (CS+p) linear time modeling    
 * cope5  Aversive face without tone linear (CS+u) time modeling   
 * cope6  Neutral face (CS-) with linear time modeling      
 * cope7  Any Stimulus (CS+p, CS+u, CS-)     
 * cope8  Any Stimulus (CS+p, CS+u, CS-) with linear time modeling     
 * cope9  Catch trials  
 * cope10  Flashing screen  
 * cope11  Aversive face without tone (CS+u) > Neutral face (CS-)       
 * cope12  Aversive face without tone (CS+u) with linear time modeling > Neutral face (CS-) with linear time modeling         

The timing is set up so that each of these stimuli is modeled for 6 seconds or the full duration that the face is present. (Note: The aversive tone is still modeled for one second, as are ---catch and flashing---). 

On CFN these first-level models are labeled as:  

xxxxx  

Note: on monstrum they have the naming convention of: [scanid]_[run1 nifti name]_bbr_linear_mini_block.feat  
For example: /import/monstrum/conte_815814/subjects/87601_9952/10_bbl1_fearcondV3R1_2.5x2.5x2.5_176/nifti/009952_bbl1_fearcondV3R1_2.5x2.5x2.5_176_SEQ010_bbr_linear_mini_block.feat  

# Linear Model:  

The linear time model consists of 24 first-level or subject-level contrasts:   

 * cope1  Aversive face with tone (CS+p) cue (first second)       
 * cope2  Aversive scream (fifth second of CS+p)       
 * cope3  Aversive face without tone (CS+u) cue (first second)       
 * cope4  Aversive face without tone (CS+u) outcome (fifth second)       
 * cope5  Neutral face (CS-) cue (first second)       
 * cope6  Neutral face (CS-) outcome (fifth second)       
 * cope7  Aversive face with tone (CS+p) cue (first second) linear time modeling         
 * cope8  Aversive scream (fifth second of CS+p) linear time modeling                
 * cope9  Aversive face without tone (CS+u) cue (first second) linear time modeling         
 * cope10  Aversive face without tone (CS+u) outcome (fifth second) linear time modeling                
 * cope11  Neutral face (CS-) cue (first second) linear time modeling          
 * cope12  Neutral face (CS-) outcome (fifth second) linear time modeling                 
 * cope13  Catch Trials  
 * cope14  Flashing Screen  
 * cope14  Face > Aversive Scream    
 * cope16  Any Stimulus (CS+p, CS+u, CS-) cue (first second)       
 * cope17  Any Stimulus (CS+p, CS+u, CS-) outcome (fifth second)       
 * cope18  Any Stimulus (CS+p, CS+u, CS-) outcome (fifth second) > Any Stimulus (CS+p, CS+u, CS-) cue (first second)    
 * cope19  Aversive face without tone (CS+u) cue (first second) > Neutral face (CS-) cue (first second)       
 * cope20  Aversive face without tone (CS+u) outcome (fifth second) > Neutral face (CS-) outcome (fifth second)         
 * cope21  Aversive face without tone (CS+u) cue (first second) linear time modeling > Neutral face (CS-) cue (first second) linear time modeling        
 * cope22  Aversive face without tone (CS+u) outcome (fifth second) linear time modeling > Neutral face (CS-) outcome (fifth second) linear time modeling      
 * cope23  Aversive face without tone (CS+u) > Neutral face (CS-)            
 * cope24  Aversive face without tone (CS+u) linear time modeling > Neutral face (CS-) linear time modeling    

The timing is set up so that each of the cue and outcome stimuli are modeled for 1 second. (Note: The catch and flashing--- are still modeled for xxx, and the face stimuli in cope23 and cope24 are also modeled for xxx). 

On CFN these first-level models are labeled as:  

xxxxx  

Note: on monstrum they have the naming convention of: [scanid]_[run1 nifti name]_bbr_linear_scaled.feat   
For example: /import/monstrum/conte_815814/subjects/87601_9952/10_bbl1_fearcondV3R1_2.5x2.5x2.5_176/nifti/009952_bbl1_fearcondV3R1_2.5x2.5x2.5_176_SEQ010_bbr_linear_scaled.feat     

       
# Split Half Cue and Outcome:  

The split half cue and outcome model consists of 32 first-level or subject-level contrasts:  

 * cope1  Aversive face with tone (CS+p) cue (first second) first half of the task         
 * cope2  Aversive scream (fifth second of CS+p) first half of the task             
 * cope3  Aversive face without tone (CS+u) cue (first second) first half of the task             
 * cope4  Aversive face without tone (CS+u) outcome (fifth second) first half of the task             
 * cope5  Neutral face (CS-) cue (first second) first half of the task             
 * cope6  Neutral face (CS-) outcome (fifth second) first half of the task             
 * cope7  Aversive face with tone (CS+p) cue (first second) second half of the task         
 * cope8  Aversive scream (fifth second of CS+p) second half of the task             
 * cope9  Aversive face without tone (CS+u) cue (first second) second half of the task             
 * cope10  Aversive face without tone (CS+u) outcome (fifth second) second half of the task             
 * cope11  Neutral face (CS-) cue (first second) second half of the task             
 * cope12  Neutral face (CS-) outcome (fifth second) second half of the task   
 * cope13  Aversive face with tone (CS+p) cue (first second) first half of the task > Aversive face without tone (CS+u) cue (first second) first half of the task                            
 * cope14  Aversive face with tone (CS+p) outcome (fifth second) first half of the task > Aversive face without tone (CS+u) outcome (fifth second) first half of the task        
 * cope15  Aversive face with tone (CS+p) cue (first second) second half of the task > Aversive face without tone (CS+u) cue (first second) second half of the task                            
 * cope16  Aversive face with tone (CS+p) outcome (fifth second) second half of the task > Aversive face without tone (CS+u) outcome (fifth second) second half of the task                           
 * cope17  Aversive face with tone (CS+p) cue (first second) first half of the task > Neutral face (CS-) cue (first second) first half of the task                            
 * cope18  Aversive face with tone (CS+p) outcome (fifth second) first half of the task > Neutral face (CS-) outcome (fifth second) first half of the task        
 * cope19  Aversive face with tone (CS+p) cue (first second) second half of the task > Neutral face (CS-) cue (first second) second half of the task                            
 * cope20  Aversive face with tone (CS+p) outcome (fifth second) second half of the task > Neutral face (CS-) outcome (fifth second) second half of the task       
 * cope21  Aversive face without tone (CS+u) cue (first second) first half of the task > Neutral face (CS-) cue (first second) first half of the task                            
 * cope22  Aversive face without tone (CS+u) outcome (fifth second) first half of the task > Neutral face (CS-) outcome (fifth second) first half of the task        
 * cope23  Aversive face without tone (CS+u) cue (first second) second half of the task > Neutral face (CS-) cue (first second) second half of the task                            
 * cope24  Aversive face without tone (CS+u) outcome (fifth second) second half of the task > Neutral face (CS-) outcome (fifth second) second half of the task      
 * cope25  Aversive face without tone (CS+u) cue (first second) second half of the task > Aversive face without tone (CS+u) cue (first second) first half of the task    
 * cope26  Aversive face without tone (CS+u) outcome (fifth second) second half of the task > Aversive face without tone (CS+u) outcome (fifth second) first half of the task    
 * cope27 Catch Trials  
 * cope28 Neutral face (CS-) cue (first second) second half of the task > Neutral face (CS-) cue (first second) first half of the task    
 * cope29  Neutral face (CS-) outcome (fifth second) second half of the task > Neutral face (CS-) outcome (fifth second) first half of the task    
 * cope30  (Aversive face without tone (CS+u) cue (first second) second half of the task > Aversive face without tone (CS+u) cue (first second) first half of the task) > (Neutral face (CS-) cue (first second) second half of the task > Neutral face (CS-) cue (first second) first half of the task)  
 * cope31  (Aversive face without tone (CS+u) outcome (fifth second) second half of the task > Aversive face without tone (CS+u) outcome (fifth second) first half of the task) > (Neutral face (CS-) outcome (fifth second) second half of the task > Neutral face (CS-) outcome (fifth second) first half of the task)   
 * cope32  Task Contrast  

The timing is set up so that each of the cue and outcome stimuli are modeled for 1 second. (Note: The catch and flashing--- are still modeled for xxx,. 

On CFN these first-level models are labeled as:  

xxxxx  

Note: on monstrum they have the naming convention of: [scanid]_[run1 nifti name]_bbr_split_half_sec1_sec5_NEW_MODEL.feat     
For example: /import/monstrum/conte_815814/subjects/87601_9952/10_bbl1_fearcondV3R1_2.5x2.5x2.5_176/nifti/009952_bbl1_fearcondV3R1_2.5x2.5x2.5_176_SEQ010_bbr_split_half_sec1_sec5_NEW_MODEL.feat      


# Diagnostic Group Difference Higher-Level Contrasts:  

The first-level models were run as group level models examining diagnostic group differences. These higher-level feats have the following contrasts for each first-level cope (i.e. 3 group mean for CS+u, 3 group mean for CS-, etc.)  

 * cope1  3 group mean (averaged across all three groups)  
 * cope2  NC>CR   
 * cope3  NC>SZ   
 * cope4  CR>SZ   
 * cope5  NC>CR+SZ (combined clinical groups)    
 * cope6  NC+CR>SZ (combined NC and CR groups)   
 * cope7  NC only   
 * cope8  CR only   
 * cope9  SZ only  

# Clinical Symptom Higher-Level Modeling:  

# ROI Selection:  

The three main ROI's used for analyses were the ventromedial prefrontal cortex (vmPFC), bilateral anterior insular cortex (AIC), and bilateral amygdala. ROI's were chosen on an _a priori_ basis from the CONTE grant as well as based on prior fear conditioning literature (see ["Fullana et al. 2016"](https://www.ncbi.nlm.nih.gov/pubmed/26122585) for more details).  

ROI's were created in several different ways however the final ROI segmentation was created using ["neurosynth"](http://neurosynth.org/) in the following manner:  

**vmPFC:**  

The final vmPFC ROI is saved here: 

**AIC:**  

The final AIC bilateral ROI is saved here:  

**Amygdala:**     

The final amygdala bilateral ROI is saved here:  

# PPI:    



# Randomise:  

