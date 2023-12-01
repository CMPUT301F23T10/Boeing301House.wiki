# Project Part 4 CRC Cards

# MainActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Prompts user for username, shows in userprofile | Firebase and UserProfileActivity |

# setUpProfileActivity (NOT YET IMPLEMENTED)
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Generate Unique user id during login | Profile <br> MainActivity |

# Profile
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Contains user's user id | setUpProfileActivity |
| Holds a profile's unique inventory | Inventory |
| Creates and manages tags to add to their items in inventory | TagList |

# ItemListActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Should be able to see item details | ItemViewActivity |
| User should be able to sort items through the sort menu (drop down..) | SortFragment |
| User should also be able to filter items by date | FilterFragment |
| User should be able to check out their profile | UserProfileActivity |
| User should be able to filter by description or make using search bar | Itself |
| User should be able to add a new Item | AddEditItemFragment |
| User should be able to long press to delete or add tags to multiple items at once | Itself |

# AddEdit
| Responsibility  | Collaborator |
| ------------- | ------------- |
| The model class for the add edit features | |
| Adding tags to an array for the item | |
| Removing a tag from an item | |
| Adding images from camera app or gallery to firebase | AddEditFragment, ItemViewActivity |
| Deleteing images from firebase and locally | addEditFragment, ItemViewActivity |

# AddEditController
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage the AddEdit screen logic  | Android Views (View)           |
| Handle user input and interactions| AddEditImageAdapter            |
| Manage communication with the database | DBConnection, AddEdit         |
| Track and manage image-related data | AddEditImageAdapter |
| Control the addition and removal of tags | AddEditInputHelper |
| Manage the addition and deletion of photos | AddEditImageAdapter |
| Coordinate with Firebase for photo operations | DBConnection                |

# AddEditImageAdapter
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage the display of images in RecyclerView | IDK WHERE  |
| Handle user interactions with images     | ImageSelectListener       |
| Load and display images using Glide      | AddEditImageAdapter |

# AddEditInputHelper
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Validate user input fields and display errors   | AddEditFragment     |
| Create and manage Material Date Picker           | AddEditFragment |
| Display informational messages using Snackbar    | AddEditFragment  |

# AddEditItemFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Should change the displayed data on the item by editing the item view and in turn list view | ItemListActivity and ItemViewActivity |
| Adding should also be able to use the camera and scan QR codes | ScanSerialNumberFragment and ScanBarcodeFragment |
| Changes Item object properties | Item |

# ImageSelectListener
| Responsibility  | Collaborator |
| ------------- | ------------- |
| On the image click behaviour | ItemViewActivity, AddEditFragment |

# OnSelectListener
| Responsibility  | Collaborator |
| ------------- | ------------- |
| what | idk |

# ScanTransform
| Responsibility  | Collaborator |
| ------------- | ------------- |
| not being used rn | |

# ScannerActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage camera setup and control                  | AddEditFragment |
| Capture and analyze images for text recognition   | AddEditFragment |
| Capture and analyze images for barcode scanning   | AddEditFragment |

# ItemViewActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| User can go back to main page with back button | ItemListActivity |
| User can edit details of current selected item using edit button | AddEditItemFragment |
| User can delete current selected item | Itself |

# UserProfileActivity 
| Responsibility  | Collaborator |
| ------------- | ------------- |
| User can update username | Firebase |
| User can exit back to main page | ItemListActivity |

# SortFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Sorts ItemListActivity given the sort type specified by user | ItemListActivity |
| Check Item object to determine Item attributes to be ordered | Item |

# FilterFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Display filter options to the user               | itself|
| Allow the user to select date range and or tags           | itself |
| Notify the listener when filter is confirmed     | OnFilterFragmentInteractionListener |
| Display a dialog for filter options              | AlertDialog.Builder            |
| Filter the item list based on the selected filters | ItemListActivity  |
| User should be able to select multiple filters at once from filter menu | itself |
| Check Item object to determine Item date to be ordered | Item |

# ItemList
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage a list of {@link Item} objects             | ItemListController|
| Handle filtering and sorting of the item list     | FilterFragment, SortFragment|
| Calculate total estimated value of items          | ItemListActivity |
| Remove selected items from the list locally and on firebase  | ItemListActivity, Item |
| Clear filters applied to the item list            | ItemListController, ItemListActivity |
| Sort the list of items based on specified criteria | ItemListController, ItemListActivity |

# ItemListActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage and display the list of items               | ItemRecyclerAdapter             |
| Handle adding and editing of items                 | AddEditItemFragment             |
| Establish and manage the connection to the database | DBConnection                    |
| Apply filters to the list of items                  | FilterFragment                  |
| Sort the list of items based on criteria            | SortFragment                    |
| Manage tagging functionality during multi-selection | MultiTagFragment                |
| Navigate to ItemViewActivity for detailed view      | ItemViewActivity                |
| Navigate to UserProfileActivity for user profile    | UserProfileActivity             |
| Interact with individual Item objects               | Item                            |
| Manage business logic for ItemListActivity          | ItemListController              |

# Inventory (NOT YET IMPLEMENTED)
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Contains filter controls | FilterController |
| Contains sort controls | SortController |
| Manages items | Item |

# TagsFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Add and delete tags from an item | Item |
| Back button to return to ItemListActivity (if using long press mode) | ItemListActivity |
| Back button to return to ItemViewActivity (if adding/editing an item) | ItemViewActivity |

# Item (PARTIALLY IMPLEMENTED)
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
| Holds item picture |  |
| Holds tags associated with item |  |
| Holds unique item barcode | Barcode |
| Holds unique item id number |  |

# ScannableSerialNumber (NOT YET IMPLEMENTED)
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Interface to get each serial number of a item |  |

# ScanSerialNumberFragment (NOT YET IMPLEMENTED)
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to scan a serial number |  |

# ScannableBarcode (NOT YET IMPLEMENTED)
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Gets a scannable barcode from an item ID number |  AddEditItemFragment |

# ScanBarcodeFragment (NOT YET IMPLEMENTED)
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Allow users to scan a barcode |  |

# Barcode (NOT YET IMPLEMENTED)
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Takes ID number from Item to use in ScannableBarcode | ScannableBarcode |
