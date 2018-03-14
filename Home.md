# Overview
The Enlighten Configuration Tool (ECT) is used to improve the load time required when there are a large number of applications in the Enlighten connection profile.  

## Target audience
This document is to be used by the CAST Specialist or onsite administrator for installation. The usage sections target audience is the enlighten user group.  

## Summary
The more applications in an Enlighten profile the longer it takes to launch.  When Enlighten is installed as part of an enterprise CAST installation it can take as much as 20 minutes to launch.   To alleviate this problem the CAST team has created a web based tool, CAST Enlighten Application Configuration, to limit the number of application is a user’s profile.  By keeping the Enlighten profile to 10 applications, or less, the launch time can be reduced to less than a minute.  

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
![](https://github.com/CAST-Extend/com.castsoftware.uc.ect/blob/master/img/unpackedZip.png)
1. Update application.yaml file, located in the .\config folder. This configuration file is divided into four parts, AAD, LDAP, Enlighten and server.
>* AAD -
> This section contains login information for the CAST Analytics Dashboard, which is used to retrieve the application list.
>* LDAP -
> This section contains information the domain and URL for the users LDAP server.  This configuration is required to allow the user to identify themselves and custom configure their specific applications.   
>* Enlighten -
> This section contains information on the CAST Database connection as well as the location of the Enlighten executable. This information is required to allow for proper connection profile configuration   
>* Server -
> This section contains information needed to allow the application to run under a secured socket. 
3. Add the required security certification 
>* Obtain a digital cert and add it to the keystore file 
>* Import the active directory cert to the keystore file
>* Update the application.yaml file found in the config folder to conform to the installation environment
4. Create the service
>* Open an administration command prompt 
>* Navigate to the folder the package was unzipped to
>* Run “ect install”
5. Open the windows services 
>* Find “Enlighten Configuration Tool”
>* Verify that the Startup Type is “Automatic” 
>* Start the service

# Enlighten Configuration Considerations  
For this tool to work properly the CAST_ALL_USERS_PATH property in the "CastGlobalSettings.ini" file, located in the CAST home folder needs to be updated.    

> CAST_ALL_USERS_PATH=%ALLUSERSPROFILE%\Application Data\CAST\CAST\$CAST_MAJOR_VERSION$.$CAST_MINOR_VERSION$\%USERNAME%\

#Usage
The CAST Enlighten Application Configuration tool is web based tool that contains two pages, login and application selection.  The login page accepts the user’s windows credentials and is used to identify who is using the tool.  The application selection page lists all available applications, the user can then select one or more of them to be included in their profile.  The profile is then created using the “Create Profile” button.  Once the profile has been successfully written the user can log off using the “Sign Out” button. 

![](https://github.com/CAST-Extend/com.castsoftware.uc.ect/blob/master/img/screen%20shot.png)



