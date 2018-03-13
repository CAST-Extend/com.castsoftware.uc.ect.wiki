# Overview
The Enlighten Configuration Tool (ECT) is used to improve the load time required when there are a large number of applications in the Enlighten connection profile.  

## Target audience
This document is to be used by the CAST Specialist or onsite administrator for installation. The usage sections target audience is the enlighten user group.  

## Summary
When the Enlighten connection profile contains a large number of applications it takes a long time to install.  The tool allows the user to select which applications they are interested in.  Using that selection it will create a custom connection profile, with the limited number of applications.  

# Release History 
| Version  | Author | Description |
| ------------- | ------------- | ------------- |
| 1.0  | Nevin Kaplan  | Initial Version |
|  |  |  |

# Use Cases
* Automate the creation of Enlighten connection profiles
* Improve Enlighten loading performance 

# Compatibility
* CAST AIP Release: 8.0.x or better

# Installing ECT as a service
1. Download the [ECT.zip](https://github.com/CAST-Extend/com.castsoftware.uc.ect/blob/master/ECT.zip) file and unpack it into a folder 
1. Update application.yaml file, located in the .\config folder. This configuration file is divided into four parts, AAD, LDAP, Enlighten and server.
>* AAD -
> This section contains login information for the CAST Analytics Dashboard, which is used to retrieve the application list.
>* LDAP -
> This section contains information the domain and URL for the users LDAP server.  This configuration is required to allow the user to identify themselves and custom configure their specific applications.   
>* Enlighten -
> This section contains information on the CAST Database connection as well as the location of the Enlighten executable. This information is required to allow for proper connection profile configuration   
>* Server -
> This section contains information needed to allow the application to run under a secured socket. 

# Enlighten Configuration Considerations  


