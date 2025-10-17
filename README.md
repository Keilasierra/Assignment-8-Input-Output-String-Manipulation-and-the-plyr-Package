# Assignment-8-Input-Output-String-Manipulation-and-the-plyr-Package
https://keilasierra4.wordpress.com/2025/10/17/assignment-8-input-output-string-manipulation-and-the-plyr-package/


# assignment8.R

# load plyr 
library(plyr)

# Step 1: read the Assignment 6 data file from Downloads
student6 <- read.table(
  "Downloads/Assignment 6 Dataset.txt",  
  header = TRUE,                         
  stringsAsFactors = FALSE,
  sep = ","                             
)

# Step 2: find the average grade for each gender
gender_mean <- ddply(
  student6,
  "Sex",
  summarise,
  GradeAverage = mean(Grade, na.rm = TRUE)
)

# save the averages to a text file
write.table(
  gender_mean,
  file = "gender_mean.txt",
  sep = "\t",      # tab separated
  row.names = FALSE
)

# Step 3: find students with “i” or “I” in their name
i_students <- subset(
  student6,
  grepl("i", Name, ignore.case = TRUE)
)

# save only the names to a csv file
write.csv(
  data.frame(Name = i_students$Name),
  file = "i_students.csv",
  row.names = FALSE,
  quote = FALSE
)

# save all info (name, age, sex, grade) for those students
write.csv(
  i_students,
  file = "i_students_full.csv",
  row.names = FALSE
)

# Step 4: check that all 3 files were created
outputs <- c("gender_mean.txt", "i_students.csv", "i_students_full.csv")
print(file.exists(outputs))
