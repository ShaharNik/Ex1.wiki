**G**raphical **U**ser **I**nterface (GUI) is a form of user interface that allows users to interact with electronic devices through graphical icons and audio indicator.

for more information please click here [GUI - wikipedia](https://en.wikipedia.org/wiki/Graphical_user_interface)

Our class represents a set of functions which can be seen in  2D graph using GUI window.

                                       Functions_GUI functions:

1) **drawFunctions**(String json_file)  JSON file is the input, the function will read the information from it, 
such as:  width, height, ,Range_x, Range_y and Resolution . 
Defalut parameters for missing information items should be:
  Width = 1000 , Height=600 , Resolution = 200 , Range_X = {-10,1} , Range_Y = {-5,15}

2) **drawFunctions**(int width, int height, Range rx, Range ry, int resolution)-
 The function will bulid a new JFrame with the input parameters and draw x&y axes on the square table,
 after it you will see the set of functions painted with a random color.

3) **saveToFile**(String file) - gets String path as the input, and generate/override a file which has functions in it 
such as:  f(x)= div(plus(4.7*x^4+4.6,0.1*x^5+19.0*x^1+25.0),4.7*x^4+4.6).
 
4) **initFromFile**(String file) -  gets String path as the input, should read valid Strings functions in the file and Build from it a new Functions_GUI.

[function](![GUI_Draw_Graph_Of_Math_Function](https://user-images.githubusercontent.com/57177424/70717952-0768d780-1cf8-11ea-977c-55d3bc204490.jpg))

