# **Duckweed Experimental Procedure**

*Updated: January 2023*

## <span class="underline">Experimental Setup</span>

Duckweed is to be transferred in the laminar flow room (use lab key to open the door). Gloves are required to avoid contamination. Duckweed experiments run along with the aphid experiments in the incubators (same set up and end time for each run).

1.  For the flow hood, turn on the light (red power button) and the fan (black turbine) to start the laminar flow.

2.  Use ethanol to wipe the counter in the laminar flow room with paper towel.

3.  Fill the glass alcohol burner with ethanol if low.

4.  Pour \~10 mL of the growth medium Hoglands solution (in the large fridge) with a graduated cylinder into small jars or petri dishes (3 replicate jars per incubator treatment).

5.  Light the alcohol burner with a flame lighter and sterilize the titanium loop. Note that the due to the active air flow, the flame will bend away from the wall (i.e. towards you) so be careful!

    -   Sterilization - place the loop in the flame from the glass alcohol burner above the wick, then remove when the loop glows red. The loop should cool after \~1-2 seconds.

6.  Place 4 individual, mature duckweed fronds with the titanium loop into each treatment jar. In between transfers, sterilize the loop each time.

7.  Place Parafilm over the replicate jars to completely cover them, and label the jars with the incubator number and replicate number (eg., 2.1, 2.2, and 2.3). 

8.  Place treatment jars into their corresponding incubator.

9.  Hope the incubators work properly without distractions.

## Experiment End Procedure

a. After 120h, stop incubators
(follow printed guidelines, close to computer)

b. Save protocol files here: https://github.com/Cuddington-Lab/thermal-experiments/tree/main/autocorrelation/

c. Perform duckweed and aphid counts (blue notebook)

e. Take pictures (1 picture for each replicate) using ruler and black background paper, and save them here: https://drive.google.com/drive/folders/1JTaIjlYubo7RZsXuzb6pdfUVL1ZB2vBW

f. Place fronds on labeled filter paper for drying (1 paper for each incubator; label them the same as the petri dishes)

g. Re-label petri dishes with "R2" instead of "R1" (as this is the 2nd time the nutritional media is being used; repeat this process up to "R3"; after that, media should be discarded, and petri dishes should be washed for reuse)

h. Place petri dishes and trays back in incubators 

k. Place fronds on labeled filter paper for drying (1 paper for each incubator)

l. Discard field duckweed nutritional media on appropriate bottle (small fridge)

m. Place filter papers in between 2 glass petri dishes and dry for 24h at 60C

n. Update metafile with measurements: https://github.com/Cuddington-Lab/thermal-experiments/blob/main/metafile_autocorrelation_2022-2023.csv

o. Wash dirty recipients

10. Data validation
* Confirm that temperature data was recorded (excel file)
* Add the respective excel protocol files to a new folder and name it
* Run the cat_stat's code to generate the categorizations (cat_1 and cat_1_4), and standard deviations for each incubator
* Note: Cat_1 is the code to determine the categorization (i.e., determining positive or negative slope) of the temperature sequence based on the entire overall temperature sequence, whereas cat_1_4 is code to determine the categorization based on the temperatures ocurring in the first quarter of the temperature sequence. The categorizations determined using these two different methods are often opposite of each other.
* Open each protocol file and plot the time vs temperature to visual identify any significant gaps present. If there are large gaps (>5h), determine the actual length. Key in "y" and gap size in appropriate columns. If no gaps present, key in "n" and keep the gap_size column blank
* Update the metafile and aphid spreadsheet with the experimental data, categorization for cat_1 and cat_1_4, and the set vs actual: mean, standard deviation and autocorrelation, and lastly the gap info
## <span class="underline">Population Maintenance</span>
