# Motivation:  

To detail the fMRI Fear Conditioning behavioral ratings (version3/design3 unless otherwise specified) that was created and run for CONTE, both pre and post scan. This was in an attempt to obtain a behavioral measure of conditioning to complement the fMRI fear conditioning task.  

# Ratings Overview:  

There are three styles of questions asked pre and post scan: arousal, confidence, and valence questions. The first eight questions (eight total, four for each face stimulus) pre and post scan ratings are identical. The questions are asked for each face stimulus (actor face 1077 and actor face 1086) separately. For post scan ratings there are also two extra questions. One asking the participant to choose which face was the aversively-conditioned face and then a subsequent question asking their confidence level in their answer to the previous question.  

Questions are shown to the participant with a sliding scale answer system- the participant is able to select an answer from the far left (negative valence/arousal/confidence, coded as -420) to the far right (positive valence/arousal/confidence, coded at 420) and any other tick marks in between. There are tick marks at ---- which code as ----. Each question has a different 

The questions are detailed below.  

## Pre Scan Ratings:  

Question 1: "How friendly or unfriendly does this person seem?"
   * for actor face 1077  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 2: "How positive or negative is the emotional expression on this person’s face?"
   * for actor face 1077  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 3: "How positive or negative do you feel when you look at this person’s face?"
   * for actor face 1077  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 4: "How strong are the emotions you feel when you see this person?"
   * for actor face 1077  
   * arousal question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 5: "How friendly or unfriendly does this person seem?"
   * for actor face 1086  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 6: "How positive or negative is the emotional expression on this person’s face?"
   * for actor face 1086  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 7: "How positive or negative do you feel when you look at this person’s face?"
   * for actor face 1086  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 8: "How strong are the emotions you feel when you see this person?"
   * for actor face 1086  
   * arousal question  
   * Options from "" (far left), to "" (middle), to "" (far right)   


## Post Scan Ratings:  

Question 1: "How friendly or unfriendly does this person seem?"
   * for actor face 1077  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 2: "How positive or negative is the emotional expression on this person’s face?"
   * for actor face 1077  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 3: "How positive or negative do you feel when you look at this person’s face?"
   * for actor face 1077  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 4: "How strong are the emotions you feel when you see this person?"
   * for actor face 1077  
   * arousal question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 5: "How friendly or unfriendly does this person seem?"
   * for actor face 1086  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 6: "How positive or negative is the emotional expression on this person’s face?"
   * for actor face 1086  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 7: "How positive or negative do you feel when you look at this person’s face?"
   * for actor face 1086  
   * valence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 8: "How strong are the emotions you feel when you see this person?"
   * for actor face 1086  
   * arousal question  
   * Options from "" (far left), to "" (middle), to "" (far right)   

Question 9: "Scroll to select the face that was presented with a scream more often."  
   * for both faces
   * accuracy question  
   * Options from actor face 1077 (far left, coded as -420), to actor face 1086 (far right, coded as 420)  

Question 10: "How confident are you that this face was presented with a scream more often."  
   * The actor face image selected by the participant in Question 9 is displayed for Question 10  
   * confidence question  
   * Options from "" (far left), to "" (middle), to "" (far right)   


# Ratings Processing:  

#convert questions of arousal and confidence to 0-100 (add 420 to answer and then divide by 8.4)
#convert questions of valence (friendly, positive emotion, positive feeling) to -100 - 100 (divide answer by 4.2)
#convert accuracy question to 0-100 (0 is incorrect; 100 is correct) (convert q9 column 140 to 1086 and -140 to 1077 then check for match with aversive face column then change answer to correct (100) and incorrect (0))
#Arousal and confidence (pre Q's: Q4, Q8; post Q's: Q4, Q8, Q10)
#Valence (pre Q's: Q1, Q2, Q3, Q5, Q6, Q7; post Q's: Q1, Q2, Q3, Q5, Q6, Q7)
#Accuracy question (post Q9)

## Pre Scan Ratings:  

## Post Scan Ratings:  


## Pre - Post Scan Ratings:  

# Version 1 and Version 2 Ratings:  

## Version 1:  

differences  

## Version 2:  

differences

