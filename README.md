# Contact Book App:-
contacts = {}   # dictionary to store contacts

def add_contact():
    name = input("Enter Name: ").title()
    phone = input("Enter Phone Number: ")
    email = input("Enter Email: ")
    address = input("Enter Address: ")

    contacts[name] = {
        "Phone": phone,
        "Email": email,
        "Address": address
    }
    print("\nContact added successfully!\n")


def view_contacts():
    if not contacts:
        print("\nNo contacts found.\n")
        return
    
    print("\n===== CONTACT LIST =====")
    for name, info in contacts.items():
        print(f"\nName    : {name}")
        print(f"Phone   : {info['Phone']}")
        print(f"Email   : {info['Email']}")
        print(f"Address : {info['Address']}")
    print()


def search_contact():
    name = input("Enter name to search: ").title()
    if name in contacts:
        print("\n----- Contact Found -----")
        print(f"Name    : {name}")
        print(f"Phone   : {contacts[name]['Phone']}")
        print(f"Email   : {contacts[name]['Email']}")
        print(f"Address : {contacts[name]['Address']}\n")
    else:
        print("\nContact not found.\n")


def update_contact():
    name = input("Enter name to update: ").title()
    if name in contacts:
        print("\nLeave field empty to keep previous value.")
        phone = input("New Phone (optional): ") or contacts[name]["Phone"]
        email = input("New Email (optional): ") or contacts[name]["Email"]
        address = input("New Address (optional): ") or contacts[name]["Address"]

        contacts[name] = {
            "Phone": phone,
            "Email": email,
            "Address": address
        }
        print("\nContact updated successfully!\n")
    else:
        print("\nContact not found.\n")


def delete_contact():
    name = input("Enter name to delete: ").title()
    if name in contacts:
        del contacts[name]
        print("\nContact deleted successfully!\n")
    else:
        print("\nContact not found.\n")


def menu():
    while True:
        print("===== CONTACT BOOK MENU =====")
        print("1. Add Contact")
        print("2. View All Contacts")
        print("3. Search Contact")
        print("4. Update Contact")
        print("5. Delete Contact")
        print("6. Exit")

        choice = input("Enter your choice (1-6): ")

        if choice == "1":
            add_contact()
        elif choice == "2":
            view_contacts()
        elif choice == "3":
            search_contact()
        elif choice == "4":
            update_contact()
        elif choice == "5":
            delete_contact()
        elif choice == "6":
            print("\nThank you for using Contact Book!")
            break
        else:
            print("\nInvalid choice! Try again.\n")
✔ Add Contact
✔ View All Contacts
