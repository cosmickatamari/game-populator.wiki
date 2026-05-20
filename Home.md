Game Populator is a PowerShell based utility for preparing and copying game libraries tailored to the MiSTer environment. The idea behind this project was really just a more simple way for me to not have to manually copy files from multiple sources whenever preparing a drive (SMB share) for the MiSTer environment. 

After going through all the public console cores, I believe that everything possible is here to configure. If there is a new public released console, the repository will be updated. Additionally, if there is a public console or feature set that isn't included, let me know so that it can be possibly added.


It supports:
* Extract and copy sets for archive based collections.
* Optional destination side zip creation for non-optical cores.
* Region organization and destination cleanup.
* Interactive single system and fully custom runs.
* Config validation, source reachability checks, and resume/checkpoint support.

Requirements
* Windows with PowerShell 7.6.1.
* [7-Zip](https://www.7-zip.org/) 26.00 installed.
* Read access to your source game folders (local and/or SMB).
* Write access to destination and temp folders.