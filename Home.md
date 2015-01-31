# Welcome to the simdist wiki

This is a really short quick guide to a really short app called simdist. The purpose of the App is to read a distribution from an ASCII file (actually numpy binary [npy] should be ok too) and transform it to a target distribution of choice (these target distributions are stored within Base folder in simdist distribution). After the transformation is done the user can export it's original data with a plus column for the variable transformed.

## First glance

This is what you'll see when opening simdist. You get two buttons (import and export) and two widgets in a toolbar (combobox for strings, spinbox for numbers). If you change the the name in the combobox the plot will give you a different distribution (red line). This is the target distribution (we'll see later how can you use your own target distribution). At this point is all you have and all you need to understand.

![simdist](https://github.com/armatita/simdist/blob/master/ART/combobox.png)


## Import data

If you press the first button (green archive) a FileDialog will open. With this dialog you can choose the file (numeric data disposed in columns) which has the variable you want to transform.

![simdist](https://github.com/armatita/simdist/blob/master/ART/importfile.png)

Once the file is selected the software will import the data inside automatically and produce two new lines in the plot area (blue and yellow). The blue line represents the real distribution of the variable. The yellow line is the transformation (happens automatically) of that distribution into the target one. Obviously if the initial distribution is very different from the target one this can get you into trouble but remember this was made to transform a distribution of copper into another! The difference is not supposed to be big. Anyway if anything is OK than the yellow line should be over the red or close to it.

![simdist](https://github.com/armatita/simdist/blob/master/ART/mode1.png)

## Selecting the variable

The file you've imported can have many variables inside (each on it's own column) so you'll have to specify the column you want to transform. That's why the spinbox (number chooser on the toolbox) is there. Just put the number of the right column there and the plot area will be automatically updated.

![simdist](https://github.com/armatita/simdist/blob/master/ART/mode2.png)

The image above shows a real case study. Notice the blue line (real distribution) is very similar to the red (that is not visible but is the target distribution). This particular case was so efficient the yellow line is completely over the red and the transformation complete.

## Exporting your data

After you've done the transformation you want don't change any of the other parameters in the combobox and spinbox since "simdist" is automatically calculating a new transformation over the previous one every time one of these parameters are changed. At this point you'll probably want to export your data to file so just press the disk button in the toolbar and a FileDialog will appear. Select or write the name of the file in which you want to save the data and press OK (or whatever appears as OK in the FileDialog).

![simdist](https://github.com/armatita/simdist/blob/master/ART/finishup.png)

Now you should have a new file very similar to the one you've imported but with an extra column. The extra column is the transformed variable.

## Target distribution: what and how?

A target distribution is actually a file with 2 columns and 101 rows. The first column goes from 0 to 100 (minimum to maximum as percentile). The second column gives the actual target distribution. Notice that if the first column in percentile from 0 to 100 (so 0,1,2,3,...,98,99,100) than the second column is sorted from minimum to maximum (it would be weird for percentile 50 be less than percentile 20 right?!). So here's what a target distribution file would look like if you opened it in a text editor (notepad++ for example):

     0.000      0.700
     1.000      0.730
     2.000      0.770
     3.000      0.827
     4.000      0.860
      ...        ...
    97.000     19.843
    98.000     21.835
    99.000     25.377
    100.000    38.230

So if you want to produce a target distribution just follow the same rules and put it inside the Base folder on your "simdist" distribution. The combobox will show the name of all files in the base folder and read them whenever the user select them in the combobox (so make sure all that's in Base folder is a target distribution file). That's it!

