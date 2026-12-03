## Use Ubuntu 24.04 LTS

1. Set Locale
```
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```
2. Enable required repos
```
sudo apt install software-properties-common
sudo add-apt-repository universe
```
3. Source ros2 jazzy and configure em
```
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```
4. Install dev tools if needed(optional)
```
sudo apt update && sudo apt install ros-dev-tools
```
5. Install the sourced file
```
sudo apt update && sudo apt upgrade
sudo apt install ros-jazzy-desktop
sudo apt install ros-jazzy-base
```

Build the engine and source the setup
