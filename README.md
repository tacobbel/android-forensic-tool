# Overview
This project was developed as a part of my bachelor's thesis on Forensic analysis automation for mobile devices with Android operating system. The full thesis, including all additional details and documents, is available at: https://opac.crzp.sk/?fn=detailBiblioFormChildUCMH1&sid=9EB7DDC054CB7EBFE672D8EAFF98&seo=CRZP-detail-kniha

The goal of this project is to make the process of forensic analysis faster and easier. We focused on analysis of Android operating system, where we further studied different groups of forensic artifacts. For the purposes of the bachelor's thesis, the following artifacts were selected and used for analysis in our project: *build.prop, packages.xml, accounts.db, wpa_supplicant.conf, uiderrors.txt*. Since these artifacts are to be found in system and data partition, it is restricted by mount_image_partition.sh to mount these partitions only based on their name. 
However, the project is designed in such a way that it can be easily extended with other partitions and artifacts.

# Requirements
- Python 3
- Linux or Windows workstation

# Workfflow
<img width="1920" height="1080" alt="Workflow" src="https://github.com/user-attachments/assets/3e96a749-346e-4fc5-9001-29d1d732a616" />

# How to run
