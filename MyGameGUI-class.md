 This class represent a game and the functions allows you to open a new game,play the game manual
 or auto and get information about the game. 

private void initWindow()-create a new game window 

private void openWindowId ()-open a window that ask the user ID

private void setMenuBar()- set a menu bar in the jframe.

private void setImage ()-set the robots and fruits images at the game.

public Point3D setLocation (double x , double y)-
param x-pos
param y-pos
return the scale of this points by the Jframe.

public void paint(Graphics g)-This func call to all paint functions.

private void paint_time (Graphics g)-paint on the jframe window -time to end,moves and score.

private void setPointsLoc()- scaled the locations to the jframe window size.

private void paint_graph(Graphics g)- paint the graph in the jframe.

private void paint_robots(Graphics g)- paint the robots on the graph.

private void paint_fruits(Graphics g)- paint the fruits on the graph.

private void openWindowGraph ()-open a window that ask a Graph number from the user.

private void init_Graph()- update the graph fron the game server.

private void init_Fruits ()- update the fruits fron the game server.

private void init_Robots ()- update the robots fron the game server.

public void mousePressed(MouseEvent arg0)- locate the robots at the moment the user press the mouse. and also move the robots to different nodes when the user plays manual game.

public void mouseReleased(MouseEvent arg0)- starts the game the moment the user finished locate all the robots.

private void runGameAuto ()- running the automatic game.

private void moveRobotAuto ()- update the robots changes in the auto game.

private void runGameManual ()- running the manual game.

private int timeSleep ()-this fucn sets for the threads how much to sleep.

public void moveRobot()- update the robots changes in the manual game.

private void updateRobots (List game_move)- update the robot list.

private void updateFruit ()- update the fruits list.

public void actionPerformed(ActionEvent e)-identify the user mouse clicked and action by it