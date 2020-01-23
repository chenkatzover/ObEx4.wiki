kml is a way to save the diraction of the robots ,and than we can show it on google earth!

KML_Logger(int level)
structor that get the game level and make new kml

private void KML_Start()
starting build the kml 
private void KML_node()
add the node icon to KML

private void KML_Fruit()
add the node icon and to KML

private void KML_Robot()
add the robot icon and location to KML

void Place_Mark(String style, String location)
add the location of the elements (fruits, robots, nodes) to the kml

void KML_Stop()
add the final lines to end the kml

private void SaveFile()
save the kml as a file the computer

public void UploadKMLfile(game_service game)-this func upload all the kml files from the Data folder to the DataBase.

