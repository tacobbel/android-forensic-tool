# Overview
This project was developed as a part of my bachelor's thesis on Forensic analysis automation for mobile devices with Android operating system. The full thesis, including all additional details and documents, is available at: https://opac.crzp.sk/?fn=detailBiblioFormChildUCMH1&sid=9EB7DDC054CB7EBFE672D8EAFF98&seo=CRZP-detail-kniha

The goal of this project is to make the process of forensic analysis faster and easier. We focused on analysis of Android operating system, where we further studied different groups of forensic artifacts. For the purposes of the bachelor's thesis, the following artifacts were selected and used for analysis in our project: *build.prop, packages.xml, accounts.db, wpa_supplicant.conf, uiderrors.txt*. Since these artifacts are to be found in system and data partition, it is restricted by ```mount_image_partition.sh``` to mount these partitions only based on their name. 
However, the project is designed in such a way that it can be easily extended with other partitions and artifacts.

# Requirements
- Python 3
- Linux or Windows workstation

# Workfflow
<img width="1920" height="1080" alt="Workflow" src="https://github.com/user-attachments/assets/3e96a749-346e-4fc5-9001-29d1d732a616" />

# How to run
## Linux
1. Navigate to root directory of the forensic tool ```cd /path/to/android-forensic-tool```

2. Run the ```mount_image_partition``` script with amdin rights ```sudo ./mount_image_partition.sh /image/path.dd /target/directory/path```
    - ```/image/path.dd``` is path to your digital Android image in .dd format
    - ```/target/directory/path``` is path to your directory where partitions will be mounted<br/><br/>
  The script then outputs a list of the available partitions and their sizes, along with their assigned index number.

3. You will be prompted to enter the index number of the partition to be mounted. To mount multiple partitions, the script must be executed separately for each of them.<br/>
*TIP: The largest partition of the Android operating system is usually the data partition, followed by the system partition as the second largest.*

4. Now you have to enter name of the partition. Allowed values by default are: system or data. This name will be used for the subdirectory within the output directory where the partition will be mounted.

5. Run the app using the following prompt: ```python3 -m forensicApp --mount_dir /mount/dir/path --output_dir /output/dir/path```
   - ```/mount/dir/path``` is path to the root directory with subdirectories containing mounted partitions (```target_directory_path``` from step 2)
   - ```/ouput/dir/path``` is path to a directory where you want ouputs from the app to be stored

## Windows
1. Navigate to root directory of the forensic tool ```cd /path/to/android-forensic-tool```<br/><br/>
Since we are not able to mount Android image partitions on a Windows machine, we will be skipping steps 2-4 (from Linux guide) related to mounting of the partitions.<br/><br/>
2. Instead of .dd Android image we will use directory form of Android partitions. Then we can proceed directly to the run of the app using the same command ```python3 -m forensicApp --mount_dir /mount/dir/path --output_dir /output/dir/path```
    - ```/mount/dir/path``` is path to the root directory with subdirectories, each of them representing one partition in firectory form. These subdirectories have to be named according to the partition (system, data, ...)
    - ```/ouput/dir/path``` is path to a directory where you want ouputs from the app to be stored
