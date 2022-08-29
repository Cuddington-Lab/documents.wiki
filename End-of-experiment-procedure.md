Ending the incubators

When the red line on the temperature sequence graph reaches the 120h mark (indicated by a blue vertical line), the incubator is ended, automatically resetting it to constant 20C. 
For each incubator
1. Click the stop icon (i.e., the red square)
2. Go to file > load tempering profile, then select the corresponding profile name (e.g., Simplelong15_000_10)
3. Go to file > load protocol data, then select the corresponding protocol file name (e.g., e73inc4_15_000_10)
4. Go to file > save protocol data > To report - this should open a window, click to file, this is will generate an excel file of the experiment data, name it using the protocol file name, save
Repeat for all incubators (2-6 usually)

Updating the meta file

The metafile contains the experimental results of the aphids and duckweeds, but also the statistics related to the temperature sequence run in the incubators. This includes:

* Categorization: This is determined as positive or negative (for 0.95 autocorrelation only). Essentially it is the trend or slope of the temperature sequence. If the sequence goes from colder to hotter temperatures, it is positive, and vice versa is negative. There are two categorizations determined for every temperature sequence, cat_1 and cat_1_4. Cat_1 is the categorization based on the entire temperature sequence, whereas cat_1_4 is the categorization based on the first quarter of the sequence. 

* Observed mean vs. Set mean: Every temperature sequence has a mean temperature set when the sequence is generated. The observed mean temperature is the mean calculated from the temperatures the incubator _actually_ was at for the duration of the sequence. 

* Observed stdev vs. Set stdev: Every temperature sequence has a set standard deviation. The observed standard deviation is the standard deviation calculated from the temperatures the incubator _actually_ was at for the duration of the sequence

* Observed autocorrelation vs set autocorrelation: Every temperature sequence has a set autocorrelation (either 0 or 0.95), the closer it is to 1, the higher the degree of autocorrelation. The observed autocorrelation is calculated from the temperatures the incubator _actually_ was at for the duration of the sequence. 

*Gap and Gap length: There have been instances in the past where the incubator would stop recording and outputting the temperature sequence. A gap qualifies as consecutive zeroes for 5h straight or more. 

Procedure
1. Create a new folder and name it something like "current_experiments"
2. Add all the excel files generated from the given experiment to the folder
3. Copy the file path for the folder just created
4. Open cat_stats.R file in RStudio
5. Paste the file path in line 4, in the setwd function
Note: Line 33 is involved in determining the categorization of the sequence. When the variable "l4" is divided by 4, the categorization calculated is cat_1_4. To get cat_1, remove the "/4" in line 33
6. Run line 1, then line 3-5 and 7-9, confirm all the correct files were called by looking in the environment panel
7. Run line 13 to 59, this should generate plots 
8. Run line 61 to 62 - this generates an excel file called cat_stats_PorN.csv that will contain all the elements discussed above for each file given (i.e., set vs obs mean, stdev, autocorrelation, cat, etc). The file will be located in the folder made by you
9. Open the cat_stats_PorN file and copy all the values from columns starting at Program_mean to Obs_ac, and paste in the meta file
10. Copy the categorizations and paste in the cat_1_4 column in the metafile
11. Close cat_stats_PorN file
12. Repeat steps 6 to 9, but remove the "/4" in line 33
12. Open the cat_stats_PorN, the categorization now should be corresponding to the entire sequence, copy and paste in the cat_1 column in the meta file
Note: Files with zero autocorrelation should have N/A as the categorization.

To determine gaps and gap length for a given excel file:
1. Open the excel file
2. Highlight the time and temperature columns (column B and C) and generate a scatter plot
3. Visually analyze the graph to see if it is continuous or if there are noticeable gaps. If there are not, type in "n", to indicate no gaps in the gap column. If there are, type in "y" in the gap column. To determine gap length, note the time at which the gap started and ended and take the difference. If the gap is greater than 24h, count the number of times the gap start time repeats and multiply by 24, then add the remaining hours till the gap ends. 