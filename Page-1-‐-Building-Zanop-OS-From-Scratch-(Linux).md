# Page 1
## Building Zanop OS From Scratch

## Getting Started
What you will need for this compilation:
- Clang++
- xorriso
- nasm
- make
- git (to clone the repo)
- ld
- 100mb of Space (the repo is 75.71 MB)
- USB Drive with at least 20MB of Space

## Step 1: Cloning the Repo
- Go to <https://github.com/Zanop-Technologies/zanop-kernel>.
<img width="1365" height="635" alt="image" src="https://github.com/user-attachments/assets/a623a492-0d31-4212-bf18-b03a5aaf54fb" />

- Click the `Code` button.
<img width="1365" height="635" alt="image" src="https://github.com/user-attachments/assets/acc0194b-5664-4fe0-840d-5bfe6227bd2b" />

- Copy the link.
<img width="1365" height="635" alt="image" src="https://github.com/user-attachments/assets/73d4428a-7cea-44d6-b539-05c376d236f5" />

## Step 2: Go to Your Terminal
- Go to your Terminal. (This tutorial uses Debian as base OS, so we will make Windows and Mac compatible versions.)
<img width="1365" height="43" alt="image" src="https://github.com/user-attachments/assets/3e5502cd-9ccb-437a-a2ab-8ad712680bb2" />

- Open your terminal.
<img width="1365" height="719" alt="image" src="https://github.com/user-attachments/assets/ea1f3195-ebbb-41d0-ad43-780137fce487" />

- Type this command to clone this kernel:
```bash
git clone https://github.com/Zanop-Technologies/zanop-kernel
```
 - If you haven't installed git yet:

  **Debian/Ubuntu:**
  ```bash
  sudo apt update -y
  sudo apt install git -y
  ``` 
  
  **Fedora/Red Hat:**
  ```bash
  sudo dnf update
  sudo dnf install git
  ```
  
  **Arch:**
  ```bash
  sudo pacman -Syu
  sudo pacman -S git
  ```
Now, when typing this command, we can clone the kernel first:
<img width="1365" height="719" alt="image" src="https://github.com/user-attachments/assets/0f76e955-9212-4ac5-acfd-fd375cd910ab" />

- Clone the desktop os repo:
```bash
git clone https://github.com/Zanop-Technologies/zanop-desktop-os
```
<img width="1365" height="714" alt="image" src="https://github.com/user-attachments/assets/b0e295a5-9d1e-4c55-aebc-71bcfc1da562" />

## Procedure to the Next Page
Proceed to the next page by going back to the wiki and looking for Page 2.


