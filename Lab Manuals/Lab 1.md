# Lab 1: VM and Git Setup with Scavenger Hunt

**Instructor:** Dr. Siobhan Oca, PhD  
**Staff Engineer:** Evan Kusa  
**Date:** August 29, 2024  
**Course:** Introduction to Robotics and Automation | ECE 383/ME 555 Lab  
**Department:** Thomas Lord Department of Mechanical Engineering and Materials Science  
**University:** Duke University  

---

## Table of Contents

1. [Introduction](#introduction)  
2. [Objectives](#objectives)  
3. [Pre-Lab Preparation](#pre-lab-preparation)  
4. [Equipment and Software](#equipment-and-software)  
5. [Lab Procedure](#lab-procedure)  
   - [VM Setup](#vm-setup)  
   - [Git Setup](#git-setup)  
   - [GitLab Repository Setup](#gitlab-repository-setup)  
   - [ROS2 Installation](#ros2-installation)  
   - [Command Line Practice](#command-line-practice)  
   - [Git Scavenger Hunt](#git-scavenger-hunt)  
6. [Results and Observations](#results-and-observations)  
7. [Analysis and Questions](#analysis-and-questions)  
8. [Conclusion](#conclusion)  
9. [References](#references)  
10. [Appendix: Troubleshooting](#appendix-troubleshooting)

---

## Introduction

This lab introduces you to the computing environment used throughout the course. You'll set up a virtual machine (VM), configure Git for version control, and complete a scavenger hunt to apply Git and command-line skills in a hands-on challenge.

---

## Objectives

### Primary Goal

- Set up your ROS2-capable Linux VM.
- Learn basic shell and Git commands.
- Create and configure a GitLab repository.
- Apply Git concepts in a collaborative scavenger hunt.

### Learning Outcomes

- Launch and connect to a VM using FastX or SSH.
- Install and verify ROS2 functionality.
- Navigate and manipulate files using the command line.
- Create, commit, and push files with Git.
- Explore Git history and branches to uncover hidden information.

---

## Pre-Lab Preparation

### Required Readings

- Chapters 1 & 2 of [Pro Git](https://git-scm.com/book/en/v2)
- Sections 1–10 of [Learning the Shell](http://linuxcommand.org/lc3_learning_the_shell.php)

### Questions to Answer

1. Why is version control important for robotics teams?
2. Which shell commands did you find most useful while setting up your environment?

---

## Equipment and Software

### Hardware

- Internet-connected computer

### Software

- Duke-provided Linux VM
- FastX (GUI remote access)
- Git
- ROS2 (installed via setup script)

---

## Lab Procedure

---

### VM Setup

**1. Reserve your VM**
- Visit [https://vcm.duke.edu](https://vcm.duke.edu) and log in.
- Reserve the ROS VM.

**2. Connect using FastX**
- Download FastX from [software.duke.edu](https://software.duke.edu).
- Add a new connection using your VM hostname and Duke NetID.
- Authenticate to access the remote desktop environment.

**3. Open a terminal**
- Launch from `Applications > Accessories > Terminal`.

**4. Optional: SSH Access**
```bash
ssh your_netid@vm-xx.vm.duke.edu
```

---

### Git Setup

**1. Watch the "Revision Control with Git" video**

**2. Git Questions**
- What is version control?
- Match Git commands to actions:
  - `git add`: Stage a file
  - `git commit`: Save a snapshot
  - `git push`: Share changes
- How to check file status? → `git status`
- How to undo changes to README? → `git checkout -- README`

---

### GitLab Repository Setup

**1. Log in to GitLab**  
[https://gitlab.oit.duke.edu/users/sign_in](https://gitlab.oit.duke.edu/users/sign_in)

**2. Generate and add SSH key**
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```
Paste your public key into GitLab under **Preferences > SSH Keys**.

**3. Create a new project**
- Project name: `[netid]_ROS2intro`
- Visibility: Private
- Initialize with a README

**4. Clone and edit**
```bash
mkdir -p ~/workspaces/ros2_ws/src
cd ~/workspaces/ros2_ws/src
git clone git@gitlab.oit.duke.edu:[netid]/[netid]_ROS2intro.git
cd [netid]_ROS2intro
```

Update `README.md`:
```markdown
# ROS2 Introduction
```

Commit and push:
```bash
git add README.md
git commit -m "Initial commit with README"
git push origin main
```

Take a screenshot of your GitLab repo with the updated README.

---

### ROS2 Installation

**1. System update and prerequisites**
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl gnupg2 lsb-release git
```

**2. Download setup scripts**
```bash
cd ~/workspaces
mkdir ros2_setup && cd ros2_setup
git clone https://gitlab.oit.duke.edu/introtorobotics/ros2-setup.git
cd ros2-setup
chmod +x install_ros2_intro.sh utilities.sh
./install_ros2_intro.sh
./utilities.sh
```

**3. Verify ROS2 installation**
```bash
source ~/.bashrc
ros2 run demo_nodes_cpp talker
# In another terminal:
ros2 run demo_nodes_py listener
```

---

### Command Line Practice

Answer:
- `ls -l`: Long format

Commands:
```bash
cd myros
cp file.txt newfile.txt
mv file.txt oldfile.txt
./myprog > output.txt
ls *.txt
```

---

### Git Scavenger Hunt

**1. Connect to the lab machine**
```bash
ssh student1@192.168.1.101
```

**2. Navigate and read**
```bash
cd ~/labs/lab_1/scavenger_hunt/
cat instructions.txt
```

**3. Use Git commands to find flags**
- `git log`
- `git show`
- `git branch`
- `git checkout`

**4. Submit your findings**
- Commit your notes or discoveries
- Push to your GitLab repo

---

## Results and Observations

You should now have:

- A working VM with ROS2
- A GitLab repo with at least one commit
- Command-line proficiency
- Git scavenger hunt completed

---

## Analysis and Questions

1. What setup issues did you face?
2. How did Git help manage your files?
3. Which Git commands were most useful during the scavenger hunt?
4. How will these skills help in future labs?

---

## Conclusion

### Summary

In this lab, you:

- Set up your VM and Git environment
- Installed ROS2 and verified communication between nodes
- Practiced command-line operations
- Used Git to explore a codebase and recover hidden data

### Future Work

These skills will support all future labs involving:

- ROS2 packages and nodes
- Team-based development
- Code versioning and collaboration

---

## References

- [Pro Git Book](https://git-scm.com/book/en/v2)
- [Learning the Shell](http://linuxcommand.org/lc3_learning_the_shell.php)
- [ROS2 Documentation](https://docs.ros.org/en/iron/index.html)
- [GitLab Docs](https://docs.gitlab.com/)

---

## Appendix: Troubleshooting

| Issue | Solution |
|-------|----------|
| **FastX won’t connect** | Ensure your VM is powered on. Use correct hostname. Try Duke VPN if off-campus. |
| **SSH connection denied** | Check your NetID/hostname. Re-add SSH key. |
| **Git push authentication error** | Confirm your SSH key is in GitLab. Test with `ssh -T git@gitlab.oit.duke.edu`. |
| **ROS2 commands not found** | Run `source ~/.bashrc` or restart your terminal. |
| **Script permission denied** | Use `chmod +x <script.sh>` |