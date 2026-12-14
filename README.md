# Cloud Incident Response and Recovery

## Overview

In this Google Cloud lab, I responded to a simulated data breach at a retail company. I rebuilt a compromised virtual machine from a clean snapshot, with no public IP and Secure Boot enabled. I also removed public access from a storage bucket using uniform bucket-level access
I also restricted SSH access to Google's IAP range with a new firewall rule, deleted three overly broad rules, and enabled firewall logging.
I verified the fixes by rerunning the PCI DSS 3.2.1 compliance report in Security Command Center.
