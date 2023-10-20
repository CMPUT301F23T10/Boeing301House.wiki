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

# ItemListActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Should show our item list and how other sorting and filtering functionalities related to it |  |
| Should be able to see item details | ViewItemDetailsFragment |
| User should be able to sort items through the sort menu (drop down..) | SortMenuFragment |
| User should also be able to filter items | FilterMenuFragment |

# ViewItemDetailsFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Opens the details of a item |  |

# SortMenuFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Sort the items through a sorting menu |  |

# FilterMenuFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Filter the item list based on the selected filters |  |
| User should be able to select multiple filters at once from filter menu |  |

# FilterDateFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to filter by date | FilterMenuFragment |






# Login/SignupActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Display the username and password text boxes for users |  |
| Users should be able to enter their own user and password to log in |  |
| Saves users profiles to firebase |  ProfileFragment |
| If they don't have an account then there should be a button to create a account |  |

# ProfileFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Displays the users profiles |  |
| Allows for users to update profiles | |

### DO REST OF PROFILES BELOW THERES TOO MANY

# Profile
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Hold the unique id of each profile |  |
| Possibly each profile should have its own data base so we can store their own data separately |  |

# inventory
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Contains the items, item count, filter and sort controls | FilterController and SortMenuFragment |

# FilterController 
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Adds the filter to the list of items|  |

# SortMenuFragment 
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Sorts the items list by the selection |  |

# Item
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Should be able to hold multiple images, texts, date added, tags, bar code, and id of each item |  |
| Should allow user to easily keep track of each item they add |
| Tags should be able to identify with each item | TagList |
| Bar code is unique to each item | Barcode |

# TagList
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Add tags to a item |  |
| Be able to delete a tag from a item |  |

# ScanableSerialNumber
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Interface to get each serial number of a item |  |

# Barcode
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Generate for unique number for each item |  |

# ScannableBarcode
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Holds methods to be implemented in the Barcode class |  |
| 













