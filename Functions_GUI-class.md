1) **drawFunctions**(String json_file)  JSON file is the input, the function will read the information from it, 
such as:  width, height, ,Range_x, Range_y and Resolution . 
Defalut parameters for missing information items should be:
  Width = 1000 , Height=600 , Resolution = 200 , Range_X = {-10,1} , Range_Y = {-5,15}

2) **drawFunctions**(int width, int height, Range rx, Range ry, int resolution)- The function will bulid a new JFrame with the input parameters and draw x&y axes and the squares panel than it will draw all the functions in the collection with a random generated color, it will also write into console the Color used and the function. 

3) **saveToFile**(String file) - with a given String path to a file, it will create or override a file given and write into the file each function in a separate line in the format of: f(x) = "some sort of a function"

 
4) **initFromFile**(String file) - with a given String path to a file , it will read the file in the following format: each line will start reading the fucntion when it finds a f(x): f(x)= "some sort of a fucntion" or if f(x) is not present it will read the whole line therfor it should have a valid form of a function. The method initFromFile will read each line and add it to the collection of function. the function should be a valid form of a function.