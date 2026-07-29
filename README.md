# Student Study Manager

subjects = {}

while True:
    print("\n===== Student Study Manager =====")
    print("1. Add Subject & Marks")
    print("2. View All Marks")
    print("3. Find Average")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        subject = input("Enter subject name: ")
        marks = float(input("Enter marks: "))
        subjects[subject] = marks
        print("Subject added successfully!")

    elif choice == "2":
        if subjects:
            print("\nSubjects and Marks:")
            for subject, marks in subjects.items():
                print(f"{subject}: {marks}")
        else:
            print("No records found.")

    elif choice == "3":
        if subjects:
            average = sum(subjects.values()) / len(subjects)
            print(f"Average Marks: {average:.2f}")
        else:
            print("No marks available.")

    elif choice == "4":
        print("Thank you for using Student Study Manager!")
        break

    else:
        print("Invalid choice. Try again.")
