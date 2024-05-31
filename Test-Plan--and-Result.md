7. Test Plan
7.1 Introduction
7.1.1 Version Control
Version 1.0: First Version (Apr 11, 2024)
7.1.2 Overview
This section includes the test plan for CreatInk use cases and functions as determined in the SRS document.

7.1.3 Scope
This document encapsulates the test plan for use cases, test design specifications, and the corresponding test cases.

7.1.4 Terminology
GUI: Graphical User Interface
DM: Drawing Mode
EM: Editing Mode
7.2 Features to be Tested
This section lists and gives a brief description of all the major features to be tested. Each feature will have a corresponding Test Design Specification.

7.2.1 Graphical User Interface (GUI)
The GUI part is divided into four sections: Login Page, Drawing Page, Personal Menu, and Side Menu. It includes testing the functions of GUI components such as buttons, panels, and text fields.

7.2.2 Drawing Mode (DM)
This part includes test cases and the test plan for the Drawing Mode, which encompasses the Layers Panel and Drawing Kit (including pencil and needle kits).

7.2.3 Editing Mode (EM)
This part includes test cases and the test plan for Editing Mode, which is divided into Layers, Sharpen, Get Model, and Extract Model sections.

7.3 Features Not to be Tested
List all features not to be tested and explain why.
7.4 Item Pass/Fail Criteria
Describe the general rule for determining when a test case passes or fails.
7.5 Exit Criteria
100% of the test cases are executed.
95% of the test cases passed.
All high and medium priority test cases passed.
7.6 References
[Software Design Description (SDD)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-CreatInk/wiki/Software-Design-Description-(SDD))
[Software Requirements Specification (SRS)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-CreatInk/wiki/Software-Requirements-Specification-(SRS))
8. Test Design Specifications
8.1 Graphical User Interface (GUI)
8.1.1 Subfeatures to be Tested
Login Button (GUI.LGN_BTN): Verify correct and incorrect login attempts.
Register Button (GUI.RGSTR_BTN): Validate user registration.
Remember Me Box (GUI.RMBC): Ensure functionality for remembering user credentials.
Drawing Page Button (GUI.DRWP_BTN): Navigation to the drawing page.
Side Menu Panel (GUI.SM_PNL): Displaying the side menu.
Personal Info Button (GUI.PI_BTN): Access personal information.
Collections Button (GUI.CLLCTS_BTN): Display user collections.
Customers Button (GUI.CSTMR_BTN): Access customer information.
Calendar Button (GUI.CLNDR_BTN): Show the calendar.
Settings Button (GUI.STNGS_BTN): Access settings.
Logout Button (GUI.LGO_BTN): Log out of the application.
8.1.2 Test Cases
GUI.LGN_BTN.01: Enter a valid user ID and password.
GUI.LGN_BTN.02: Enter an invalid user ID and password.
GUI.RGSTR_BTN.01: Enter a unique username, email, and password.
GUI.RGSTR_BTN.02: Enter a non-unique username, email, and password.
GUI.RMBC.01: Click the "Remember Me" box.
GUI.DRWP_BTN.01: Navigate to the drawing page.
GUI.SM_PNL.01: Display the side menu.
GUI.PI_BTN.01: Show personal information.
GUI.CLLCTS_BTN.01: Show collections.
GUI.CSTMR_BTN.01: Display customers.
GUI.CLNDR_BTN.01: Show the calendar.
GUI.STNGS_BTN.01: Access settings.
GUI.LGO_BTN.01: Log out and navigate to the login screen.
8.2 Drawing Mode (DM)
8.2.1 Subfeatures to be Tested
Pencil Kit (DM.PK): Drawing tool with various pencil options.
Needle Kit (DM.NK): Drawing tool with various needle options.
Tattoo Design (DM.TD): User can draw and save the design.
8.2.2 Test Cases
DM.PK.01: Display the pencil kit panel.
DM.PK.02: Change pencil type, color, and size.
DM.NK.01: Display the needle kit panel.
DM.NK.02: Change needle type, color, and size.
DM.TD.01: Draw and design a tattoo.
8.3 Editing Mode (EM)
8.3.1 Subfeatures to be Tested
Import Photo (EM.IP): User can import a photo.
Layers (EM.LYR): Manage and organize drawing layers.
Sharpen (EM.SHRP): Enhance drawing clarity and precision.
Get Model (EM.GM): Access pre-existing drawing models.
Extract Model (EM.EXTRMDL): Extract applied drawing models.
8.3.2 Test Cases
EM.IP.01: Select a photo from the gallery.
EM.IP.02: Upload the selected photo.
EM.LYR.01: Manage and organize drawing layers.
EM.SHRP.01: Enhance the clarity and precision of drawings.
EM.GM.01: Access pre-existing drawing models.
EM.EXTRMDL.01: Extract applied drawing models.
9. Detailed Test Cases
9.1 GUI.LGN_BTN.01
TC_ID: GUI.LGN_BTN.01
Purpose: Enter a valid admin user ID and password.
Requirements: 3.1
Priority: High
Estimated Time Needed: 5 Minutes
Dependency: The application is executed.
Setup: The application should be installed on the computer.
Procedure:
Go to the login page.
Enter a valid username.
Enter the valid password for this user.
Click on the “Login” button.
Observe that the login is successful and the main page appears.
Cleanup: Go back to the previous page.
9.2 GUI.LGN_BTN.02
TC_ID: GUI.LGN_BTN.02
Purpose: Show an error message when the user enters an invalid username or password.
Requirements: 3.1
Priority: High
Estimated Time Needed: 1 Minute
Dependency: The application is executed.
Setup: The application should be installed on the computer.
Procedure:
Go to the login page.
Enter an invalid username.
Enter the invalid password for this user.
Click on the “Login” button.
Observe that the error message is shown on the screen.
Cleanup: Go back to the previous page.
... (continue with other detailed test cases in a similar format)

10. Test Results
This section will capture the outcomes of the executed test cases, detailing which tests passed, failed, and any relevant comments or observations.

11. Conclusion
This section will summarize the findings from the testing process, including overall system performance, any critical bugs identified, and recommendations for future improvements or next steps.