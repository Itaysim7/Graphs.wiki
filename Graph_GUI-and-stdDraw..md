the classes that draw the graph and his algorithms.
the stdDraw is a familiar class in java that we are not made but we add some function and changes match it to our project.

# Graph_GUI

## functions
### Graph_GUI( graph gr):
a builder. gets a graph, init the gr and ga variables.
look for min and max x and y of the vertex and init the scale of the window and the porporY.
set the graph on the stdDraw and paint the graph .
### main(String[] args):
main function to see an example of the use of this class


***


#the changes in stdDraw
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








