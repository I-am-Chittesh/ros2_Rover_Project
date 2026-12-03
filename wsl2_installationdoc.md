   # WSL2 Installation guide for VS Code

---
### Last updated: 2nd Dec 2026
### (LTS:Ubuntu 24.04(noble))
---

1. I like to install WSL first then select my distro to install so,
```
wsl --install --no-distribution
```
2. Reboot advised if instant reboot not supported

3. Update WSL and install the required distro
```
wsl --update
wsl --set-default-version 2
wsl --version
```

Always go with the most recent LTS when picking distros.
