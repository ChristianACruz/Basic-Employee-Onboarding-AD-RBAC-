# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Northstar Medical Group's MSP infrastructure was nonexistent. Users were made individually every time, users no longer needed had not been removed, permissions were not consistent, etc. NMG lacked efficient and standardized structure across the board going into their users, which made the process for on-boarding a lot longer than it needed to be. The risk for possible HIPAA violations were high, due to the inconsistencies and lack of proper information protection exposed during audits.

## Solution Overview
I began this ticket by creating a new Windows Server through Oracle VirtualBox. Within that server, I built an Active Directory domain, naming it NMG.com - From there I created the foundation for all future user creations. I added four OUs - Finance, IT, HR, Operations. Within those OUs I created groups within those units using RBAC. Implementing the principle of least privilege, this will determine the proper accesses granted for each department giving them just what they need to fulfill their job duties, nothing more, nothing less. Through setting up this foundation, I created the users and added them to their respective OUs and groups, easily giving them the accesses they need. Standardizing this process has and will make it easier for future user creations as well as moving them between each group if need be. Removing the guess work from user creation and minimizing risk of HIPAA violations. Solving and closing this ticket.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Created and standardized the structure of OUs pertaining to the proper department within the company and the groups along with them.
* Created 15 user accounts added all them into their respective OUs and groups implementing RBAC and the principle of least privilege in mind. Understanding the why behind why these OUs, groups are needed and the structure behind them.

