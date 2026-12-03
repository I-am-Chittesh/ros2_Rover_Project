## Choose the latest LTS version and install for smooth experience 

1. Update WSL
```
wsl --update
wsl --version
```
2. This is for installation in custom location. Remove location tag for default path installation. 
```
wsl --install Ubuntu-24.04 --location <location>
```
3. Check nd run
```
wsl -l -v
dir <location>
```
If you have multiple distros use the set default command.
```
wsl --set-default <version>
```
4. Finally run update and upgrade
```
sudo apt update && sudo apt upgrade
```


