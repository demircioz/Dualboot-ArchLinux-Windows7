# 💻 Dual Boot Workstation Setup - Arch Linux & Windows 7 (GRUB)

> Complete installation and configuration guide for a dual-boot workstation using **Arch Linux** and **Windows 7 Enterprise**, managed with **GRUB**.

---

## 📖 Table of Contents

* [Introduction](#introduction)
* [Project Overview](#project-overview)
* [Main Objectives](#main-objectives)
* [Installation Steps](#installation-steps)
* [System Configuration](#system-configuration)
* [Tools & Technologies](#tools--technologies)
* [Authors](#authors)

---

<a id="introduction"></a>

## 🪶 Introduction

This project was carried out as part of the **BUT1 Computer Science program (2024)** at the **IUT of Fontainebleau (UPEC)**.

The goal was to install and configure a professional workstation in **dual boot**, combining:

* 🪟 **Windows 7 Enterprise**
* 🐧 **Arch Linux**
* ⚙️ **GRUB bootloader**

The system was deployed in a virtualized environment and fully configured for office, development, networking, and printing use. :contentReference[oaicite:0]{index=0}

---

<a id="project-overview"></a>

## 🏗️ Project Overview

The workstation setup included:

* Disk partitioning and EFI boot preparation
* Windows 7 installation with VirtIO drivers
* Arch Linux manual installation
* GRUB dual boot integration
* Network configuration on both systems
* User account management
* Graphical environment installation (**XFCE4**)
* Office and productivity software setup
* Printer installation on both OS environments :contentReference[oaicite:1]{index=1}

---

<a id="main-objectives"></a>

## 🎯 Main Objectives

### 🪟 Windows Environment

* Administrator and standard user account creation
* Firefox installation as default browser
* Adobe Acrobat Reader installation
* LibreOffice installation
* Network printer setup via TCP/IP port

### 🐧 Arch Linux Environment

* Manual partition mounting and filesystem creation
* Base system installation with `pacstrap`
* Locale and keyboard configuration (French AZERTY)
* Network setup with `netctl` and `dhcpcd`
* GRUB EFI installation
* XFCE4 graphical desktop installation
* Cups printer service configuration
* Installation of Firefox, LibreOffice, Bluefish, Okular, Evince

### 🔐 Administration

* Root password setup
* User/group management (`alice`, `bob`)
* Persistent bootloader configuration
* Secure system separation between both OS environments :contentReference[oaicite:2]{index=2}

---

<a id="installation-steps"></a>

## ⚙️ Installation Steps

### 1️⃣ Disk Partitioning

The 50 GB disk was manually partitioned into:

| Partition | Size | Type |
|----------|------|------|
| EFI | 512 MB | Boot / GRUB |
| Linux Root | 10 GB | Arch Linux |
| Linux Home | 5 GB | Home Partition |
| Remaining Space | Unallocated | Windows 7 |

Tools used:

```bash
fdisk -l
lsblk -p
cgdisk /dev/vda
````



---

### 2️⃣ Windows 7 Installation

* Custom installation in unallocated space
* VirtIO SCSI drivers loaded manually
* Admin account configured
* Network drivers installed after setup

---

### 3️⃣ Arch Linux Installation

Main commands used:

```bash
mkfs.ext4 /dev/vda2
mkfs.ext4 /dev/vda3
mount /dev/vda2 /mnt
mount /dev/vda3 /mnt/home
pacstrap /mnt base linux linux-firmware dhcpcd netctl
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```



---

### 4️⃣ GRUB Dual Boot Setup

EFI mounting:

```bash
mkdir /esp
mount /dev/vda1 /esp
```

GRUB installation:

```bash
grub-install --target=x86_64-efi --efi-directory=/esp --boot-directory=/esp --bootloader-id=arch_grub
grub-mkconfig -o /esp/grub/grub.cfg
```



---

<a id="system-configuration"></a>

## 🛠️ System Configuration

### 🌐 Network

Arch Linux networking configured with:

```bash
netctl start ethernet-dhcp
netctl enable ethernet-dhcp
systemctl start dhcpcd
systemctl enable dhcpcd
```



### 🖥️ Desktop Environment

XFCE4 installation:

```bash
pacman -S xorg xfce4 xfce4-goodies lightdm lightdm-gtk-greeter
systemctl enable lightdm
systemctl start lightdm
```



### 🖨️ Printing

Printer configured through:

* Windows TCP/IP printer manager
* Linux **CUPS** web interface (`localhost:631`)

### 👥 Users

Created users:

* `alice` → developers group
* `bob` → sales group

```bash
groupadd developpeurs
groupadd commerciaux
useradd -mG developpeurs alice
useradd -mG commerciaux bob
```



---

<a id="tools--technologies"></a>

## 🧰 Tools & Technologies

* **Arch Linux**
* **Windows 7 Enterprise**
* **GRUB**
* **XFCE4**
* **CUPS**
* **Pacman**
* **Netctl / DHCP**
* **LibreOffice**
* **Firefox**
* **QEMU / Proxmox Virtualization** 

---

<a id="authors"></a>

## 👨‍💻 Authors

* Canpolat DEMIRCI-ÖZMEN
* Théo ANASTASIO

**Group 3 - BUT1 Computer Science 2024**
**UPEC - IUT of Fontainebleau** 

---

## ✅ Final Result

A fully operational professional workstation with:

✔️ Dual boot Windows / Linux
✔️ Office environment
✔️ Development tools
✔️ Networking configured
✔️ Printer ready
✔️ User management completed
✔️ Graphical desktop environment installed

---

