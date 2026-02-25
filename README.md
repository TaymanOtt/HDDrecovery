## Overview/Introduction
I needed to recover data from an unmountable HDD. 
## Project Details

#### Cloned drive
#### Tried to restore cloned drive
#### Pulled raw data off drive
#### Organized raw data

## Technical Deep Dive
First I started off by cloning the failing drive to a working one to prevent further degradation of the failing drive. To do this I used the gnu ddrescue tool. The cloned drive could not be repaired with fsck. The drive was listed as NTFS and ntfsfix failed on Linux so I switched to a Windows machine to try chkdsk wich also failed. 
I switched back to linux to use testdisk which showed that the MFT and the MFT mirror were the only corrupted bits on the whole drive. The only option left was to get another drive and use photorec to pull the data in an unorganized form from the drive. I let this run overnight and in the morning I was able to organize the extracted files by filetype. 
## Challenges and Solutions
When photorec is used, the data pulled from the disk is extremely disorganized and there are duplicates and junk data pulled as well. Nothing has a name to indicate what it actually is, you have to go off of file extensions and exif data. 
## Lessons Learned
I learned how to use several hard drive repair tools like fsck, testdisk and chkdsk. I also learned that while it is not ideal, photorec can be very effective at salvaging data from an unusable drive. 
## Improvements and Future Work
I'm working on an agentic AI application that can go through extracted data, to organize and rename it. Sorting by filetype worked but it would be nice to have something that could automatically recognize a thumbnail or album cover image and sort it away from regular photographs. 