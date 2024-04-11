There are multiple manners in which the environment\_template system can be utilised.

## 1. Run as ROS2 Pkg 📦

### Download
If used within a ROS2 workspace, the repository can be either cloned into the workspace or it can be installed with apt.

#### GIT Clone

```sh
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src/
git clone -b {environment_name} https://github.com/LCAS/environment_template.git
colcon build --merge-install --packages-select environment_template
```

#### APT install

```sh
sudo sh -c 'echo "deb http://lcas.lincoln.ac.uk/ubuntu/main $(lsb_release -sc) main" > /etc/apt/sources.list.d/lcas-latest.list'
sudo apt-get install lcas_environments_{environment_name}
```

### Access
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

---

## 2. Reference through Folder 📂

### Download
#### via Git
1. Navigate to your desired folder
```
git clone -b {environment_name} https://github.com/LCAS/environment_template.git
```

#### via ZIP

1. Go to: `https://github.com/LCAS/environment_template/tree/{environment_name}`
2. Click on the green `<> Code` button.
3. Click on `Download ZIP` and save to your desired folder.
4. Navigate to the folder and extract the zipped contents.

### Access

#### via environment.sh
```
source environment.sh
```

#### via filepath
```
filepath
```



---

## 3. WGet Direct Files 🌐

1. Identify the environment branch you with to access.

2. A full list is available on the [Wiki](https://github.com/LCAS/environment_template/wiki)

3. Navigate to the correct branch on the github repository, i.e.: `https://github.com/LCAS/environment_template/tree/urban-usa-ca-la-shorline-aquatic-park`

4. Identify the file you with to access and navigate to its directory, i.e.: `config/topological/network_autogen.tmap2.yaml`

5. Open the file, and locate and click the `Raw` button.

6. Copy the link of the opened page, (beginning with `https://raw.githubusercontent.com`)

7. Within your system, use tools such as wget to automatically pull the latest map version from this link, i.e:

```sh
export maps_directory = '~/Downloads/maps'
export branch_name = 'urban-usa-ca-la-shorline-aquatic-park'
export config_filepath = 'config/topological/network_autogen.tmap2.yaml'
wget -P maps_directory https://raw.githubusercontent.com/LCAS/environment_template/$branch/$config_filepath
```

Note:
For private templates, this link associated with the file will be different for each subsequent page.
If you require a private template, follow the advice on [PrivateTemplates](https://github.com/LCAS/environment_template/wiki)



