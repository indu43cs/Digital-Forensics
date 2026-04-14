# Digital Forensic Investigation – Summary

## Overview

A forensic analysis was conducted on a disk image using Autopsy and FTK Imager. The objective was to examine the system structure, identify user activity, and uncover any potential evidence of data exchange or suspicious behavior.

## Key Findings

* **Integrity Verification:**
  The forensic image was verified using MD5 and SHA1 hash values, confirming that the evidence remained unaltered throughout the investigation.

* **Disk and Partition Structure:**
  The disk follows a GPT partitioning scheme, containing multiple partitions including unallocated regions and a primary NTFS-based data partition. The main analysis was performed on the Basic Data Partition, which contains system and user data.

* **Operating System & Time Zone:**
  The system was identified as a Microsoft Windows environment configured to the Asia/Calcutta (IST) time zone, ensuring accurate interpretation of timestamps.

* **User Activity:**
  Multiple user accounts were identified, with "Jimmy Wilson" emerging as the primary user based on the volume of associated files and activity.

* **Email Communication:**
  Analysis of email artifacts revealed frequent communication between the primary user and external contacts. The content suggests ongoing transactional or business-related exchanges, with evidence of file attachments.

* **External Device Usage:**
  Multiple USB storage devices were connected to the system, indicating potential data transfer using removable media.

## Conclusion

The investigation revealed consistent user activity involving communication and possible data exchange. The correlation between email interactions and USB device usage suggests structured data handling behavior. While no definitive malicious intent was established, the findings indicate patterns that may warrant further investigation.

---

*This analysis is based solely on observable digital evidence extracted from the forensic image.*
