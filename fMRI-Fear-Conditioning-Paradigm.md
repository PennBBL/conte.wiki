# Motivation:  

To detail the fMRI Fear Conditioning paradigm (focusing on version3/design3) that was created and run for CONTE, both run1 and run2 (reversal). Ratings and other associated files are detailed in the wiki ---.    

# Task Overview:  

During the run1 conditioning run, participants were conditioned using the paradigm described below. Fear conditioning was achieved in CONTE using a novel social aversion fMRI task where neutral male faces were paired with either no tone, creating a neutrally-conditioned stimulus (CS-), or with an aversive scream with a 50% contingency creating an aversively-conditioned stimulus (CS+) with both trials where the scream was present (CS+paired; CS+p) or not present (CS+unpaired; CS+u). The face stimulus is present on the screen for 6 total seconds. The scream that occurs during the CS+p trials is present for the last second of the trial so that the face is on for 5 seconds alone, then for 1 second concurrently with the scream. There were 24 CS- trials, 12 CS+p trials, and 12 CS+u trials in each run. Each run last approximately 10 minutes. 

[PUT IMAGE HERE OF TASK THAT I MADE]  

There was then a subsequent reversal run (run2), which followed the same paradigm as run1 except the previously neutrally-conditioned stimulus (CS-) becomes paired with the scream with 50% contingency making it the run2 CS+. Inversely, the aversively-conditioned stimulus (CS+) from run1 is no longer paired with the scream, making it the run2 CS- stimulus. 

There were four differing orders or versions of the design3 task which will be described below. Note this wiki focuses on the design3 or version3 fMRI task. There were two previous fMRI designs used earlier in the study (version1 and version2) that will also be described in more detail below.  

# Task Stimulus Timing:  

  

# Task Order:  

The fear conditioning paradigm had four different orders (identified by the "Pairing number" and "event array") which each participant was assigned to in a counter-balanced manner prior to the scan. This order determined which of the face stimuli (actor face 1077 or actor face 1086) would be aversively conditioned and also determined if the aversive or neutrally conditioned stimulus would appear first in the task.  

The first block, called ‘run1’, and the second block, called ‘reversal’ each have two immutable arrays associated with them. The first array, ‘image type,‘ consists of 1s and 2s (a different string for run1 and reversal) which is passed to the task presentation to determine the order of the stimuli presentation and the "aversive-ness" of the stimuli. The “pairing” number (found in [scanid]_Pairing.txt) determines which face image and sound condition to associate with these two numbers. The following table gives the mapping between "Pairing number" and the variable 'image-type' array characteristics:  

* Pairing 0:     
    * imagetype = 1 corresponds to face 1077 and aversive tone    
    * imagetype = 2 corresponds to face 1086 and no tone    
* Pairing 1:      
    * imagetype = 1 corresponds to face 1077 and no tone   
    * imagetype = 2 corresponds to face 1086 and aversive tone   
* Pairing 2:   
    * imagetype = 1 corresponds to face 1086 and aversive tone    
    * imagetype = 2 corresponds to face 1077 and no tone   
* Pairing 3:   
    * imagetype = 1 corresponds to face 1086 and no tone    
    * imagetype = 2 corresponds to face 1077 and aversive tone   

This can also be gleaned from the [scanid]_run1_array.txt files (which displays the "event array"):  

* 1 2 0 1 -> Pairing 0   
* 1 2 1 0 -> Pairing 1   
* 2 1 0 1 -> Pairing 2   
* 2 1 1 0 -> Pairing 3  

If the variable 'imagetype' were the only array used to define what is displayed at each stimulus event, we would not be able to play the aversive tone only 50% of the time the aversive face is displayed. In order to control the presentation of the tone systematically, another array, “event array” is created. "Event array" controls the type of trial is displayed to the participant. The event array consists of the numbers 0,1,2,3,4, each with a unique meaning.  

* "0" corresponds to a crosshair trial.  
* “1” corresponds to a trial where the stimulus is muted  
     * i.e., if the current imageType is 2, and we are in pairing 1, no tone will result, even though imageType = 2 is associated with an aversive tone.  
* “2” corresponds to a trial where the corresponding imageType is displayed as is, with all its associated characteristics.  
* “3” corresponds to a ‘catch’ trial, where the cross hair turns green and the user is prompted to press the response button.  
* “4” corresponds to a ‘buffer’ trial, added for convenience, that allows event types 1 and 2 to be lengthened to multiple 2 second chunks.  








