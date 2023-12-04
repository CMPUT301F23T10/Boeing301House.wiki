# Project Part 4 CRC Cards

# MainActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Prompts user for username, shows in userprofile | DBConnection and UserProfileActivity |
| Holds user log in info, user can change this | itself |
| User preference of dark mode or light mode | all classes |

# UserProfileActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Generate Unique user id during login and saves it in firebase | MainActivity, DBConnection |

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
| The model class for the add edit features | AddEditController |
| Adding tags to an array for the item | ItemList |
| Removing a tag from an item | AddEditController |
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
| Manage the display of images in RecyclerView | ItemViewActivity  |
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

# OnSuccessListener
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Success listener for adding tags, called once a tag is added | AddEditFragment, MultiTagFragment |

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
| User can update username | DBConnection |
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
| Manage logic for ItemListActivity          | ItemListController              |

# ItemListController
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage and control the item list data and operations  | ItemList                       |
| Handle sorting functionality based on user input      | ItemList, SortFragment                       |
| Handle filtering functionality based on user input    | ItemList, FilterFragment                       |
| Calculate and provide the total estimated value       | ItemList, ItemListActivity                       |
| Connect to and interact with the Firestore database   | DBConnection                   |
| Add, edit, and remove items from the item list         | ItemList, Item, ItemListActivity                 |
| Handle multi-selection of items in the item list      | ItemList, ItemRecyclerAdapter, ItemListActivity  |
| Update the UI components based on changes in the data | ActivityBase                   |
| Manage and control the RecyclerView adapter           | ItemRecyclerAdapter            |
| Handle multi-tagging functionality during multi-select | Item, Tags                     |
| Communicate with the UI through callbacks             | ActivityBase, OnCompleteListener |

# ItemRecyclerAdapter
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Correctly displays items in the ItemListActivity | ItemListActivity |
| Updates items details when displayed if they were edited | ItemListActivity, AddEditFragment, ItemList |

# MultiTagFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Display a dialog for adding multiple tags, allows users to input tags through a dialog    | itself   |
| Create and manage a ChipGroup for displaying tags       | ChipGroup, Chip                    |
| Notify the hosting activity about tag interactions      | Item  |
| Pass the added tags to the hosting activity upon confirmation | ItemViewActivity |

# SortFragment
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Opens dialog to sort the items by date added, description, date, value, make, and tags | ItemListActivity, ItemList, Item |

# SortOptions
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Manage current sort order  | ItemListActivity |
| Manage current sort type   | ItemListActivity |
| Get list of sort types     | SortFragment |
| Get index of sort type     | SortFragment |

# CarouselAdapter
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Load images into carousel using the download URLS  | AddEditFragment |
| On image click it views the picture in a larger format | FullScreenImageActivity |
| Create views for items in the carousel   | ItemViewActivity |
| Display images in the carousel           | ItemViewActivity |

# FullScreenImageActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Creates the full screen image view when the user clicks on a image | ImageViewActivity |

# ItemViewActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Display details of a selected item               | Item, RecyclerView, ChipGroup |
| Allow user to edit item details                  | AddEditItemFragment           |
| Confirm changes and update the item in the list  | AddEditItemFragment, Item     |
| Delete an item and update the list               | Item, ConfirmationDialog      |
| Show a confirmation dialog for editing/deleting using alert dialogs  | Itself  |
| Handle image carousel interactions               | CarouselAdapter, FullscreenImageActivity |
| Handle menu item interactions (Edit/Delete)      | AddEditItemFragment, ConfirmationDialog |
| Delete images from Firebase storage              | DBConnection, StorageReference |
| Update UI when item details are edited           | ItemListActivity |
| Handle cancellation of editing                   | AddEditItemFragment |

# GoogleSearchThread
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Web scrapes when scanning a barcode | ScannerActivity, AddEditFragment, Item |
| Sends results too interface where it is handled | OnSearchResultListener |

# OnSearchResultListener
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Handles what to do with the Google search result | GoogleSearchThread, SearchUIRunnable |

# SearchUIRunnable
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Parses the search result title as h3 element then sends it using the interface | ScannerActivity, OnSearchResultListener,  ScannerActivity,  AddEditFragment, Item |

# Tags
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Add and delete tags from an item | Item |
| Back button to return to ItemListActivity (if using long press mode) | ItemListActivity |
| Back button to return to ItemViewActivity (if adding/editing an item) | ItemViewActivity |

# Item
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Class that represents a item object | ItemBuilder |
| Holds a items make, model, value, description, date added, serial number, comments, pictures, tags, barcode, and unique id number | ItemListAcitivty, AddEdit, AddEditFragment, ItemViewActivity, ItemList, SortFragment, SortOptions |

# ItemBuilder
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Constructs a Item with the given parameters filled in by the user | Item, AddEditFragment |
| Returns the fully built Item after setting all desired parameters | Item |

# ActivityBase
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Gives the base activities and allows the use of SnackBar | ItemListActivity |

# DBConnection
| Responsibility  | Collaborator |
| ------------- | ------------- |
| A helper class for connecting to the database | Firebase |
| Stores the unique user id in firebase so we can distinguish a user | UserProfileActivity |
| Gets the unique users items associated with their user id | Firebase, ItemListActivity |

# MainActivity
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Holds the sign in functionality of a user | DBConnection |
| Generates the unique user id upon first log in | DBConnection |
| Sets the open preference to light mode, unless changed by user | UserProfileActivity |

# OnCompleteListener 
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Listener interface (mainly) for database operations | DBConnection |

# OnItemClickListener
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Item click listener for the recycler view | ItemListActivity |

# OnItemLongClickListener
| Responsibility  | Collaborator |
| ------------- | ------------- |
| Item long click listener for RecyclerView | ItemListActivity |
