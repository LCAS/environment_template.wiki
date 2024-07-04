## Download
If used within a ROS2 workspace, the repository can be either cloned into the workspace or it can be installed with apt.

#### GIT Clone

```sh
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src/
git clone -b {environment_name} https://github.com/LCAS/environment_template.git --single-branch --depth=1
colcon build --merge-install --packages-select environment_template
```

#### APT install (in progress)

```sh
sudo sh -c 'echo "deb http://lcas.lincoln.ac.uk/ubuntu/main $(lsb_release -sc) main" > /etc/apt/sources.list.d/lcas-latest.list'
sudo apt-get install lcas_environments_{environment_name}
```

## Access

The 
It is recommended to add a direct source to the environment.sh into your ~/.bashrc file.

The files can then be accessed either through sourcing the environment.sh file, or

#### 1.b.i. 
```
source environment.sh
```

#### 1.b.ii. 
```
ros2 pkg --prefix share reference
```
