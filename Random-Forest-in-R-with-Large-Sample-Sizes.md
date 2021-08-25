
** This has been moved to https://github.com/nearinj/RandomForestUtils **


**Author**: Jacob Nearing
    
**First Created**: 17 April 2019
  

* [Introduction](#introduction)  
    * [Requirements](#requirements)  
* [Background](#background)
* [General Workflow](#General-Workflow)
* [Running the pipeline yourself](#Running-the-pipeline-yourself)
    * [Pre-Processing](#Pre-Processing)
    * [Running the Pipeline](#Running-the-pipeline)
    * [Assessing Model fit](#assessing-model-fit) 
    * [Feature Importance](#Feature-Importance)  
* [Random Forest Regression (In Progress)](#Random-forest-regression)

## Introduction
This tutorial is aimed at individuals with a basic background in the R programming language that want to use microbiome sequencing data to either classify samples between different categories or predict a continuous variable outcome (in progress). In this tutorial we will go through how to set up your data to be used in training a RF model, as well as the basic principles that surround model training. By the end you will have learned how to create Random Forest models in R, assess how well they perform, and identify the features of importance. Note that this tutorial is generally aimed at larger studies (greater than 100 samples). If you would like to see a similar tutorial on using Random Forest with lower sample sizes please see [this tutorial](https://github.com/LangilleLab/microbiome_helper/wiki/Random-Forest-Tutorial). 

### Requirements
To run through this tutorial you will need to have the following packages installed:
* [Tutorial Dataset](https://www.dropbox.com/s/qnt84fesee5cqe1/RF_data.tar.gz?dl=1)
* [R](https://www.r-project.org/) (v3.3.2)  
* [RStudio](https://www.rstudio.com/) - recommended, but not necessary (v1.0.136)
* [randomForest R package](https://cran.r-project.org/web/packages/randomForest/index.html) (v4.6-12)    
* [caret R package](https://cran.r-project.org/web/packages/caret/index.html) (v6.0-73)  
* [pROC R package](https://cran.r-project.org/web/packages/pROC/index.html)
* [doMC R package](https://cran.r-project.org/web/packages/doMC/index.html)
* [DMwR R package](https://cran.r-project.org/web/packages/DMwR/index.html)
* RandomForest Utility Scripts in this Repo

If you would like to install and load all of the listed R packages manually you can run the following command within your R session:
    
    deps = c("randomForest", "pROC", "caret", "DMwR", "doMC")
    for (dep in deps){
      if (dep %in% installed.packages()[,"Package"] == FALSE){
        install.packages(as.character(dep), repos = "http://cran.us.r-project.org")
      }
      library(dep, character.only = TRUE)
    }

However, the RandomForest Utility Script that is contained within this Repo will automatically install any missing packages and load them into your R session.



## Background
Random Forest modelling is one of the many different algorithms developed within the machine learning field. For a brief description of other models that exist check out this [link](https://www.analyticsvidhya.com/blog/2017/09/common-machine-learning-algorithms/). Due to this Random Forest may not always be the optimal machine learning algorithm for your data, however, Random Forest has been [shown](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5989068/) to perform fairly well on microbial DNA sequencing data, is fairly easy to interrupt and is a great place to start your machine learning adventure.

Random Forest models are based off of decision trees a method for classifying categorical and regressing continuous variables within a data set. Decision trees work by helping you to choose which variables split your date into their chosen classes with the highest accuracy. New variable splits are then chosen in the newly created forks and the process is repeated!

![](https://www.xoriant.com/blog/wp-content/uploads/2017/08/Decision-Trees-modified-1.png)


Random Forest takes this algorithm further by creating multiple decision trees from different subsets of the training data that you present the algorithm. The trees in Random Forest are constructed in a similar manner as decision trees with one exception. At each fork (or split) a random subset of the variables is chosen to be tested as the best splitting variable. This helps ensure that the decision trees within the Random Forest model are not all very similar to one another. Once all trees have been constructed each tree gets to have a vote on which class an object belongs to. In general the majority vote is generally taken as the class of that object, however, this can be changed in some instances when there are class balance issues. 

Random Forest models provide multiple advantages compared to single decision trees. They tend to be less over fit to the dataset that they are trained on (although over fitting can still be an issue). They also allow us to evaluate the model by taking subsets of data that trees within the model have never seen before and testing how well those trees perform. This is how we determine the the out-of-bag error rate a useful metric to evaluate how well your model is performing. 

Random Forest models also allow users to determine which features within their dataset (in this case microbes) are the most important to make accurate predictions. The importance of each feature within the dataset is determined by scrambling each feature one at a time and re-running the model to determine the change in accuracy. This is useful when trying to determine which microbes may be a major contributing signal between two different classes (such as those with and without disease).

The next section will go over the general work flow of our Random Forest pipeline and will present what each function within the `RF_Utilities.R` script is doing.


## General Workflow
The general workflow falls into three different steps outlined below

**Step 1: Splitting data into training and test datasets**
This is a critical step to evaluating model performance and to avoid reporting the performance of models that are grossly over fit. The idea here is that you take your dataset and split them up into training data and testing data. This split then allows you to determine how well your model would perform on data that it has never seen before which is important to evaluate whether or not your model is over fit. Generally this split is done so that the majority of data is kept for training and a small subset is used for testing purposes. In this tutorial we will use 20% of the data for testing and 80% for training. 

**Step 2: Model Training**
Once you have your training dataset the next step is begin training your model. There are two parameters that can be changed in this step for Random Forest modelling; the number of trees and the number of randomly chosen variables to be tested at each split within the trees (mtry). 

In general as the number of trees increase the performance of the model will increase until a plateau is reached. This plateau can vary between data sets and sometimes its worth trying multiple numbers to find the optimal number of trees. You can always set a very large number for this value and not worry about this issue, however, this will significantly increase the run time of your models.

Determining the best mtry (the only hyper-parameter in Random Forest) is a bit more difficult because it varies from dataset to dataset. A good starting point is usually the square root of the number of features, however, this is not always the optimal solution. If you set up mtry equal to the number of features within the dataset then you end up with trees in your model that are all very similar to one another (which sometimes can be helpful but is generally not the optimal solution either). In order to find the best mtry parameter for your dataset you will need to do multiple cross-validations. Luckily the scripts presented in this tutorial make this task fairly straight-forward. 

Cross-validation is one of many different methods that can be used to combat over fitting when tuning hyper parameters such as mtry. In this case we will focus of k-fold repeated cross validation. K-fold cross validation works by taking the training dataset supplied to the model algorithm and further splitting them up into k even numbered data sets. A model is then trained on each dataset and validated on the other data sets. This helps further protect against picking hyper-parameters that just happen to work really well on the split you made between training and test. Generally this process is then repeated n times to determine which mtry value works best overall and then retraining a model on the entire set of training data the model was supplied with.


**Step 3 Model Validation**
This final step is where the test dataset comes into play. During this step you will take the final model from training and use it to make classifications (for categorical variables) or regressions (for continuous variables) on the hold out test set. This will allow you to determine how well you can expect your model to work on data that it has never come across before. This is important when reporting things such as how well your model can predict disease outcome.


## Running the pipeline yourself
This section will go through how to run the Random Forest pipeline on a dataset that can be found [here](https://www.dropbox.com/s/qnt84fesee5cqe1/RF_data.tar.gz?dl=1). This dataset was published in [2015 by Singh et al.,](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-015-0109-2) who were interested in looking a differences between healthy individuals and those with enteric infections. 

### Pre-Processing
The first step will be to read in the dataset and cleaning up the data

Set your working directory

    setwd("/Path/to/my/RF_tutorial/")  

Read in the count table of genera and the metadata associated to each sample

    Genus_values <- read.table("edd_singh_genera.tsv",
                           sep="\t", header=T, row.names=1)
    metadata <- read.table("edd_singh.metadata.clean.tsv",
                       sep="\t", header=T, row.names=1)

Lets inspect these tables a bit

    dim(Genus_values)
    [1] 153 283

This means that the genus table has 153 rows and 283 columns. Each column represents a different sample and each row represents a different genus. We will next want to clean up these two tables so that they only include samples that have more than 1000 reads.

    indexs_to_keep <- which(metadata$total_reads >= 1000)
    length(indexs_to_keep)
    [1]  272

In total we have 272 samples that have more than 1000 reads. We will use this list of indexes to subset our original table. 

    clean_Genus_values <- Genus_values[,indexs_to_keep]
    clean_metadata <- metadata[indexs_to_keep,]
    dim(clean_Genus_values)
    [1] 153 272
    dim(clean_metadata)
    [1] 272  10
    rownames(clean_metadata) <- gsub("-","\\.",rownames(clean_metadata))
    all.equal(colnames(clean_Genus_values), rownames(clean_metadata))
    [1]  TRUE

Great - the dimensions still match up and so do the row names.
Now that this is complete the next step we will want to take is to remove genera that are "rare" meaning those that are only found in a small number of the total samples. To do this we will need to run the follow lines of code to load in our remove rare feature function:

    remove_rare <- function( table , cutoff_pro ) {
      row2keep <- c()
      cutoff <- ceiling( cutoff_pro * ncol(table) )  
      for ( i in 1:nrow(table) ) {
        row_nonzero <- length( which( table[ i , ]  > 0 ) ) 
        if ( row_nonzero > cutoff ) {
          row2keep <- c( row2keep , i)
        }
      }
      return( table [ row2keep , , drop=F ])
    }


This function will remove any rows (genera) that are non-zero in less than some cutoff proportion of samples. For this dataset we set the cutoff proportion to 20% (0.2) (so we will discard Genera that are 0 in 80% or more of the samples). 

    non_rare_genera <- remove_rare(clean_Genus_values, 0.2)
    dim(non_rare_genera)
    [1]  58 272

Removal of rare features using these parameters left us with 58 of the original 153 genera. The next step in our data pre-processing will be to convert our count data into a different representation. Common pre-processing procedures will convert data into Relative abundance, centered log-ratio or even PCA variables (given enough features). In this case we have chosen to convert our count table into centered log-ratio values with a pseudocount of 1. A pseudocount is required since the value of log(0) is undefined! 

    input_features <- data.frame(apply(non_rare_genera +1, 2, function(x) {log(x) - mean(log(x))})) 
    colSums(input_features)


You will notice that all of the colSums add up to very small close to zero 0 numbers a good indication that our above function worked correctly. The RF pipeline from our script expects that samples are rows and microbes are columns so we need need to flip our input_features table.

    input_features <- data.frame(t(input_features))

Finally the last step is to set-up the classes of each sample that we want to predict.

    classes <- factor(ifelse(clean_metadata$DiseaseState=="EDD","Case","Control"), levels=c("Case","Control"))
    clean_metadata$classes <- classes

In this case EDD will represent Case samples of enteric infections and H will represent Control samples.

### Running the pipeline
We now have all the features ready to input into our model as well as the classes those features represent. To run our model we can use the run_rf_classifcation_pipeline() function found in the RF_Utilities.R script in this repository. However, first you will want to setup how many cpu cores you want to run your model training on.

To do this once you will first need to load up the RF_Utilities.R script:

    source('/path/to/this_repo/RF_Utilities.R')

The default number of cores to run on is 1, to change this run the following command where x is the number of cores chosen:

    set_cores(x)

Now that we have set the number of cores we want to use during model training and validation we will set a list of seeds that that our results will be reproducible. 

    set.seed(1995)
    seeds <- sample.int(1000000, 10)

Next we can call the main RandomForest Pipeline:
To get an explanation of each parameter for this function run the following:

    get_rf_results(help=T)
    
    Example of function usage: get_rf_results(feature_table = input_features, classes = clean_metadata$classes, metric='ROC')
    Explanation of each parameter:
    feature_table: The input feature table that you want to use to predict the input to classes. The format of 
    this table should be that rows equal samples and columns equal features (such as abundance of each microbe).
    classes: The classes of each sample that is found in the rows of the feature table. Make sure that the 
    classes order matches the sample order in feature_table.
    metric: This is the metric that you want to evaluate your model with. The default for this is 'ROC' which 
    will evaluate model performance based on AUC of a ROC curve. Other available options are 'PR' which 
    evaluates based on the AUC of a precision recall curve, this is useful for unbalanced class designs.
    sampling: This is used to set the sampling strategy during model training. The default is NULL meaning no
            special sampling will be done and should be used in balance class designs. Options include up- 
            sampling, down-sampling, and smote-sampling.
    repeats: the number of training and test data splits you want to be done. Default: 10
    path: this is the path that you want to save the results of this pipeline to.
    nmtry: is the number of mtry parameters you want to test during model optimization. Default: 3
    ntree: the number of trees you want you model to use. Default: 1001
    nfolds: the number of even folds to split your data into during cross validation. Default: 3
    ncrossrepeats: the number of times you want to repeat cross validation for each data split. Default: 10
    pro: The proportion of data that is used as training data. The other proportion will be used as a test
            /validation dataset. Default: 0.8
    list_of_seeds: A list of random seeds that must be equal to or longer than the number input into repeats.
    help: Set to TRUE in order to see these messages!
    version: set to TRUE to print out the version of this pipeline
    values: set to TRUE to print out the expected results from this function

In general most of this parameters won't need much changing for most models. For robust estimates in accuracy you may want to increase the number of repeats to 100+, however starting at 10 to get a baseline estimate of accuracy is acceptable. 
    
    SAVE_PATH <- "path/to/save/rf/results/"
    rf_results <- get_rf_results(feature_table = input_features, classes = clean_metadata$classes, metric="ROC", sampling=NULL,
                             repeats=10, path=SAVE_PATH, nmtry=4, ntree=1001, nfolds=3,
                             nvalues: set to TRUE to print out the expected results from this 
    functioncrossrepeats = 5, pro = 0.8, list_of_seeds = seeds)

To get an idea of what this function returns we can run the following command:
    
    get_rf_results(values=T)
    This function returns an object with the follow characteristics:
    Object[[1]] contains all the median cross validation AUCS from each data split using the best mtry value
    Object[[2]] contains all the test AUC values from each data split
    Object[[3]] contains all the tested mtry values and the median ROC for each from each data split
    Object[[4]] contains the list of important features from the best model selected from each data split
    Object[[5]] contains each caret Random Forest model from each data split
    This function will also write a csv with cv AUCS and test AUCS, to the given path as well as an RDS file 
    that contains the resulting object from this function.

### Assessing Model Fit
Now that we know what our function is doing lets look at the results. First we will compare cross validation AUCS with test AUCS to get an idea if our model is over fit or not.

    boxplot(rf_results[[1]], rf_results[[2]], names=c("Cross Validation AUC", "Test AUC"))
    
[[images/JTN_RF_Tutorial/cv_v_test.png|width=400px|height=475px]]


We can see that our test/validation AUCs and cross validation AUCS are similar indicating that our model doesn't seem to over fit. We also see that our model's ROC AUC on data that it has never seen before (the test dataset) is rough ~0.95. We can confirm this by running the following:

    mean(rf_results[[2]])
    [1] 0.9505983

This is an extremely good ROC AUC, which indicates that our model is most likely significantly better than random classification. To confirm this we can run a second pipeline that will scramble our class data and run the same Random Forest pipeline. We can then compare AUCS to determine whether or not or model is significantly better than random. 

First we need to generate lists of scrambled data:

    scrambled_classes <- list()
    set.seed(1880)
    for(i in 1:10){
      scrambled_classes[[i]] <- sample(classes)
    }

We can then pass these new scrambled class lists into the get_random_rf_results(). This function takes in the exact same inputs as the get_rf_results() function except that the classes parameter is replaced by the list of scrambled classes that we just made. Not that we suggest in practice to increase the number of scrambled classes and repeats to 100+. But for time reasons we will stick to 10 for this tutorial. 

    rf_random_results <- get_random_rf_results(feature_table = input_features, list_of_scrambles = 
                                               scrambled_classes, metric="ROC", sampling=NULL,
                                               repeats=10, path=SAVE_PATH, nmtry=4, ntree=1001, nfolds=3,
                                               ncrossrepeats = 5, pro = 0.8, list_of_seeds = seeds)


We can now compare our cross validation ROC AUCs between our real classes and when the classes are randomized.
    
    boxplot(rf_results[[1]], rf_random_results[[1]], names=c("Cross Validation ROC AUC Real", "Cross Validation 
           ROC AUC Random"))

[[images/JTN_RF_Tutorial/cv_auc_real_v_random.png|width=400px|height=475px]]

We can see that are model is much better than random and can further test for significance with:

    t.test(rf_results[[1]], rf_random_results[[1]])
	Welch Two Sample t-test
    data:  rf_results[[1]] and rf_random_results[[1]]
    t = 29.496, df = 9.3248, p-value = 1.59e-10
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
    0.4154063 0.4840234
    sample estimates:
    mean of x mean of y 
    0.9474799 0.4977651 

This tells us that our model has a significantly better cross validation AUC when compared to random permutations of the class labels. 

We can also check to see how our test AUCs match up.
    
    boxplot(rf_results[[2]], rf_random_results[[2]], names=c("Test ROC AUC Real", "Test ROC AUC Random"))

[[images/JTN_RF_Tutorial/Test_AUC_real_v_random.png|width=400px|height=475px]]

    t.test(rf_results[[2]], rf_random_results[[2]])
    Welch Two Sample t-test
    data:  rf_results[[2]] and rf_random_results[[2]]
    t = 20.593, df = 12.649, p-value = 4.164e-11
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
    0.3674023 0.4537942
    sample estimates:
    mean of x mean of y 
    0.9505983 0.5400000 

Again we see that our test/validation ROC AUCs are significantly better than random indicating that our model is significantly better than random classification. 

We can further generate a graph a graph showing the ROC curve for data split that we made. This can be done with the following code:

    ROC_plot <- generate_ROC_curve(RF_models = rf_results[[5]], dataset = input_features, labels = clean_metadata ,title = 
    "ROC AUC of Enteric Disease Classifcation")
    ROC_plot

![plot_zoom_png](https://user-images.githubusercontent.com/31660222/61573341-5ed58500-aa83-11e9-87f2-333297d3e8d7.png)

### Feature Importance

One thing that we may be interested in when examining our data is what features are the best predictors of classification. This can be done by taking advantage of the important features data frames returned to us for each data split that we performed. We can inspect the top features from the first data split we did by running the following commands:
   
    split1_impt_feats <- as.data.frame(rf_results[[4]][[1]])
    split1_impt_feats <- split1_impt_feats[order(split1_impt_feats$t1MeanDecreaseAccuracy, decreasing=T),]
    split1_impt_feats[1:1, ]                                                                                                          
                                                 t1Case  t1Control t1MeanDecreaseAccuracy t1MeanDecreaseGini
    ....f__Ruminococcaceae._.g__Clostridium_IV 0.009192336 0.09732973          0.0328612           12.87789
  
                                                                                                                                  
From this we can see that the top feature for data split 1 was Clostridium_IV and when this feature is randomly permuted within the data set it results in a decrease in accuracy of roughly 3.3%. But what about the other data splits???

Well what we can do is combined all the the feature information from each data split and then take the mean value of the decrease in accuracy to determine which features were the most important in all data splits. This helps to avoid identifying features that are only important in one data split due to the way the data was divided. This is fairly simple to do running the following code:

    Total_impt_feats_decrease_in_accuracy <- Calc_mean_accuray_decrease(rf_results[[4]])
    Total_impt_feats_decrease_in_accuracy[1:1, c("Mean", "SD", "Min", "Max")]                                                                                                                    
                        Mean          SD        Min        Max
    ......g__Cronobacter 0.02586557 0.004608841 0.01543898 0.03131443
  

This tells us that the most important feature overall from all of the data splits is actually Cronobacter! If we examine the table a bit more we will notice that Clostridium_IV is actually the third most important

    Total_impt_feats_decrease_in_accuarcy[1:3, c("Mean", "SD", "Min","Max")]                                                                                 
                                                 Mean          SD        Min        Max
    ....g__Cronobacter                      0.02586557 0.004608841 0.01543898 0.03131443
    .....f__Enterobacteriaceae._.g__        0.02123790 0.006075840 0.01235502 0.03257328
    .....g__Clostridium_IV                  0.02118547 0.007857878 0.01254713 0.03643650     

    
As we can see they are all fairly close so there wasn't one feature that was a silver bullet in this case. This is the end to the classification tutorial the next section will go over using microbiome data to predict a continuous metadata using regression. 


## Random Forest Regression

The regression tutorial will be created soon! It follows a fairly similar idea as classification. The code to run the pipeline is already included in the RF_Utilities.R script, which you may look at and play around with if you would like.



