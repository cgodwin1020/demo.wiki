#read in dataset<br>
`mydata <- read.csv("C:/Users/Christine/Documents/insight_demo/demo_final.csv")`

#view first few rows<br>
`head(mydata)`

![mydata_example](https://i.pinimg.com/originals/be/16/83/be1683f195af4ed2aaeed655df29464d.png)

#view structure of data<br>
`str(mydata)`

![str_example](https://i.pinimg.com/originals/32/14/96/3214960865c838db58e0bbda08b301e3.png)


#preparing data<br>
#convert columns to correct type<br>
`mydata$mws_class <- as.factor(mydata$mws_class)`<br>
`mydata$age <- as.numeric(mydata$age)`

#remove subject column<br>
`mydata <- select(mydata, -subject)`

#check for missing values<br>
`sum(is.na(mydata))`

![sum_example](https://i.pinimg.com/originals/06/ff/26/06ff268cb9219779b62b8b06d2a5681f.png)

#get descriptive stats for each variable<br>
`summary(mydata)`

![summary_example](https://i.pinimg.com/originals/98/74/1b/98741b3abf219031973c08e071e38980.png)

#visualize data<br>
#scatterplot matrix depicting scatterplots for each variable pair with loess lines<br>
#distributions (kernel density plots) of each variable along the diagonal<br>
`scatterplotMatrix(~dan_avg + dmn_fpcn_avg + mean_enorm + creativity_score + age|mws_class, data = mydata, `
                  `var.labels = colnames(mydata), regLine = FALSE)`
![scatter_example](https://i.pinimg.com/originals/9f/a6/01/9fa6019b2148b7c4596aef078192a1bc.png)

#split into training and testing<br>
#set seed for reproducibility

`set.seed(101) `<br>
`sample = sample.split(mydata$mws_class, SplitRatio = .70)`<br>
`trainset = subset(mydata, sample == TRUE)`<br>
`testset  = subset(mydata, sample == FALSE)`<br>

#build logistic regression model with training set; use k-fold cross validation with 10 folds and select based on accuracy

`ctrl <- trainControl(method = "repeatedcv", number = 10, savePredictions = TRUE)`<br>
`model_fit <- train(mws_class ~ dan_avg + dmn_fpcn_avg + mean_enorm + creativity_score + age,  `
                   `data=trainset, method="glm", family="binomial", trControl = ctrl)`


#inspect model<br>
`model_fit`<br>
![model_fit](https://i.pinimg.com/originals/a5/5c/67/a55c67f06b35153b35f553b8a744b431.png)

`summary(model_fit)`<br>
![model_example](https://i.pinimg.com/originals/82/a9/24/82a9248c1df519b59e2dbf6fb6cd6369.png)

`model_fit$results`
![model_example2](https://i.pinimg.com/originals/b6/b9/1e/b6b91e0276d95fc6a971d6954e491dd0.png)


#inspect a few other things<br>
#variable importance<br>
`varImp(object=model_fit)`<br>
![varimp_example](https://i.pinimg.com/originals/45/d6/4e/45d64e4a84bff16b4fd69cd0dc63822c.png)

`plot(varImp(object=model_fit),main="Logistic Regression - Variable Importance")`<br>
![varimp_plot](https://i.pinimg.com/originals/6e/aa/45/6eaa45b97b22595155ae8a3c9ea98970.png)


#examining vif to test for multicollinearity<br>
`model_fit2 <- model_fit` #making a copy for the next step<br>
`model_fit2$finalModel$call[[1]] <- "glm"` #do this because vif function requires object from glm function<br>
`vif(model_fit2$finalModel)`
<br>
![vif2](https://i.pinimg.com/originals/4d/42/86/4d4286078cbc965f81b660c1488eb510.png)

#run model on test data and calculate accuracy, generate confusion matrix<br>
#review confusion matrix for accuracy, balanced accuracy, sensitivity, specificity, etc.<br>
`pred <- predict(model_fit, newdata=testset)`<br>
`pred_prob = predict(model_fit, newdata = testset, type = "prob")` #calculating probabilities<br>
`conf_matrix <- confusionMatrix(data=pred, testset$mws_class)`

![conf_matrix_example](https://i.pinimg.com/originals/fa/66/34/fa66341087d074232d7aa25248dd0d77.png)


#Compute AUC and generate ROC curve<br>

`obs <- testset$mws_class`<br>
`auc_obj <- roc(as.numeric(obs), as.numeric(pred))`<br>
`auc(auc_obj)`<br>
![auc_example](https://i.pinimg.com/originals/6e/c9/72/6ec9721c23a0cca7be3d5484258db4a7.png)



`probs <- pred_prob[,2]`<br>
`probs2 <- prediction(probs, testset$mws_class)`<br>
`perform <- performance(probs2, measure = "tpr", x.measure = "fpr") `<br>
`plot(perform)`<br>
![roc_ex](https://i.pinimg.com/originals/13/df/09/13df09a3dd665486f0fba00a35aa3915.png)

