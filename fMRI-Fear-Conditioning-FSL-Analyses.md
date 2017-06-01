# Motivation:    

To detail the analysis and model development for analysis of the fMRI Fear Conditioning paradigm (version3/design3 only). Analyses were run on run1 only by MQ but scripts will be analogous for run2 reversal if someone were to set them up. The fMRI fear conditioning paradigm is detailed in the wiki ["fMRI Fear Conditioning Paradigm"](https://github.com/PennBBL/conte/wiki/fMRI-Fear-Conditioning-Paradigm).          

# FSL Model Overview:    

Various FSL feat models were run with the main contrast of interest being activation to aversive face when scream is absent relative to neutral face (CS+u > CS-) or the inverse (CS- > CS+u), as is consistent with most fear conditioning literature.   

For more information on FSL feat see ["FSL Feat wiki"](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT/UserGuide)    

The feat model types focused on for run1 fear conditioning were:   
  * Mini Block    
  * Linear model  
  * Split Half Cue and Outcome  
  * PPI (for 3 ROIs of interest)  

Final statistical testing was done using FSL randomise (see: ["FSL Randomise Wiki"](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Randomise/UserGuide))  

# Mini Block:  

The mini block model consists of 12 first-level or subject-level contrasts:  
 * cope1 
 * cope2 

The timing is set up so that each of these stimuli is modeled for 6 seconds or the full duration that the face is present. (Note: The aversive tone is still modeled for one second, as are ---catch and flashing---). 

# Linear Model:  

The mini block model consists of 24 first-level or subject-level contrasts:  

# Split Half Cue and Outcome:  

The mini block model consists of 32 first-level or subject-level contrasts:  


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

