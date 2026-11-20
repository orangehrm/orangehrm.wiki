## OrangeHRM Version 5.9.1
**Release Date:** 2026-11-20 <br>
**Release URL:** https://sourceforge.net/projects/orangehrm/files/stable/5.9.1/orangehrm-5.9.1.zip/download

###  Changed Features

- Password Reset
    - The Application URL is now should set during installation and upgrade (web installer, CLI installer and upgrader)
    - Password reset emails are sent only after the Application URL is set. If it was not set during installation or upgrade, set it (OrangeHRM 5.9.1 or later) with `php bin/console orangehrm:set-base-url <url>`
- Social Media Authentication (OpenID Connect)
    - New per-provider options: "Require Verified Email" and "Require Consistent User Details" (on for new providers, off for existing providers). Enable them on existing providers and test sign-in
    - Improved sign-in error messages

### Bug Fixes
- Security improvements

###  Supported Environments

- PHP - 7.4 to 8.5
- MariaDB - 5.5 to 12.0
- MySQL - 5.5 to 9.4


***

## OrangeHRM Version 5.9
**Release Date: 2026-06-28** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.9/orangehrm-5.9.zip/download**

###  New & Changed Features

- Workspace Notifications
  - Allowing OrangeHRM Starter users to receive OrangeHRM notifications in Slack and Google Chat

### Bug Fixes
- Security improvements

### Supported Environments

- PHP - 7.4 to 8.5
- MariaDB - 5.5 to 12.0
- MySQL - 5.5 to 9.4

***

## OrangeHRM Version 5.8.1
**Release Date: 2026-04-06** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.8.1/orangehrm-5.8.1.zip/download**

### Supported Environments
  - PHP - 7.4 to 8.4
  - MariaDB - 5.5 to 12.0
  - MySQL - 5.5 to 9.4

### Bug Fixes
- Security improvements
  - CVE-2026-39345
  - CVE-2026-39346
  - CVE-2026-39347
  - CVE-2026-39348
  - CVE-2026-39349


## OrangeHRM Version 5.8
**Release Date: 2025-11-20** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.8/orangehrm-5.8.zip/download**

### Supported Environments
  - PHP - 7.4 to 8.4
  - MariaDB - 5.5 to 12.0
  - MySQL - 5.5 to 9.4

### Bug Fixes
- Security improvements
  - CVE-2025-66224
  - CVE-2025-66225
  - CVE-2025-66289
  - CVE-2025-66290
  - CVE-2025-66291

## OrangeHRM Version 5.7
**Release Date: 2024-07-19** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.7/orangehrm-5.7.zip/download**

## New & Changed Features

- Language Package Import
  - Allowing OrangeHRM Starter users to import translations via XLIFF files
- Supported Environments
  - PHP - 7.4 to 8.3
  - MariaDB - 5.5 to 11.4
  - MySQL - 5.5 to 8.4

## Bug Fixes
- Several API defects fixed
- https://github.com/orangehrm/orangehrm/issues/1853 (installation failure on MySQL 8.4)

## OrangeHRM Version 5.6.1
**Release Date: 2024-03-27** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.6.1/orangehrm-5.6.1.zip/download**

## Changes

- Security
  - Update BE and FE libraries to latest minor versions
  - Sanitize SVG uploads in Corporate Branding
  - Password strength validation in CLI installer
  - Update Docker PHP image
- Supported Environments
  - PHP - 7.4 to 8.3
  - MariaDB - 5.5 to 11.3
  - MySQL - 5.5 to 8.3

## Bug Fixes

- https://github.com/orangehrm/orangehrm/issues/1817 (Support ONLY_FULL_GROUP_BY sql_mode throughout the application)
- https://github.com/orangehrm/orangehrm/issues/1780 (Handle PHP timeout on Windows environments)

## OrangeHRM Version 5.6
**Release Date: 2024-01-28** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.6/orangehrm-5.6.zip/download**

##  New & Changed Features

- Social Media Authentication
  - Allowing OrangeHRM Starter users to create and manage alternative logins using different OpenID Connect providers such as Google.
- License Upgrade to GPLv3
  - Product License upgrade to GNU General Public License v3.0
- Supported Environments
  - PHP - 7.4 to 8.3
  - MariaDB - 5.5 to 11.2
  - MySQL - 5.5 to 8.2

## Bug Fixes
- https://github.com/orangehrm/orangehrm/issues/1731


## OrangeHRM Version 5.5
**Release Date: 2023-07-07** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.5/orangehrm-5.5.zip/download**

### New Feature

- Claim Module
  - Allowing OrangeHRM Opensource 5x users to create and manage Claims
- Supported Environments
  - PHP - 7.4 to 8.2
  - MariaDB - 5.5 to 10.11
  - MySQL - 5.5 to 8.0

### Bug Fixes
- https://github.com/orangehrm/orangehrm/issues/1684
- https://github.com/orangehrm/orangehrm/issues/1698
- https://github.com/orangehrm/orangehrm/issues/1665


## OrangeHRM Version 5.4
**Release Date: 2023-04-30** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.4/orangehrm-5.4.zip/download**

### New Feature

- Mobile Compatibility
  - Allowing OrangeHRM Starter 5x users to access and utilize the system through OrangeHRM Open Source mobile app
- Help Portal Integration
  - OrangeHRM Starter 5x users can now easily access Starter Help Portal via the application.
- OAuth 2.0 support
  - Allowing secure and standardized authorization for third-party integrations, ensuring smooth and secure data exchange between OrangeHRM and other applications.
- Password Policy Enforcement
  - Enables admins to configure password policies for users and automatically enforce those policies whenever a user creates a new password.
- **Environment Support**
  - PHP - 7.4 to 8.2
  - MariaDB - 5.5 to 10.11
  - MySQL - 5.5 to 8.0

### Bug Fixes
- https://github.com/orangehrm/orangehrm/issues/1622
- https://github.com/orangehrm/orangehrm/issues/1584
- https://github.com/orangehrm/orangehrm/issues/1583


## OrangeHRM Version 5.3
**Release Date: 2022-12-28** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.3/orangehrm-5.3.zip/download**

### New Features
* Buzz Module
   * Allow employees to share thoughts, pictures, and videos within the organization
   * The employees can engage with posts by liking, commenting, or sharing
   * Display upcoming work anniversaries of the employees

* <b> Environment Support </b>
   * PHP  7.4 to 8.2
   * MariaDB  5.5 to 10.10
   * MySQL  5.5 to 8.0

* <b> git issue fixes </b> 
   * https://github.com/orangehrm/orangehrm/issues/1471
   * https://github.com/orangehrm/orangehrm/issues/1500
   * https://github.com/orangehrm/orangehrm/issues/1517


## OrangeHRM Version 5.2
**Release Date: 2022-10-19** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.2/orangehrm-5.2.zip/download**

### New Features
* Technology stack upgrade and New UI/UX compliance with Orange eXperience Design (OXD) Standards upgraded for;
   * Dashboard
   * Data Encryption support
   * Custom Language Packages
   * LDAP 
* <b> Environment Support </b>
   * PHP 7.4 - 8.1
   * MySQL 5.5 - 5.7
   * MariaDB 5.5 - 10.9
* <b> git issue fixes </b>
   * https://github.com/orangehrm/orangehrm/issues/1459
   * https://github.com/orangehrm/orangehrm/issues/1457
   * https://github.com/orangehrm/orangehrm/issues/1451


## OrangeHRM Version 5.1

**Release Date: 2022-07-25** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.1/orangehrm-5.1.zip/download**

### New Features
* Technology stack upgrade and New UI/UX compliance with Orange eXperience Design (OXD) Standards upgraded for  
   * Performance, Recruitment, Date format support, Corporate Branding, and Corporate Directory
* <b> Environment Support </b>
   * PHP 7.4 - 8.1
   * MySQL 5.5 - 5.7
   * MariaDB 5.5 - 10.8
* <b> git issue fixes </b>
   * https://github.com/orangehrm/orangehrm/issues/1272
   * https://github.com/orangehrm/orangehrm/issues/1299
   * https://github.com/orangehrm/orangehrm/issues/1305

* Users are required to configure their corporate branding once they upgraded from 4.x instance to 5.1 version. Corporate branding is facilitated with additional enhancements.


## OrangeHRM Version 5.0

**Release Date: 2022-05-01** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/5.0/orangehrm-5.0.zip/download**

### New Features
* Technology stack upgrade (Symfony 5.x, Doctrine 2.x, Vue 3, REST APIs & SaaS) 
   * Supports Admin, PIM, Leave, Time, Attendance, and Maintenance modules.
* New UI/UX in compliance with the Orange eXperience Design (OXD) Standards
* PHP 7.4 to 8.1 Support.
* Convenient web installer and upgrader to get started seamlessly


## OrangeHRM Version 4.10.1

**Release Date: 2022-03-24** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.10.1/orangehrm-4.10.1.zip/download**

### Bug Fixes
* <b> Security Fixes.
   * https://github.com/orangehrm/orangehrm/issues/1176
   * https://github.com/orangehrm/orangehrm/issues/1173
   * https://github.com/orangehrm/orangehrm/issues/1044

## OrangeHRM Version 4.10

**Release Date: 2022-02-11** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.10/**

### New Feature
* PHP 7.4 Support


## OrangeHRM Version 5.0-beta

**Release Date: 2021-11-25** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/development/5.0-beta/orangehrm-5.0-beta.zip/download**

### New Feature
* Upgrade the technology stack
   * Symfony 5.x
   * Doctrine 2.x
   * REST API's
   * Vue 3
   * Sass
* Support with PHP 7.4 & 8.0 
* Availability of following modules as per 4.9 feature scope
   * Admin 
   * PIM 
   * Leave

* Features that will be released in 5.0 in Admin, & PIM
  * Localization, Language support, & Social media authentication 
  * PIM - Report, Custom fields data availability in the report.


## OrangeHRM Version 4.9

**Release Date: 2021-11-15** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.9/**

### New Feature
* Corporate Branding
   * It allows admin to customize the OrangeHRM system with their organization's colors, company logo, and banners.
   * Users who have purchased the addon will be able to use it without expiration upon upgrading with 4.9 system.
* Environment Compatability with Maria DB 10.6


## OrangeHRM Version 4.8

**Release Date: 2021-03-19** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.8/**

### New Feature
* Help portal integration: Employees and admin can access the user guide via the system.

### Bug Fixes
* Security fix [CVE-2021-28051]


## OrangeHRM Version 4.7

**Release Date: 2021-01-04** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.7/**

### New Feature
* <b> OrangeHRM Open Source Mobile App </b> Version 2.0 is released with the following features.
   * Employees to Punch In/Out the attendance records
   * Employees to view their attendance records summary and details
   * Admin / Supervisor to view their employees' attendance summary and details 

## OrangeHRM Version 4.6.0.1

**Release Date: 2020-12-14** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.6.0.1/**

### Bug Fixes
* Security fix [CVE-2020-29437]

## OrangeHRM Version 4.6

**Release Date: 2020-11-06** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.6/**

### New Feature
* Admin can create the language pack and translate the words to reflect in OrangeHRM System.
   * Admin creates a new language package.
   * Admin filter the words by the module to translate the words in those modules only.
   * Admin exports the translated language pack to share with the OrangeHRM community.

### Bug Fixes
   * Code improvements to enhance the security of the application.

## OrangeHRM Version 4.5

**Release Date: 2020-08-27** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.5/**

### New Feature
* <b> OrangeHRM Open Source Mobile App </b> Version 1.0 is released with the following features.
   * Employees to view their leave entitlement usage and leave details
   * Employees to apply for a leave
   * Supervisor/Admin to approve the leave and assign leave to their employees
* OrangeHRM Help is added, This includes the articles on how to download and configure the orangehrm opensource mobile app
* Mobile app is added as configuration for admin to enable/disable. 


## OrangeHRM Version 4.4
**Release Date: 2020-05-15, Planned: 2020-05-31** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.4/**

### New Feature
* <b> Buzz </b> available to all users. It creates a collaborative workspace, and increase engagement. 
   * Employees can share thoughts, pictures, and videos.
   * Employees can like, dislike, comment, and share others' posts. 
   * Shows the upcoming work anniversaries of the employees. 
   * Admin can delete the posts
   * Employees can view the most commented, liked posts.

## OrangeHRM Version 4.3.5
**Release Date: 2020-03-27, Planned: 2020-03-31** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.3.5/**

### Bug Fixes
* Error updgrading from 3.1.1 to 4.3.4 <b> git Issue #595 </b>
* Spanish accent marks for employee names are missing when view in the employee details and Employee Name filter keeps loading in the 4.3.4 upgraded instance  <b> git Issue #489 </b>
* Emails are not sending when configured with "Sendmail" <b> git Issue #604 </b>
* Error thrown when installing in windows machine due to directory path issue <b> git Issue #607 </b>
* Quick start guide links are not working<b> git Issue #602 </b>
* docker file updated to support OrangeHRM latest version <b> git Issue #601 & #407 </b>
* REST API bug in LeaveEntitlementAPI -> validateLeavePeriods() <b> git Issue #599 </b>
* REST API get leave entitlement forces optional parameter <b> git Issue #549 </b>
* Can not login if the system configured with french language. Username and Password fields are not typable. <b> Reported in OrangeHRM Forum </b>
* Installing paid plugins from php 7.0, System downloads the php 7.1 encrypted plugin which is not compatible with the PHP 7.0. Unable to install the plugin.
* log in to the system through google alternative login, user redirects to an internal error page in the middle and redirected to "My Info" page upon refreshing the page 
* Social media authentication provider type "Google+" should be renamed as "Google"
* Chrome does not allow the user to choose an email address when login to OS using google authentication if the user is already logged into an email address which is not included in OS application.
* When terminated employee/ disabled user login to the system using Google authentication, he is redirected to the page with a "Credentials Required" instead of showing the message in the login panel
* User cannot be logged into the OS system if user reset the email password while login to the OS via google authentication
* Google authentication login error message should be updated
* 502 bad request error occurs when the user tries to login or access any page after installing paid plugins in PHP 73, MariaDB 104 environments
* Incorrect error message shows as "Invalid Credentials" in the LDAP configuration screen when the addon is expired

<b> Enviornment Compatability </b>
* Compatibility with PHP 7.3.15
* Compatibility with MariaDB 10.4.12
* Compatibility with MySQL 5.7.29

## OrangeHRM Version 4.3.4
**Release Date: 2019-11-01, Planned: 2019-10-31** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.3.4/**

### New Features
* ESS user to subscribe OrangeHRM updates
* Code Enhancements: JQuery library upgraded to version 3.4.1

### Bug Fixes
* Warning message is shown when apply to leave using a specific time option. <b> git Issue #581 </b>
* Leave gets approved when approving the request which contains canceled leave request. <b> git Issue #576 </b>

## OrangeRHM Version 4.3.3
**Release Date: 2019-09-02** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.3.3/**

### New Features
* Upgrade supportability to upgrade the addons with latest versions.
* Corporate Branding Improvements
   * Admin can install the corporate branding and configure their organization logo and theme colors.  

### Bug Fixes
* Code Improvements.

## OrangeHRM Version 4.3.2
**Release Date: 2019-06-30** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.3.2/**

### New Features
* Claim addon  
   * Employee submit claims and supervisor/admin approves.
   * Admin / Supervisor assign claims to employees.
   * Email notifications on the apply and approve.
   * Admin manage claim types & event types.
* Compatibility with PHP 7.3
* Compatibility with MariaDB 10.4.6

### Bug Fixes
* Security fix [CVE-2019-12839]

## OrangeHRM Version 4.3.1
**Release Date: 2019-04-30** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.3.1/**

### New Features
* Reset forgotten password
* Compatibility with PHP 7.2.17
* Compatibility with MySQL 5.7.26
* Compatibility with MariaDB 10.3.14

### Bug Fixes
* Pending leave request is not showing in the dashboard for admin or supervisor. <b> git Issue #470 </b> 
* Google OpenID Support. <b> git Issue #472 & #222 </b>
* French Add User not working <b> git Issue #452 </b>


## OrangeHRM Version 4.3
**Release Date: 2019-03-02** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.3/**

### New Features
* Market Place
   * Install or uninstall free add-on by admin users
   * Request paid add-on by admin users
   * View all compatible add-ons by all users
### Bug Fixes
   * French Add User not working <b> git Issue #452 </b>

## OrangeHRM Version 4.2.0.1
**Release Date: 2018-11-05** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.2.0.1**
### Bug Fixes
* Remove HTTPS restriction introduced in OrangeHRM 4.2 release
### New Features
* Add SimpleXML modules to pre-requisites check

## OrangeHRM Version 4.2
**Release Date: 2018-10-31** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.2**
### New Features
* Maintenance module - GDPR Compliance
   * Purge employee records
   * Purge candidate records
   * Access employee records
* Security Enhancements
   * Update .htaccess restrictions
   * Improve CSRF token validation
   * Resolve Path-Based vulnerability
   * Enable secure cookie attribute to application cookie
* Enhancement on OS installation error messages
### Bug Fixes
* Verify installation supports in different mysql ports
* Verify if pdo/mysqli has been enabled during installation
### Removed Features
* Remove unix_socket support at the installation
## OrangeRHM Version 4.1.2.1
**Release Date: 2018-09-07** <br>
**_Release URL:   https://sourceforge.net/projects/orangehrm/files/stable/4.1.2.1**
### Bug Fixes
* Installation fails if cURL is not enabled 
* Resolved issue with relative paths running into an error in Windows & Apache
* Resolved issue with supported environment version verification during installation

## OrangeHRM Version 4.1.2
**Release Date: 2018-08-31** <br>
**Release URL: https://sourceforge.net/projects/orangehrm/files/stable/4.1.2**
### Features
* Enhancement of System configuration wizard during Installation. Setup instance with user entered data during installation.
* Supported Language packs 
   * English
   * French
   * German
   * Spanish (Costa Rica)
   * Spanish
   * Dutch
   * Chinese (Traditional Han)
   * Chinese (Simplified Han)
* Support of CLI Installer

### Bug Fixes
* "Csrf token validation failed" message appears in Login screen even after trying to login with valid credentials <b> git Issue #247 </b>
* Incorrect version number in config file <b> git Issue #262 </b>
* cannot install in MySQL 5.7.23, supporting version is equal or lesser version than 5.7.22
* web Installer: "help" link should be changed with a new guide
* When change password by accessing Change Password link, system getting inaccessible

## OrangeHRM Version 4.1.1
_**Release Date: 2018-07-02**_ <br>
**_Release URL: [OrangeHRM 4.1.1](https://sourceforge.net/projects/orangehrm/files/stable/4.1.1**
### Features
* Verification of supported environment during the installation.
   * Supported PHP Version Range
       * Minimum version: 5.6
       * Maximum Version: 7.25
   * Supported MySQL Version Range
       * Minimum version: 5.5
       * Maximum Version: 5.7.22
   * Supported MariaDB Version Range
       * Minimum version: 5.5
       * Maximum Version: 10.3.7
* Usability Improvement when Adding User. Shows a message on adding a user when there are no employees added to the system.

###  Bug Fixes
* Recruitment - Vacancy page is crashed when a hiring manager is deleted in the system.
* Blank page when refreshing the login page after entering the invalid credentials.
* Leave is assigned as half day when specific time option is chosen for "End Day - Partial Day" option
* Leave - Internal Error is occurring when admin enters lengthy integer when adding an entitlement.
* PIM-Membership: does not add multiple records for a selected membership type to an employee
* Recruitment - Sorted by candidate list screen is leading to crash page when vacancy list is open in another tab.
* Google OpenId Provider not working in 4.1 <b> git Issue #222 </b>
* Can not install using web installer if the database is on MariaDB 10.2
* Unable to install the build for PHP 7.2 with any MySQL version.


## OrangeHRM Version 4.1
_**Release Date: 2018-04-26**_ <br>
_**Release URL: [OrangeHRM 4.1](https://sourceforge.net/projects/orangehrm/files/stable/4.1)**_
###  Features
* Integration with Toggl. Users can sync the time entries tracked in Toggl to OrangeHRM Time module.
* Enforcement of having a strong password for the user account.
* Compatability with LDAP Add-on
* Environment Compatability with PHP 7.1 & MariaDB 10.2
### Bug Fixes
* Security bug fixes.