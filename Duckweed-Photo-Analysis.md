This document will describe how to determine the surface of duckweed fronds. This procedure will be done twice per experiment, first on Friday to obtain the initial surface area of the fronds (for each replicate) and on Wednesday to obtain the final surface areas. 

TAKING THE PICTURES
Materials needed (sterilize everything with ethanol)
* Ruler with white tape
* Black disk
* Smart Phone Camera
For each replicate
1. Once a given replicate (not parafilmed) is prepared, place it on the sanitized black disk
2. Place the ruler above the jar, perpendicular to it
3. Turn off the laminar flow room light
4. Take a picture of the duckweed so that each frond is visible and the ruler is as straight as possible in the image. Adjust the laminar flow room light, position of the disk on the bench, and your phone parameters in order to avoid light glares, flashes, discoloration of the fronds (they should have a relatively solid consistent color)
Here is an example of a close to ideal image

Ideal
![image](https://user-images.githubusercontent.com/97474727/165860039-86e6e6ce-cbd5-4dfb-81df-c5ce18ecc52b.png)

5. After taking the picture, edit it in your built in photo editor to add an identifier, for example in the image above I added the text 5.3, to show this is replicate 3 from incubator 5 (you can also get creative and add an identifier some other preferred way, the point is to be able to keep track of the replicates)
6. Add the parafilm and label with pen (e.g., 5.3)

Determining the surface area

Upload all the images into your computer


1. Open ImageJ
2. Drag image onto the ImageJ tab to open picture in the software
3. Go to Image > 8 bit ; the image should turn black and white
4. Select the "straight" line tool 
5. Select a point on the ruler and drag to another point (e.g., 10cm mark to 11cm mark)
6. Go to Analyze > Set scale; In the pop up window set "Known Distance" to the distance you selected with straight tool (e.g., 1 cm) ; set "Unit of Length" to units you are using (e.g., cm), click ok
7. Go to Image > Adjust > Threshold; there will be 2 bars that can be dragged left and right. Play around with these parameters till the fronds in the image are isolated from their surroundings (could be red or gray)
8. Select the "Wand tracing tool"
9. Go to Analyze > Tools > ROI manager
10. Click on a given frond or cluster of fronds, the area of the fronds should have a yellow highlighted perimeter around it
11. Click add in the pop up window
12. Repeat steps 10-11 for as many isolated duckweed fronds there are after manipulating the image in step 7
13. Select the show all labels options in the pop up window
14. Click measure
15. A new pop up window should appear, showing the area of each selection made and added in step 10-11
16. Take a screen shot of the manipulated image next to the measured area results (this is to record the area calculated, so it can be referred to later and updated in meta file)

E.g., 
![image](https://user-images.githubusercontent.com/97474727/165862288-b426a84d-ec7f-49a7-ada5-497c1e41976b.png)

The screen shots can be compiled in a Word/google doc or in Drive, just any way to organize the saved information for retrieval in the future.  

Here is a link to a video that helped me learn this process, I believe the visuals will aid in learning. 
[Determining surface area of leaf in ImageJ](https://www.youtube.com/watch?v=kSSkOmQxdPM&t=176s)

Optional tip (do if necessary)
* Sometimes the pictures don't come out very clean or there are issues with the image where the fronds cannot be isolated as shown in the video tutorial above (usually due to roots of the duckweed poking out from the sides), giving incorrect area values
To deal with this try the following methods
* Open image in a photo editor
* Carefully contour the fronds in black or white colored ink to isolate them from other obstructions in the image (glares, roots, etc)
* Save as a Jpeg
* Use this image in ImageJ to determine the surface area

Sample

Before editing
![image](https://user-images.githubusercontent.com/97474727/165863084-59696227-6fa1-4afa-b1da-78d6ceecab4e.png)

After editing
![image](https://user-images.githubusercontent.com/97474727/165863115-1b5edd5f-bca5-4a5d-9126-2520602e5a3b.png)

This HELPS ALOT in ImageJ afterward!!
![image](https://user-images.githubusercontent.com/97474727/165863237-c82382e9-5683-4ac1-8e18-0f6f36bacc86.png)



