# Digital Forensic Investigation Report

##  Introduction

This investigation involves the forensic analysis of a disk image provided as part of an academic assessment. The objective is to examine the contents of the image using forensic tools and identify relevant evidence, including system configuration, user activity, and potential suspicious behavior.

##  Methodology

The investigation was conducted following standard digital forensic procedures:

* Evidence acquisition (pre-provided image)
* Verification using hash values
* Examination using forensic tools
* Analysis and interpretation of artifacts
* Reporting findings

Tools used:

* Autopsy
* FTK Imager

##  Hash Verification

The integrity of the forensic image was verified using FTK Imager.

* MD5 Hash: b267fb0cd94645425eee00258d3a9b58
* SHA1 Hash: a1102c70a50768b588225fdcad6efa5d5d57341b
These hash values confirm that the image has not been altered during the investigation process and ensure the reliability of the evidence.

## User Accounts Analysis

The examination of the Users directory revealed multiple user profiles on the system, including BillyBob, Fred Flintstone, James Russell, Jimmy Wilson, and Joe Nameless.

The presence of several user accounts indicates that the system was accessed by multiple individuals. Each user profile represents a separate working environment, potentially containing unique files, browsing history, and application usage.

Among the identified accounts, "Jimmy Wilson" appears to have a significantly higher number of associated files compared to others, suggesting more frequent or extensive usage of the system.

## Email Activity Analysis

Analysis of email artifacts revealed approximately 27 messages exchanged between multiple individuals. The majority of communications involved the email address wilsonjimmy807@gmail.com, indicating that this account was the primary user of the system.

Frequent communication was observed between wilsonjimmy807@gmail.com and other email addresses such as robert.ripoff@gmx.com and jose.badguy@hushmail.com. The subjects of the emails included terms such as "New price list," "Re: new email address," and "Still in business," suggesting ongoing transactional or business-related communication.

The repeated exchange of messages and presence of replies indicate an established communication pattern between these individuals. Additionally, the presence of email attachments suggests potential file sharing activities between the parties.

Based on the frequency and nature of communication, it can be inferred that the user associated with wilsonjimmy807@gmail.com played a central role in these interactions.

The use of multiple email providers, including Gmail, GMX, and Hushmail, may indicate attempts to diversify communication channels, potentially to avoid traceability.

## USB Device Analysis

Analysis of USB device artifacts revealed multiple external storage devices connected to the system, including devices from Kingston Technology, SanDisk Corp., and Lexar Media.

The presence of USB storage devices such as the Kingston DataTraveler and SanDisk Card Reader indicates that external media was frequently used on the system. These devices are commonly associated with file transfer and data storage activities.

The timestamps associated with these connections suggest that external devices were used during periods of active system usage. When correlated with email communication activity, this raises the possibility that files or data discussed in emails may have been transferred using removable storage devices.

The use of multiple USB devices further strengthens the likelihood of repeated data movement between the system and external media.

During the analysis of email messages, several image files with names such as "rabbit," "rat," and "goat" were identified. These images were examined and found to open normally without any visible anomalies or signs of corruption.

The images appear to be standard attachments or embedded content within the emails. No direct evidence of hidden data or steganographic techniques was observed during the examination.

However, the recurring use of similarly themed image names across multiple emails may suggest a pattern in communication or categorization, although no conclusive link to suspicious activity was established.

## Disk Analysis

The forensic image was examined to understand the overall disk structure and partition layout. The analysis revealed that the disk follows a GUID Partition Table (GPT) scheme, which is commonly used in modern systems.

A total of multiple partitions were identified within the disk image, including both allocated and unallocated regions. The presence of a Microsoft Reserved Partition confirms the use of GPT-based partitioning.

The primary partition, identified as the Basic Data Partition, contains the main file system and is likely formatted using NTFS. This partition holds the operating system, user data, and application files.

Additionally, unallocated regions were observed within the disk. These areas do not contain active file system data but may store remnants of deleted or previously existing files, making them relevant for forensic analysis.

## Disk Structure

The disk structure of the forensic image was analyzed using Autopsy to determine its size, sector configuration, and overall layout.

The total size of the disk was identified as 891,298,600 bytes based on the image properties. This value represents the complete storage capacity of the acquired disk image.

The sector size of the disk was determined to be 512 bytes per sector, which is a standard sector size commonly used in traditional storage devices. The sector size defines the smallest unit of data that can be read or written on the disk.

To calculate the total number of sectors on the disk, the total disk size was divided by the sector size:

Number of sectors = 891,298,600 ÷ 512 ≈ 1,741,403 sectors

This calculation provides an approximate count of sectors present on the disk. Understanding the number of sectors is important in forensic analysis as it helps in mapping data locations and identifying areas such as partitions and unallocated space.

These values were derived directly from the forensic image properties within Autopsy, ensuring that the analysis reflects the original disk configuration accurately.

## Partition Analysis

The forensic image was analyzed to identify the partition structure and understand how data is organized within the disk. The analysis revealed multiple partitions, including both allocated and unallocated regions.

Several unallocated partitions were identified, which do not contain active file systems. These regions are significant in forensic investigations as they may contain remnants of deleted or previously existing data.

A Microsoft Reserved Partition was also observed, which is a standard component in GPT-based disk structures. This partition does not store user data and is used internally by the operating system for disk management purposes.

The primary partition identified was the Basic Data Partition. This partition contains the main file system and holds the operating system, user files, and application data. All significant forensic artifacts, including user accounts, email messages, and USB activity, were extracted from this partition.

The partition layout indicates a typical Windows-based system configuration, with a clear separation between system-reserved areas and user-accessible data regions.

## Time Zone Analysis

The time zone of the system was identified through analysis of the forensic image using Autopsy. The system was configured to the Asia/Calcutta time zone, which corresponds to Indian Standard Time (IST).

This information is crucial in digital forensic investigations, as it ensures that all timestamps associated with files, logs, and user activities are interpreted accurately. Correct time zone identification allows investigators to construct a reliable timeline of events.

Indian Standard Time does not observe daylight saving time, which eliminates the need for seasonal time adjustments. Therefore, all recorded timestamps can be considered consistent throughout the analysis.

The time zone information was obtained directly from the system configuration within the forensic image, ensuring that it reflects the original system settings rather than the examiner’s environment.

## Operating System and Software Analysis

The operating system present in the forensic image was identified through examination of the file system structure within the primary partition. The presence of directories such as "Windows", "Program Files", and "Users" indicates that the system was running a Microsoft Windows operating system.

Further confirmation of the operating system can be obtained from registry files located within the system directory (Windows/System32/config), which store detailed configuration information about the system.

In addition to the operating system, installed software was identified through analysis of the Program Files directory and system artifacts. These artifacts provide insight into the applications available on the system and their potential usage.

Evidence of application execution can also be inferred from system artifacts such as recent documents and run programs, which indicate user interaction with software on the system.

## Further Investigation

A comprehensive forensic analysis was conducted on the disk image using Autopsy and FTK Imager, following standard forensic procedures including verification, examination, and interpretation of digital evidence.

The analysis identified multiple user accounts on the system, with "Jimmy Wilson" emerging as the primary user based on the volume of associated data and activity. This suggests that the majority of system interactions were performed under this account.

Examination of email artifacts revealed frequent communication between the primary user and external contacts, including addresses such as robert.ripoff@gmx.com and jose.badguy@hushmail.com. The content of these communications included references to "price lists" and ongoing activity, indicating transactional or business-related exchanges. The presence of attachments further suggests that files were being shared between these parties.

Additional analysis of USB device artifacts showed that multiple external storage devices were connected to the system over time. Devices from manufacturers such as Kingston, SanDisk, and Lexar were identified, indicating repeated use of removable media. This suggests that data may have been transferred between the system and external devices.

Correlation of these findings indicates a pattern of activity involving communication and potential data exchange. The combination of frequent email interactions, file attachments, and the use of external storage devices raises the possibility of deliberate data movement.

Although no direct evidence of malicious intent was identified, the observed behavior suggests structured and repeated data handling activities. Further investigation, including deeper analysis of file contents and recovered deleted data, could provide additional insights into the nature of these activities.

The findings are based strictly on observable digital evidence, and no assumptions have been made beyond what is supported by the analyzed artifacts.