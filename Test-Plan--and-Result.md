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

## 9. Test Procedures

### 9.1 Introduction

#### 9.1.1 Purpose

The purpose of this document is to provide a detailed description of test cases, test data, test inputs, and expected results for testing the CreatInk application.

#### 9.1.2 Scope

The scope of this document includes functional and non-functional test cases for the CreatInk application.

### 9.2 Test Procedures

| TC ID            | Procedure Description                                                                                                                                                                                                                       |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GUI.LGN_BTN.01   | **Objective:** Verify successful login with valid credentials. **Precondition:** User is on the login page. **Procedure:** [A01] Enter a valid user ID and password. [A02] Click the login button. [V01] Observe successful login. |
| GUI.LGN_BTN.02   | **Objective:** Verify error message with invalid credentials. **Precondition:** User is on the login page. **Procedure:** [A01] Enter an invalid user ID and password. [A02] Click the login button. [V01] Observe error message. |
| GUI.RGSTR_BTN.01 | **Objective:** Verify successful registration with unique credentials. **Precondition:** User is on the registration page. **Procedure:** [A01] Enter a unique username, email, and password. [A02] Click the register button. [V01] Observe successful registration. |
| GUI.RGSTR_BTN.02 | **Objective:** Verify error message with non-unique credentials. **Precondition:** User is on the registration page. **Procedure:** [A01] Enter a non-unique username, email, and password. [A02] Click the register button. [V01] Observe error message. |
| GUI.RMBC.01      | **Objective:** Verify the remember me function. **Precondition:** User is on the login page. **Procedure:** [A01] Click the remember me box. [A02] Enter valid user ID and password. [A03] Click the login button. [V01] Observe that user information is saved. |
| GUI.DRWP_BTN.01  | **Objective:** Verify navigation to drawing page. **Precondition:** User is on the main page. **Procedure:** [A01] Click the drawing page button. [V01] Observe that the user is navigated to the drawing page. |
| GUI.SM_PNL.01    | **Objective:** Verify side menu display. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click the side menu button. [V01] Observe that the side menu is displayed. |
| GUI.PI_BTN.01    | **Objective:** Verify personal info display. **Precondition:** User is on the main page. **Procedure:** [A01] Click the personal info button. [V01] Observe that personal info is displayed. |
| GUI.CLLCTS_BTN.01| **Objective:** Verify collections display. **Precondition:** User is on the main page. **Procedure:** [A01] Click the collections button. [V01] Observe that collections are displayed. |
| GUI.CSTMR_BTN.01 | **Objective
| GUI.CSTMR_BTN.01 | **Objective:** Verify customers display. **Precondition:** User is on the main page. **Procedure:** [A01] Click the customers button. [V01] Observe that customers are displayed. |
| GUI.CLNDR_BTN.01 | **Objective:** Verify calendar display. **Precondition:** User is on the main page. **Procedure:** [A01] Click the calendar button. [V01] Observe that the calendar is displayed. |
| GUI.STNGS_BTN.01 | **Objective:** Verify settings display. **Precondition:** User is on the main page. **Procedure:** [A01] Click the settings button. [V01] Observe that the settings are displayed. |
| GUI.LGO_BTN.01   | **Objective:** Verify successful logout. **Precondition:** User is logged in. **Procedure:** [A01] Click the logout button. [V01] Observe that the user is logged out and navigated to the login page. |
| DM.PK.01         | **Objective:** Verify pencil kit display. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click the pencil kit button. [V01] Observe that the pencil kit panel is displayed. |
| DM.PK.02         | **Objective:** Verify pencil type change. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click the pencil kit button. [A02] Select type, color, and size. [V01] Observe that the pencil type changes accordingly. |
| DM.NK.01         | **Objective:** Verify needle kit display. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click the needle kit button. [V01] Observe that the needle kit panel is displayed. |
| DM.NK.02         | **Objective:** Verify needle type change. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click the needle kit button. [A02] Select type, color, and size. [V01] Observe that the needle type changes accordingly. |
| DM.TD.01         | **Objective:** Verify tattoo design functionality. **Precondition:** User is on the drawing page. **Procedure:** [A01] Select a kit. [A02] Draw using the kit. [V01] Observe that the drawing appears on the screen. |
| EM.IP.01         | **Objective:** Verify photo selection from gallery. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click import photo. [A02] Select a photo from the gallery. [V01] Observe that the photo is selected successfully. |
| EM.IP.02         | **Objective:** Verify photo upload to blank page. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click import photo. [A02] Select a photo from the gallery. [V01] Observe that the photo is uploaded successfully. |
| EM.LYR.01        | **Objective:** Verify layer management functionality. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click editing mode. [A02] Click layers. [A03] Manage and organize layers. [V01] Observe that the user can manage and organize layers successfully. |
| EM.SHRP.01       | **Objective:** Verify sharpening functionality. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click editing mode. [A02] Click sharpen. [V01] Observe that the drawing is sharpened successfully. |
| EM.GM.01         | **Objective:** Verify access to pre-existing models. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click editing mode. [A02] Click get model. [V01] Observe that pre-existing models are accessed successfully. |
| EM.EXTRMDL.01    | **Objective:** Verify model extraction functionality. **Precondition:** User is on the drawing page. **Procedure:** [A01] Click editing mode. [A02] Click extract model. [V01] Observe that the model is extracted successfully. |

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
