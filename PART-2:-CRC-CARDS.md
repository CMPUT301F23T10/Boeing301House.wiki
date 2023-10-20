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

# EditDateFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to edit date |  |

# ScanSerialNumberFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to scan a serial number |  |

# ScanBarcodeFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to scan a barcode |  |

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
| Allows for users to update profiles | Profile |

# Profile
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Holds a profile's unique inventory | Inventory |
| Creates and manages tags to add to their items in inventory | TagList |

# Inventory
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Contains filter controls | FilterController |
| Contains sort controls | SortController |
| Manages items | Item |

# TagList
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Add and delete tags from an item | Item |

# Item
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Holds item picture |  |
| Holds item description |  |
| Holds item date |  |
| Holds tags associated with item |  |
| Holds unique item barcode | Barcode |
| Holds unique item id number |  |

# FilterController
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allows user to filter inventory items | MainActivity |

# SortMenuFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allows user to sort inventory items through menu | MainActivity  |

# ScannableSerialNumber
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Interface to get each serial number of a item |  |

# Barcode
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Takes ID number from Item to use in ScannableBarcode | ScannableBarcode |

# ScannableBarcode
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Gets a scannable barcode from an item ID number |  AddEditItemFragment |
