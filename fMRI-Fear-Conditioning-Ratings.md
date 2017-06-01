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

# Pre Scan Ratings Processing:  

**Wrapper script:** /data/joy/BBL/projects/conteReproc2017/behavioralRatings/pre/pre_get_ratings_design3.sh   
    * calls: /data/joy/BBL/projects/conteReproc2017/behavioralRatings/pre/pre_parse_logfiles_ratings_design3.R    

**Requires:**  

 * Subject list in the form of a text file (list of bblid/datexscanid)  
   Example: bblid/datexscanid  
 * Pre scan ratings downloaded from xnat and saved in subject's ratings directory  
    `/data/joy/BBL/studies/conte/rawData/*/*x*/associated_files/ratings/pre/*-Pre_task_faces_BL_wheel.log`  

**Output:**  

* Subject-specific pre ratings  
   * /data/joy/BBL/studies/conte/rawData/*/*x*/associated_files/ratings/pre/*_pre_ratings_data.csv  
* Aggregate subject data with pre ratings  
   * /data/joy/BBL/studies/conte/subjectData/behavioralRatings/pre/pre_ratings_[date].csv  

### Set variables and pass to logfile script    

**Script:** /data/joy/BBL/projects/conteReproc2017/behavioralRatings/pre/pre_get_ratings_design3.sh  

1. Create a variable for the date  

        date=`date +%Y-%m-%d`  

2. Loop through the subjects in the subject list and create variables for their ID's, then print the subject being processed to the screen  

        #loop through the design 3 subjects and  
        for i in `cat /data/joy/BBL/studies/conte/subjectData/design3FullSubjectList.txt`  
        do  
                  
        #create a variable which gets the bblid and scanid and prints the scanid to the screen  
        bblid=`echo $i | cut -d "/" -f 1`  
        datexscanid=`echo $i | cut -d "/" -f 2`  
        scanid=`echo $i | cut -d "x" -f 2`  
                  
        echo "Processing subject........" $scanid  

3. create variables for the subjects pre task ratings downloaded from xnat, and a path to their pre task rating directory  

        #find the file for the subject's ratings and faces  
        path=`ls -d /data/joy/BBL/studies/conte/rawData/$bblid/*$scanid/associated_files/ratings/pre`  
        rating=`ls -d /data/joy/BBL/studies/conte/rawData/$bblid/*$scanid/associated_files/ratings/pre/*"$scanid"*Pre_task_faces*.log`   


4. Run the R script and pass it the scanid, path to output directory, and pre task rating file  

`/share/apps/R/R-3.1.1/bin/R --file=/data/joy/BBL/projects/conteReproc2017/behavioralRatings/pre/pre_parse_logfiles_ratings_design3.R --slave --args "$rating" "$scanid" "$path"`  

### Parse Pre Ratings logfile  

**Script:** /data/joy/BBL/projects/conteReproc2017/behavioralRatings/pre/pre_parse_logfiles_ratings_design3.R  

1. Read in pre ratings log file, scanid, and path passed by wrapper script  

        args<- commandArgs(TRUE)  
        data1<- read.table(args[1],fill=T)  
        scanid<- as.character(args[2])  
        path<- as.character(args[3])  

2. Rename columns, subset data to Subject, Trial and Code. Then populate the column Trial with trial numbers  

        #rename columns  
        colnames(data1)<- c("Subject","Trial","Event_Type","Code","Time","TTime")  
        #subset columns  
        data1<- data1[,c(1,2,4)]  
        #create a column called Trial which gets the rows in order (so can re-order data later)  
        data1$Trial<- as.numeric(1:nrow(data1))  

3. Subset and Reshape logfile so have Question and Answer data  

        #find question and answer rows  
        q<- grep("quest",data1$Code)  
        a<- grep("ans",data1$Code)  
        #create two files, one with only question data and one with only answer data  
        q2<- as.data.frame(data1[q,])  
        a2<- as.data.frame(data1[a,])  
        #reorder data files by Trial  
        q2<- q2[order(q2$Trial),]  
        a2<- a2[order(a2$Trial),]  
        #delete unnecessary rows (the pre scan asks about 17 faces, there are only 4 in the task)   
        q2<-q2[c(29:32,37:40),]  
        a2<-a2[c(29:32,37:40),]  
        #combine two data files so that question and answer are next to eachother  
        qa<- cbind(q2,a2$Trial,a2$Code)  
        #create a timepoint column that gets "pre"  
        qa$Timepoint<- "pre"  
        #subset data to only Subject, Question, Answer and Timepoint columns  
        qa<- qa[,c(1,3,5,6)]  
        #Rename Code and a2$Code columns to Question and Answer  
        colnames(qa)[2]<- "Question"  
        colnames(qa)[3]<- "Answer"     

4. Add columns for which face the question was about, convert the answers to numbers since they are factors, and populate a Subject ID column  

        #add column (called Face) for which face goes with which questions   
        qa$Face<- c(rep("face_1077",4),rep("face_1086",4))  
        #the answer column needs to be converted to something other than factors  
        qa$Answer<- as.character(qa$Answer)  
        qa$Answer<- substring(qa$Answer,4)  
        qa$Answer<- as.numeric(qa$Answer)  
        #because some of the files are incomplete/have missing questions, these will have NA rows. In order to reshape data the Subject column  
        #needs to not be NA, so create a variable called subject which gets the Subject number, then fill all NA subject column rows with this  
        #subject number  
        subject<- as.character(qa$Subject[1])  
        qa$Subject[is.na(qa$Subject)]<- subject  

5. Reshape data so that each question is a column and has the face and answer below it (each subject is in a single row)  

        library(reshape2)  
        qa<- reshape(qa, timevar="Question",idvar=c("Subject","Timepoint"),direction="wide")  

6. Save out data for each subject in their output ratings pre directory  

`write.csv(qa,paste(path,"/",scanid,"_pre_ratings_data.csv",sep=""))`   


### Create aggregate pre ratings data file  

**Script:** /data/joy/BBL/projects/conteReproc2017/behavioralRatings/pre/pre_get_ratings_design3.sh  

1. Create a file called pre_ratings_date.csv which gets column headers for the questions  

        echo "Subject,Timepoint,Answer.quest29,Face.quest29,Answer.quest30,Face.quest30,Answer.quest31,Face.quest31,Answer.quest32,Face.quest32,Answer.quest37,Face.quest37,Answer.quest38,Face.quest38,Answer.quest39,Face.quest39,Answer.quest40,Face.quest40" > /data/joy/BBL/studies/conte/subjectData/behavioralRatings/pre/pre_ratings_"$date".csv  
        done  

2. For every individual's ratings file, append to the aggregate csv file  

        for k in $( ls -d /data/joy/BBL/studies/conte/rawData/*/*x*/associated_files/ratings/pre/*_pre_ratings_data.csv ) ;do  
        tail -1 "$k" | cut -d "," -f 2-100 >> /data/joy/BBL/studies/conte/subjectData/behavioralRatings/pre/pre_ratings_"$date".csv  
        done  





  







## Post Scan Ratings:  


## Pre - Post Scan Ratings:  

# Version 1 and Version 2 Ratings:  

## Version 1:  

differences  

## Version 2:  

differences

