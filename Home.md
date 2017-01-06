Welcome to the Color_correction wiki!

This python module is developed for color card detection and color correction. 
Card detection is achieved using template matching. 
After card is detected, RGB values of the actual card are extracted and then a mapping from actual RGB to true RGB values are obtained. If the error of this mapping is acceptable, the mapping is also applied on the image and the corrected image is written into file.

The main function is "run_color_correction.py", which has a number of mandatory and optional inputs as follows:

   Mandatory inputs:
       - a folder containing images 
       - a card template 
       - an output folder
   Optional inputs for:
       - handling vertical color cards
       - specifying number of cores
       - specifying rotation range
       - specifying scale range
       - enabling fast mode by giving card coordinates
       - modifying output file name
       - writing logs

These inputs and options are passed via the command-line interface and are well described in the examples provided in "test_scenarios.txt"