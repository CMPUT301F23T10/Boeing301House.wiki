# Project Part 2 CRC Cards

# MainActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Bring all our functionality together  |   |
| Create our views  | Content Cell  |
| Show log in page and profile page |  |
| Display the list of items and the total cost |  |
| Have the view, delete, and camera/photo options |  |

# AddEditItemFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| The main functionality of add and edit| |
| Should change the displayed data on the main activity by editing the list view| |
| Allows users to create new items and edit them | |
| Should link to the add and edit buttons in the main activity| MainActivity |
| Adding should also be able to use the camera and scan QR codes | ScanSerialNumberFragment and ScanBarcodeFragment |

# Login/SignupActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Display the username and password text boxes for users |  |
| Users should be able to enter their own user and password to log in |  |
| Saves users profiles to firebase |  ProfileFragment |
| If they don't have an account then there should be a button to create a account |  |



