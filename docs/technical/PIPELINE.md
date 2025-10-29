## Why this complex?

The rosmaster robot should not be connected to the internet, therefore it resides in its own wifi for connecting and communicating with it.
In order to get code onto the robot, ubuntu/linux laptops are used as "bridges". They are normally connected to the internet and can monitor for changes in the git repo.
If there are changes, they can switch wifi using commands and upload code directly to the robot using login credentials.
Afterwards they change back to the internet accessible wifi.

## How it works
- The ubuntu laptop regularly checks for updates on dev (any new commits)
- If so, it pulls those updates and transfers **only the src directory** to the robot. 
- Finally, it calls the start.sh inside the src dir from the src dir of the robot.

## How to start the pipeline
If you want to manually upload your code (or rerun the start script):
- Go to the root dir of this repo.
- Run the script ```sh ./updates/update.sh```
- *(This does not pull any updates from origin!)*

If you want to download any new commits from GitHub:
- Go to the root dir of this repo.
- Run the script ```sh ./updates/check_update.sh```
- - (If it says there are no updates, try using the updates/update.sh script)
