#[Lab02 LiDAR Driver](https://github.com/CPSinSYSU/SHCD2017/wiki/02_LiDAR-Driver) 
##Run the project
###Install dependencies
* GLUT&OPENGL
```
sudo apt -get install build- essential 
sudo apt -get install libgl1 -mesa -dev 
sudo apt -get install libglu1 -mesa -dev
sudo apt -get install freeglut3 -dev
```

* glib
```
sudo apt-get install libglib2.0-dev 
```


###Build the project using CMake
```
cd ${your_project_directory}
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=`pwd`/../ ..
make
make install
```


###Run
* Run 
```
cd bin
sudo chmod u+x run.sh 
./run.sh
```
*Make sure files **run.sh** and **config.ini**  is in **bin** folder, otherwise you should copy it from the project directory first.*
*Then Ctrl+Alt+T to start **a new terminal**:*
```
cd ${your_project_directory}/pcap
python relay_pcap.py Vel_32_WRC_cone.pcap
```
