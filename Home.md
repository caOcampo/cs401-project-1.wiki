# Description
## A.1)

##A.2) - Classes
- AddressBookApplication: Contains main, from which the user can access all menu options and modify the AddressBook object.
- Menu: Contains methods to display various prompts, including menu options and prompts for specific items in an AddressEntry.
- AddressEntry: Contains setters, getters, and default constructor for AddressEntry objects.
- AddressBook: Contains an ArrayList of AddressEntry objects and methods to manipulate the Arraylist. This includes list, add, remove, find, and readFromFile. Reading from a file has an efficiency of O(n), since every line of a CSV file is scanned in the exact same manner.