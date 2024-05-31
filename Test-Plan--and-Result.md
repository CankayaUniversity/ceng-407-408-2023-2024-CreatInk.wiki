## 7. Test Plan

### 7.1 Introduction

#### 7.1.1 Version Control

| Version No | Description of Changes | Date       |
|------------|------------------------|------------|
| 1.0        | First Version          | Apr 11, 2024|

#### 7.1.2 Overview

Test of CreatInk use cases and functions which had been determined in SRS document.

#### 7.1.3 Scope

This document encapsulates the test plan of the use cases, test design specifications, and the test cases correspond to the test plan.

#### 7.1.4 Terminology

| Acronym | Definition                            |
|---------|---------------------------------------|
| GUI     | Graphical User Interface (GUI)        |
| DM      | Drawing Mode                          |
| EM      | Editing Mode                          |

### 7.2 Features to be Tested

This section lists and gives a brief description of all the major features to be tested. For each major feature, there will be a Test Design Specification added at the end of this document.

#### 7.2.1 Graphical User Interface (GUI)

In the project, graphical user interface components are used. The GUI part is divided into four parts which are Login Page, Drawing Page, Personal Menu, and Side Menu. Every part of the GUI also includes smaller parts. GUI part includes testing of the functions of GUI components which are used in the project such as buttons, panels, text, etc.

#### 7.2.2 Drawing Mode (DM)

This part includes test cases and the test plan of Drawing Mode. Drawing Mode includes Layers Panel, Drawing Kit that includes pencil kit and needle kit. In DM users can access features like pencil tool usage, color selection, and needle kit functionalities.

#### 7.2.3 Editing Mode (EM)

This part includes test cases and the test plan of Editing Mode. The EM part is divided into four parts which are Layers, Sharpen, Get Model, and Extract Model. In this mode, users shall interact with the editing features. Users can manage and organize drawing layers effectively, enhance the clarity and precision of drawing, access pre-existing drawing models for user convenience, and have the capability to extract applied drawing models.

### 7.3 Features Not to be Tested

List all the features not to be tested and explain why?

### 7.3.1 Item Pass/Fail Criteria

Describe the general rule to use to decide when a test case passes and when it fails.

### 7.3.2 Exit Criteria

- 100% of the test cases are executed
- 95% of the test cases passed
- All High and Medium Priority test cases passed

### 7.4 References

1. [Software Design Description (SDD)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-CreatInk/wiki/Software-DesignDescription-(SDD))
2. [Software Requirements Specification (SRS)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-CreatInk/wiki/Software-Requirements-Specification-(SRS))

## 8. Test Design Specifications

### 8.1 Graphical User Interface (GUI)

#### 8.1.1 Subfeatures to be tested

- **Login Button (GUI.LGN_BTN):** When it’s pressed, check if the username and password are correct, then display an error message if it is wrong.
- **Register Button (GUI.RGSTR_BTN):** When it’s pressed, the user provides a unique username, email, and password, and the system registers the user if it is correct.
- **Remember Me Box Click (GUI.RMBC):** When it’s clicked, the user can log in to the system automatically.
- **Drawing Page Button (GUI.DRWP_BTN):** When it’s pressed, the user can navigate to the drawing page.
- **Side Menu Panel (GUI.SM_PNL):** When it’s pressed, the user can show a menu.
- **Personal Info Button (GUI.PI_BTN):** When it’s pressed, the user can show personal info.
- **Collections Button (GUI.CLLCTS_BTN):** When it’s pressed, the user can show collections.
- **Customers Button (GUI.CSTMR_BTN):** When it’s pressed, the user can show customers.
- **Calendar Button (GUI.CLNDR_BTN):** When it’s pressed, the user can show a calendar.
- **Settings Button (GUI.STNGS_BTN):** When it’s pressed, the user can show settings.
- **Logout Button (GUI.LGO_BTN):** When it’s pressed, the user logs out of the system.

#### 8.1.2 Test Cases

| TC ID            | Requirements | Priority | Scenario Description                                                                                      |
|------------------|--------------|----------|-----------------------------------------------------------------------------------------------------------|
| GUI.LGN_BTN.01   | 3.1          | High     | Enter a valid user id and password.                                                                        |
| GUI.LGN_BTN.02   |              | High     | Enter an invalid user id and password.                                                                     |
| GUI.RGSTR_BTN.01 | 3.1          | High     | Enter a unique username, email, and password.                                                              |
| GUI.RGSTR_BTN.02 |              | High     | Enter a non-unique username, email, and password.                                                          |
| GUI.RMBC.01      |              | Low      | Click “Remember Me” box. After clicking, the system saves user information.                                 |
| GUI.DRWP_BTN.01  |              | High     | Select “Drawing Page” button. After selecting, navigate to the drawing page.                               |
| GUI.SM_PNL.01    |              | High     | Select “Side Menu” button. After selecting, Side Menu will be displayed.                                    |
| GUI.PI_BTN.01    |              | Medium   | Select “Personal Info” button. After selecting, Personal Menu will be displayed.                            |
| GUI.CLLCTS_BTN.01|              | Medium   | Select “Collections” button. After selecting, Collections will be displayed.                               |
| GUI.CSTMR_BTN.01 |              | Medium   | Select “Customers” button. After selecting, Customers will be displayed.                                    |
| GUI.CLNDR_BTN.01 |              | Medium   | Select “Calendar” button. After selecting, Calendar will be displayed.                                     |
| GUI.STNGS_BTN.01 |              | High     | Select “Settings” button. After selecting, Settings will be displayed.                                      |
| GUI.LGO_BTN.01   |              | High     | Select “Logout” button. After selecting, the user logs out and the application navigates to the Login screen.|

### 8.2 Drawing Mode (DM)

#### 8.2.3 Subfeatures to be tested

- **Pencil Kit (DM.PK):** A drawing tool with a variety of pencil options for creative expression. Users can select different pencil types, colors, and sizes. The system should provide undo/redo functionality for drawing actions.
- **Needle Kit (DM.NK):** A drawing tool with a variety of needle options for creative expression. Users can select different needle types, colors, and sizes. The system should provide undo/redo functionality for drawing actions.
- **Tattoo Design (DM.TD):** Users draw tattoos with the Needle or Pencil kit, after that user saves the design.

#### 8.2.4 Test Cases

| TC ID            | Requirements | Priority | Scenario Description                                                                         |
|------------------|--------------|----------|----------------------------------------------------------------------------------------------|
| DM.PK.01         | 3.2          | High     | After selecting Pencil Kit, the pencil kit panel will be displayed.                           |
| DM.PK.02         |              | High     | After selecting type, color, and size, the pencil kit will be closed and pencil type changed. |
| DM.NK.01         | 3.3          | High     | After selecting Needle Kit, the needle kit panel will be displayed.                           |
| DM.NK.02         |              | High     | After selecting type, color, and size, the needle kit will be closed and needle type changed. |
| DM.TD.01         |              | High     | User draws and designs a tattoo with the selected kit on a blank page.                        |

### 8.3 Editing Mode (EM)

#### 8.3.1 Subfeatures to be tested

- **Import Photo (EM.IP):** User imports a photo that is selected in the user’s gallery.
- **Layers (EM.LYR):** Users can manage and organize drawing layers effectively.
- **Sharpen (EM.SHRP):** A feature to enhance the clarity and precision of drawings.
- **Get Model (EM.GM):** Access to pre-existing drawing models for user convenience.
- **Extract Model (EM.EXTRMDL):** Capability to extract applied drawing models.

#### 8.3.2 Test Cases

| TC ID            | Requirements | Priority | Scenario Description                                                                         |
|------------------|--------------|----------|----------------------------------------------------------------------------------------------|
| EM.IP.01         | 3.2          | High     | After selecting Import Photo, the user selects a photo from the gallery.                      |
| EM.IP.02         |              | High     | Selected photo uploaded to a blank page.                                                     |
| EM.LYR.01        |              | High     | After selecting Layers, the user can manage and organize drawing layers effectively.          |
| EM.SHRP.01       | 3.3          | High     | After selecting Sharpen, it enhances the clarity and precision of drawings.                   |
| EM.GM.01         |              | Medium   | After selecting Get Model, the user can access pre-existing drawing models.                   |
| EM.EXTRMDL.01    |              | Medium   | After selecting Extract Model, the user can extract applied drawing models.                   |

## 9. Detailed Test Cases

### 9.1 GUI.LGN_BTN.01

| TC_ID            | GUI.LGN_BTN.01                                               |
|------------------|--------------------------------------------------------------|
| Purpose          | Enter a valid admin user id and password                     |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 5 Minutes                                                    |
| Dependency       | The application is executed.                                 |
| Setup            | The application should be installed on the computer.         |
| Procedure        | [A01] Go to login page. [A02] Enter a valid username. [A03] Enter the valid password for this user [A04] Click on the “Login” button. [V01] Observe that the login is successful and the main page appears |
| Cleanup          | Go back to the previous page                                 |

### 9.2 GUI.LGN_BTN.02

| TC_ID            | GUI.LGN_BTN.02                                               |
|------------------|--------------------------------------------------------------|
| Purpose          | Show an error message when the user enters an invalid username or password. |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | The application is executed.                                 |
| Setup            | The application should be installed on the computer.         |
| Procedure        | [A01] Go to login page. [A02] Enter an invalid username. [A03] Enter the invalid password for this user. [A04] Click on the “Login” button. [V01] Observe that the error message is shown on the screen. |
| Cleanup          | Go back to the previous page                                 |

### 9.3 GUI.RGSTR_BTN.01

| TC_ID            | GUI.RGSTR_BTN.01                                             |
|------------------|--------------------------------------------------------------|
| Purpose          | Enter a unique username, email, and password. Save the user to the database. |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 5 Minutes                                                    |
| Dependency       | Selecting the “Register” button which occurs in the main menu.|
| Setup            | The application should be installed on the computer.         |
| Procedure        | [A01] Go to the register page. [A02] Enter a valid username for this user. [A03] Enter a valid password for this user. [A04] Click on the “Register” button. [V01] Observe that the register is successful and the main page appears. |
| Cleanup          | Go back to the previous page                                 |

### 9.4 GUI.RGSTR_BTN.02

| TC_ID            | GUI.RGSTR_BTN.02                                             |
|------------------|--------------------------------------------------------------|
| Purpose          | Determine if the username and email are unique or not.       |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 2 Minutes                                                    |
| Dependency       | Selecting the “Register” button which occurs in the main menu.|
| Setup            | The application should be installed on the computer.         |
| Procedure        | [A01] Go to the register page. [A02] Enter a non-unique username for this user. [A03] Enter a non-unique email for this user. [A04] Click on the “Register” button. [V01] Observe that the error message is shown on the screen. |
| Cleanup          | Go back to the previous page                                 |

### 9.5 GUI.RMBC.01

| TC_ID            | GUI.RMBC.01                                                  |
|------------------|--------------------------------------------------------------|
| Purpose          | Remember the last user data and show it when the login page occurs. |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Remember Me” button which occurs in the main menu.|
| Setup            | The user has to be registered and logged in before.          |
| Procedure        | [A01] Go to the login page. [A02] Click on the “Remember Me” button. [V01] Set a tick in the Remember Me Box. |
| Cleanup          | Delete the tick in the Remember Me Box                       |

### 9.6 GUI.DRWP_BTN.01

| TC_ID            | GUI.DRWP_BTN.01                                              |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user enter the drawing page.                         |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Drawing Page” button which occurs in the main menu.|
| Setup            | The user has to be logged in.                                |
| Procedure        | [A01] Go to the main page. [A02] Click on the “Drawing Page” button. [V01] Observe that the drawing page is opened. |
| Cleanup          | Don’t go to the drawing page                                 |

### 9.7 GUI.SM_PNL.01

| TC_ID            | GUI.SM_PNL.01                                                |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user open the side menu on the main page.            |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Side Menu” button which occurs on the main page.|
| Setup            | The user has to be logged in.                                |
| Procedure        | [A01] Go to the main page. [A02] Click on the “Side Menu” button. [V01] Observe that the side menu appears. |
| Cleanup          | Don’t open the side menu                                     |

### 9.8 GUI.PI_BTN.01

| TC_ID            | GUI.PI_BTN.01                                                |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user enter the Personal Info page.                   |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Personal Info” button which occurs in the side menu.|
| Setup            | The user has to open the side menu.                          |
| Procedure        | [A01] Go to the main page. [A02] Click on the “Side menu” button. [A03] Click on the “Personal Info” button. [V01] Observe that the personal info appears. |
| Cleanup          | Don’t go to the Personal Info page                           |

### 9.9 GUI.CLLCTS_BTN.01

| TC_ID            | GUI.CLLCTS_BTN.01                                            |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user enter the Collections page.                     |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Collections” button which occurs in the side menu.|
| Setup            | The user has to open the side menu.                          |
| Procedure        | [A01] Go to the main page. [A02] Click on the “Side menu” button. [A03] Click on the “Collections” button. [V01] Observe that the collections appear. |
| Cleanup          | Don’t go to the Collections page                             |

### 9.10 GUI.CSTMR_BTN.01

| TC_ID            | GUI.CSTMR_BTN.01                                             |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user enter the Customers page.                       |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Customers” button which occurs in the side menu.|
| Setup            | The user has to open the side menu.                          |
| Procedure        | [A01] Go to the main page. [A02] Click on the “Side menu” button. [A03] Click on the “Customers” button. [V01] Observe that the customers appear. |
| Cleanup          | Don’t go to the Customers page                               |

### 9.11 GUI.CLNDR_BTN.01

| TC_ID            | GUI.CLNDR_BTN.01                                             |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user enter the Calendar page.                        |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Calendar” button which occurs in the side menu.|
| Setup            | The user has to open the side menu.                          |
| Procedure        | [A01] Go to the main page. [A02] Click on the “Side menu” button. [A03] Click on the “Calendar” button. [V01] Observe that the calendar appears. |
| Cleanup          | Don’t go to the Calendar page                                |

### 9.12 GUI.STNGS_BTN.01

| TC_ID            | GUI.STNGS_BTN.01                                             |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user enter the Settings.                             |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Settings” button which occurs in the side menu.|
| Setup            | The user has to open the side menu.                          |
| Procedure        | [A01] Go to the main page. [A02] Click on the “Side menu” button. [A03] Click on the “Settings” button. [V01] Observe that the settings appear. |
| Cleanup          | Don’t go to the Settings                                     |

### 9.13 GUI.LGO_BTN.01

| TC_ID            | GUI.LGO_BTN.01                                               |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user log out from the application.                   |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | Selecting the “Log out” button which occurs in the side menu.|
| Setup            | The user has to open the side menu.                          |
| Procedure        | [A01] Go to the main page. [A02] Click on the “Side menu” button. [A03] Click on the “Log out” button. [V01] Observe that the user has logged out successfully. |
| Cleanup          | Go back to the main page                                     |

### 9.14 DM.PK.01

| TC_ID            | DM.PK.01                                                     |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user open the Pencil Kit.                            |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 2 Minutes                                                    |
| Dependency       | Selecting the “Pencil Kit” button which occurs in the Drawing Page.|
| Setup            | The user has to be on the drawing page.                      |
| Procedure        | [A01] Go to the drawing page. [A02] Click on the “Pencil Kit” button. [V01] Observe that the pencil kit appears. |
| Cleanup          | Don’t open the Pencil Kit                                    |

### 9.15 DM.PK.02

| TC_ID            | DM.PK.02                                                     |
|------------------|--------------------------------------------------------------|
| Purpose          | Selecting type, color, and size in the pencil.               |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 2 Minutes                                                    |
| Dependency       | Selecting the “Pencil Kit” button which occurs in the Drawing Page.|
| Setup            | The user has to be on the drawing page.                      |
| Procedure        | [A01] Go to the drawing page. [A02] Click on the “Pencil Kit” button. [A03] Select the type. [A04] Select the color. [A05] Select the size. [V01] Observe that the pencil changes according to the user’s selections. |
| Cleanup          | Go back to the opening of the pencil kit                     |

### 9.16 DM.NK.01

| TC_ID            | DM.NK.01                                                     |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user open the Needle Kit.                            |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 2 Minutes                                                    |
| Dependency       | Selecting the “Needle Kit” button which occurs in the Drawing Page.|
| Setup            | The user has to be on the drawing page.                      |
| Procedure        | [A01] Go to the drawing page. [A02] Click on the “Needle Kit” button. [V01] Observe that the needle kit appears. |
| Cleanup          | Don’t open the Needle Kit                                    |

### 9.17 DM.NK.02

| TC_ID            | DM.NK.02                                                     |
|------------------|--------------------------------------------------------------|
| Purpose          | Selecting type, color, and size in the needle.               |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 2 Minutes                                                    |
| Dependency       | Selecting the “Needle Kit” button which occurs in the Drawing Page.|
| Setup            | The user has to be on the drawing page.                      |
| Procedure        | [A01] Go to the drawing page. [A02] Click on the “Needle Kit” button. [A03] Select the type. [A04] Select the color. [A05] Select the size. [V01] Observe that the needle changes according to the user’s selections. |
| Cleanup          | Go back to the opening of the needle kit                     |

### 9.18 DM.TD.01

| TC_ID            | DM.TD.01                                                     |
|------------------|--------------------------------------------------------------|
| Purpose          | Let the user draw and design a tattoo.                       |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 2 Minutes                                                    |
| Dependency       | Select a kit on the blank page.                              |
| Setup            | The user has to be on the drawing page.                      |
| Procedure        | [A01] Go to the drawing page. [A02] Set a kit to draw. [A03] Draw using the touch screen. [V01] Observe that the user can draw on the screen. |
| Cleanup          | Set an error message                                         |

### 9.19 EM.IP.01

| TC_ID            | EM.IP.01                                                     |
|------------------|--------------------------------------------------------------|
| Purpose          | Selects a photo from the gallery.                            |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 2 Minutes                                                    |
| Dependency       | The user should allow the application to enter the gallery.  |
| Setup            | Selecting Import Photo on the drawing page.                  |
| Procedure        | [A01] Go to the drawing page. [A02] Click Import Photo. [A03] Let the application enter the gallery. [A04] Select the photo which is going to be imported. [V01] Observe that the user can pick the photo successfully. |
| Cleanup          | Go back to the drawing page                                  |

### 9.20 EM.IP.02

| TC_ID            | EM.IP.02                                                     |
|------------------|--------------------------------------------------------------|
| Purpose          | Upload photo to a blank page.                                |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 2 Minutes                                                    |
| Dependency       | The user should select a photo from the gallery.             |
| Setup            | Selecting Import Photo on the drawing page.                  |
| Procedure        | [A01] Go to the drawing page. [A02] Click Import Photo. [A03] Let the application enter the gallery. [A04] Select the photo which is going to be imported. [V01] Observe that the user can upload the photo successfully. |
| Cleanup          | Go back to the drawing page                                  |

### 9.21 EM.LYR.01

| TC_ID            | EM.LYR.01                                                    |
|------------------|--------------------------------------------------------------|
| Purpose          | User can manage and organize drawing layers.                |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | The user should select “Layers” from Editing Mode.           |
| Setup            | The user should set up some layers to manage and work on them.|
| Procedure        | [A01] Go to the drawing page. [A02] Click Editing mode. [A03] Click layers. [A04] Manage and edit layers as the user wishes. [V01] Observe that the user can edit layers successfully. |
| Cleanup          | Go back to editing mode                                      |

### 9.22 EM.SHRP.01

| TC_ID            | EM.SHRP.01                                                   |
|------------------|--------------------------------------------------------------|
| Purpose          | Sharpen, enhance the clarity and precision of drawings that the user selects. |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | The user should select “Sharpen” from Editing Mode.          |
| Setup            | The user should select a drawing or photo.                   |
| Procedure        | [A01] Go to the drawing page. [A02] Click Editing mode. [A03] Click Sharpen. [V01] Observe that the user can sharpen the photo successfully. |
| Cleanup          | Go back to editing mode                                      |

### 9.23 EM.GM.01

| TC_ID            | EM.GM.01                                                     |
|------------------|--------------------------------------------------------------|
| Purpose          | The user can access pre-existing models.                     |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | The user should select “Get Model” from Editing Mode.        |
| Setup            | The user should open Editing Mode.                           |
| Procedure        | [A01] Go to the drawing page. [A02] Click Editing mode. [A03] Click Get Model. [V01] Observe that the user can get models successfully. |
| Cleanup          | Go back to editing mode                                      |

### 9.24 EM.EXTRCMDL.01

| TC_ID            | EM.EXTRCMDL.01                                               |
|------------------|--------------------------------------------------------------|
| Purpose          | The user can utilize the capabilities to extract applied drawing models. |
| Requirements     | 3.1                                                          |
| Priority         | High                                                         |
| Estimated Time   | 1 Minute                                                     |
| Dependency       | The user should select “Extract Model” from Editing Mode.    |
| Setup            | The user should open Editing Mode.                           |
| Procedure        | [A01] Go to the drawing page. [A02] Click Editing mode. [A03] Click Extract Model. [V01] Observe that the user can extract models successfully. |
| Cleanup          | Go back to editing mode                                      |


## 10. Test Results

### 10.1 Individual Test Results

| TC ID            | Priority | Date Run  | Run By        | Result | Explanation |
|------------------|----------|-----------|---------------|--------|-------------|
| GUI.LGN_BTN.01   | High     | 25.02.2024| Aylin Akyol   | Pass   |             |
| GUI.LGN_BTN.02   | High     | 25.02.2024| Aylin Akyol   | Pass   |             |
| GUI.RGSTR_BTN.01 | High     | 01.03.2024| Çağdaş Terzi  | Pass   |             |
| GUI.RGSTR_BTN.02 | High     | 11.03.2024| Çağdaş Terzi  | Pass   |             |
| GUI.RMBC.01      | Low      | 19.03.2024| Çağdaş Terzi  | Fail   |             |
| GUI.DRWP_BTN.01  | High     | 27.03.2024| Ali Çavuş     | Pass   |             |
| GUI.SM_PNL.01    | High     | 09.04.2024| Yağan Soykan  | Pass   |             |
| GUI.PI_BTN.01    | Medium   | 18.04.2024| Aylin Akyol   | Pass   |             |
| GUI.CLLCTS_BTN.01| Medium   | 24.04.2024| Aylin Akyol   | Pass   |             |
| GUI.CSTMR_BTN.01 | Medium   | 24.04.2024| Ali Çavuş     | Pass   |             |
| GUI.CLNDR_BTN.01 | Medium   | 24.04.2024| Rıfathan Taşlı| Pass   |             |
| GUI.STNGS_BTN.01 | High     | 24.04.2024| Yağan Soykan  | Pass   |             |
| GUI.LGO_BTN.01   | High     | 24.04.2024| Çağdaş Terzi  | Pass   |             |
| DM.PK.01         | High     | 01.05.2024| Rıfathan Taşlı| Pass   |             |
| DM.PK.02         | High     | 27.03.2024| Rıfathan Taşlı| Pass   |             |
| DM.NK.01         | High     | 19.03.2024| Ali Çavuş     | Pass   |             |
| DM.NK.02         | High     | 07.05.2024| Yağan Soykan  | Pass   |             |
| DM.TD.01         | High     | 18.04.2024| Çağdaş Terzi  | Pass   |             |
| EM.IP.01         | High     | 11.05.2024| Aylin Akyol   | Pass   |             |
| EM.IP.02         | High     | 14.05.2024| Ali Çavuş     | Pass   |             |
| EM.LYR.01        | High     | 18.05.2024| Rıfathan Taşlı| Pass   |             |
| EM.SHRP.01       | High     | 21.05.2024| Yağan Soykan  | Pass   |             |
| EM.GM.01         | Medium   | 25.05.2024| Aylin Akyol   | Pass   |             |
| EM.EXTRMDL.01    | Medium   | 30.05.2024| Aylin Akyol   | Pass   |             |

### 10.2 Summary of Test Results

#### Table 1 Test Results

| Priority | Number of TCs | Executed | Passed |
|----------|----------------|----------|--------|
| High     | 17             | 17       | 17     |
| Medium   | 6              | 6        | 6      |
| Low      | 1              | 1        | 0      |
| Total    | 24             | 24       | 23     |

### 10.3 Exit Criteria

Describe here if the exit criteria were met or not.

#### Table 2 Exit Criteria

| Criteria                                    | Met or Not |
|---------------------------------------------|------------|
| 100% of the test cases are executed         | Y          |
| 95% of the test cases passed                | Y          |
| All High and Medium Priority test cases passed | Y          |

### 10.4 Known Problems

- To ensure the smooth functioning of layers, the photo dimensions must be the same.
- Remember me button doesn’t exist.
- When extracting the model, it marks all the corners, not just the corners of the tattoo.
- The crop function is not working properly.

## 11. Conclusion

In conclusion, our goal in this project is to design a specialized application for tattoo artists that is distinct from existing applications on the market. The aim is to create an application that is easier and more effective compared to tools like Procreate, tailored specifically for the needs of tattoo artists.
