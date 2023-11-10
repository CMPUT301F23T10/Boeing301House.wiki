# Project Part 2 CRC Cards

# MainActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Bring all our functionality together  |   |
| Create our views  |  |
| Show log in page and profile page | UserProfileActivity |
| Display the list of items and the total cost | ItemListActivity |
| Have the view, delete, and camera/photo options | AddEditItemFragment |

# AddEditItemFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| The main functionality of add and edit | |
| Should change the displayed data on the main activity by editing the list view | MainActivity |
| Allows users to create new items and edit them | |
| Should link to the add button in the main activity | MainActivity |
| Should link to the edit button in the itemview activity | ItemViewActivity |
| Adding should also be able to use the camera and scan QR codes | ScanSerialNumberFragment and ScanBarcodeFragment |

# ItemListActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Should show our item list and how other sorting and filtering functionalities related to it |  |
| Should be able to see item details | ItemViewActivity |
| User should be able to sort items through the sort menu (drop down..) | SortMenuFragment |
| User should also be able to filter items by date | FilterFragment |
| User should be able to filter items by search | |

# ItemViewActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Opens the details of a item | |
| User can go back to main page with back button | MainActivity |
| User can edit details of current selected item using edit button | AddEditItemFragment |
| User can delete current selected item | |

# Item
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Class that represents a item object | |
| Used in ItemListActivity and ItemViewActivity | |
| Holds item make | |
| Holds item model | |
| Holds item value | |
| Holds item description | |
| Holds item date | |
| Holds item serial number | |
| Holds item comment | |
| Holds item id | |

# SortMenuFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Sort the items through a sorting menu |  |

//# FilterMenuFragment
//| Responsibility  | Collaborator |
//| ------------- | ------------- |
//| Filter the item list based on the selected filters |  |
//| User should be able to select multiple filters at once from filter menu |  |

# FilterFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to filter by date | |

//# EditDateFragment
//| Responsibility  | Collaborator |
//| ------------- | ------------- |
//| Allow users to edit date |  |

# ScanSerialNumberFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to scan a serial number |  |

# ScanBarcodeFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to scan a barcode |  |

# setUpProfileActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Generate Unique user id during login | Profile <br> MainActivity |

# UserProfileActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Displays the users profiles |  |
| Allows for users to update username | |
| User can exit back to mainactivity | MainActivity |

# Profile
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Contains user's user id | setUpProfileActivity |
| Holds a profile's unique inventory | Inventory |
| Creates and manages tags to add to their items in inventory | TagList |

# Inventory
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Contains filter controls | FilterController |
| Contains sort controls | SortController |
| Manages items | Item |

# TagsFragment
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
