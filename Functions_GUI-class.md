**g**raphical **u**ser **i**nterface (GUI) is a form of user interface that allows users to interact with electronic devices through graphical icons and audio indicator.

for more information please click here [GUI - wikipedia](https://en.wikipedia.org/wiki/Graphical_user_interface)

Our class represents a set of functions which can be seen in  2D graph using GUI window.

	/**
	 * Init a new collection of functions from a file
	 * @param file - the file name
	 * @throws IOException if the file does not exists of unreadable (wrong format)
	 */
	public void initFromFile(String file) throws IOException;
/**
 * 
 * @param file - the file name
 * @throws IOException if the file is not writable
 */
	public void saveToFile(String file) throws IOException;
/**
 * Draws all the functions in the collection in a GUI window using the
 * given parameters for the GUI window and the range & resolution
 * @param width - the width of the window - in pixels
 * @param height - the height of the window - in pixels
 * @param rx - the range of the horizontal axis
 * @param ry - the range of the vertical axis
 * @param resolution - the number of samples with in rx: the X_step = rx/resulution
 */
	public void drawFunctions(int width, int height, Range rx, Range ry, int resolution);
/**
 * Draws all the functions in the collection in a GUI window using the given JSON file
 * @param json_file - the file with all the parameters for the GUI window. 
 * Note: if the file id not readable or in wrong format should use default values. 
 */
	public void drawFunctions(String json_file);


![](https://ibb.co/9VWHHRt)