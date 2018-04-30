#read in dataset<br>
`mydata <- read.csv("C:/Users/Christine/Documents/insight_demo/demo_final.csv")`

#view first few rows<br>
`head(mydata)`

![data_example](https://i.pinimg.com/originals/86/8c/a7/868ca72995a089e4ac819a768036c5b8.png)

#view structure of data<br>
`str(mydata)`

![str_example](https://i.pinimg.com/originals/09/e2/8e/09e28ebef20687b0589c7b6e18df53b4.png)

#preparing data<br>
#convert columns to correct type<br>
`var_names <- c("intel_score", "age") `<br>
`mydata[var_names] <- lapply(mydata[var_names], as.numeric) `<br>
`var_names <- c("mws_class", "gender")`<br>
`mydata[var_names] <- lapply(mydata[var_names], as.factor)`

#remove subject column<br>
`mydata <- select(mydata, -subject)`

#check for missing values<br>
`sum(is.na(mydata))`

![sum_example](https://i.pinimg.com/originals/06/ff/26/06ff268cb9219779b62b8b06d2a5681f.png)

#get descriptive stats for each variable<br>
`summary(mydata)`

![summary_example](https://i.pinimg.com/originals/59/b8/9d/59b89d12c93998503122dfd351ce105b.png)

#visualize data [NEED TO UPDATE THIS]

#split into training and testing<br>
#set seed for reproducibility

`set.seed(101) `<br>
`sample = sample.split(mydata2$mws_class, SplitRatio = .70)`<br>
`trainset = subset(mydata2, sample == TRUE)`<br>
`testset  = subset(mydata2, sample == FALSE)`<br>


