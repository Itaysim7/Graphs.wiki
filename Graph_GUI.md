The class Graph_GUI draw the graph and his algorithms by stdDraw library.
the stdDraw is a familiar library in java that we have edited some changes and added some function.
The class receives a graph and opens a graphical window and draw inside the window the vertices and the edges in the graph. you can also test the algorithms with this graphical window נy clicking on the type of algorithm you want to execute.  

# Graph_GUI

## functions
### Graph_GUI( graph gr):
a constructor.
The function find the location of the min and max x and y from all the vertices and init the scale of the window.
set the graph on the stdDraw and paint the graph.
### main(String[] args):
main function to see an example of the use of this class
***


example for graph:

![1](https://user-images.githubusercontent.com/46937549/71560210-6efc8200-2a6f-11ea-95d1-c151f788c30a.jpg)
example for is connected window:

![2](https://user-images.githubusercontent.com/46937549/71560215-7b80da80-2a6f-11ea-9de6-5e98e18c729f.jpg)
To check the shortest path on the graph between 2 vertices you should clicking on Algo->shortestpath and  than choose the  2 vertices that you want.
example for shortest path window:

![Untitled-5](https://user-images.githubusercontent.com/46937549/71560219-876c9c80-2a6f-11ea-874b-486076f93875.jpg)
To check the TSP you should clicking on Algo->TSP and choose the vertices that you want,for example if you want to choose vertices 2,3,4 so the gui show you the TSP for 2,3 and after clicking on 4 the gui will show you the tsp for 2,3,4.
example for TSP window:

![Untitled-2](https://user-images.githubusercontent.com/46937549/71560227-c7cc1a80-2a6f-11ea-97b2-25497a8e0277.jpg)


# the changes in stdDraw
## the variables we add:
graph g,
Graph_Algo ga,
double porporY: represent the proportion of y to write the key of the vertex above the vertex.
String window: represent the window we are at right now depend on the menu items that we add so we know what we need to paint.
int srcForShortestPathDist: save the first vertex that we clicked on for the shortest path painting.
int destForShortestPathDist: save the second vertex that we clicked on for the shortest path painting.
final double EPSILON=1: the deviation we let to find the nearest vertex.
List<Integer> targetsForTSP: save the vertices that we clicked on for the TSP painting.

## the functions we add:
### setGraph(graph gr):
init g, ga and porporY.
### paintShortestPathDist(int src,int dest):
paint the shortest path given the source and the destination. 
### paintTSP(List<Integer> targets):
paint the TSP given a list of targets.
### paint():
paint the graph.

## the changes we made:
### in function createMenuBar():
we create new menu that calld "Algo" and has 3 menu items:" is_connected "," shortestPathDist " and " TSP ".
that represents the graph algorithms.
### in function actionPerformed(ActionEvent e):
we add performe for " is_connected "," shortestPathDist " and " TSP ".
the " is_connected " print a text that says if the graph is or isn't connected.
the " shortestPathDist " change the window to be " shortestPathDist " and draw the shortest path by two clicks on two vertex.
the " TSP " change the window to be " TSP " and draw the TSP by clicks on the vertex.
### mouseClicked(MouseEvent arg0):
depends of what window are we at.
if we in the " shortestPathDist " window, find if the clicks are in a vertex and if they are it save to clicks on srcForShortestPathDist and destForShortestPathDist variables and send to the paintShortestPathDist function.
if we in the " TSP " window,find if the clicks are in a vertex and if they are it save to clicks on targetsForTSP variables and send to the paintTSP function.




