# Creating the ISO
Continuing, we will `cd` (change directory) into `zanop-kernel/`:
<img width="1365" height="719" alt="image" src="https://github.com/user-attachments/assets/d1b42c50-766a-49c4-8d2f-48f4113e5245" />

Before we proceed, check the following if they are installed:

**Clang**
```bash
clang --version
```

**Assembly**
```bash
nasm --version
```

**Linker**
```bash
ld --version
```

**Make**
```bash
make --version
```

**Xorriso**
```bash
xorriso --version
```

**Grub Mkrescue**
```bash
grub-mkrescue --version
```

If they are not installed:

**Debian/Ubuntu:**
```bash
sudo apt update -y
sudo apt install clang nasm make xorriso ld grub-mkrescue
```

**Fedora/RHEL:**
```bash
sudo dnf update
sudo dnf install clang nasm make xorriso ld grub-mkrescue
```

**Arch:**
```bash 
sudo pacman -Syu
sudo pacman -S clang nasm make xorriso ld grub-mkrescue
```

## Step 3: Making the ISO
Now after you are in the `zanop-kernel/` directory, we must perform a check to verify that these two directories are **sibling directories**:
```bash
cd; ls -la zanop-kernel && ls -la zanop-desktop-os
cd zanop-kernel
```

Assuming you are done doing it, lets make the ISO

## Step 4: Actually Creating the ISO
1. Run `make all`.
<img width="1365" height="711" alt="image" src="https://github.com/user-attachments/assets/cb8aadc7-f838-4084-92fb-73d09c771258" />

**Result:**
<img width="1365" height="392" alt="image" src="https://github.com/user-attachments/assets/12a55fa6-d265-429a-b641-d30a128c841a" />

2. Check the ISO if it is actually there:
```bash
ls -la
```

3. Burn it to a USB:
We will be using CRU (Chromebook Recovery Utility) since this a Chromebook.
  - Open CRU:
    <img width="801" height="545" alt="image" src="https://github.com/user-attachments/assets/8cdccd96-c802-42cb-98fa-f74343fb326e" />
  
  - Go to Settings and Choose "Use Local Image"
    <img width="801" height="545" alt="image" src="https://github.com/user-attachments/assets/470a56e3-6358-44c5-b764-d70aa221534c" />

  - Upload the `zanop.iso`
    



