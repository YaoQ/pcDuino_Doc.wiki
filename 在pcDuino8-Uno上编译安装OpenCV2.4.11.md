本文档用于介绍pcDuino8 Uno(Ubuntu 14.04)上如何编译安装openCV 2.4.11。

####
`sudo apt-get install update`
####安装需要的库
1.`sudo apt-get install python-pygame python-scipy python-numpy`

2. `sudo apt-get install python-pip`

3. `sudo pip install virtualenvwrapper`

4. `vim ~/.bashrc` 添加如下语句：
> /usr/local/bin/virtualenvwrapper.sh

5. `source ~/.bashrc`

6. `mkvirtualenv --system-site-packages env`

7.
`wget https://raw.github.com/jayrambhia/Install-OpenCV/master/Ubuntu/2.4/opencv2_4_5.sh
chmod +x opencv2_4_5.sh
./opencv2_4_5.sh`

8. `wget -O OpenCV-2.4.11.zip http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.11/opencv-2.4.11.zip/download`

unzip OpenCv-2.4.11.zip
cd opencv-2.4.11
mkdir build
cd build

unzip OpenCv-2.4.11.zip
cd opencv-2.4.11
mkdir build
cd build


###参考
1. [RasPi + OpenCV = Face Tracking](http://www.instructables.com/id/RasPi-OpenCV-Face-Tracking/?ALLSTEPS)