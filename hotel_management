import pandas as pd
import matplotlib.pyplot as plt

#LOGIN PAGE
def login():
    """
    Login function to access the hotel database.
    Only allows correct username and password.
    """
    USERNAME = "admin"
    PASSWORD = "1234"

    print("Royal Orchid Hotel")
    print("Located in Jaipur, Rajasthan")
    print("To access the database, please login\n")

    while True:
        username = input("Enter Username: ")
        password = input("Enter Password: ")

        if username == USERNAME and password == PASSWORD:
            print("Login successful! Redirecting to main page...\n")
            return True
        else:
            print("Invalid username or password. Try again.\n")


#LOAD DATA
def loadData():
    """
    Load hotel data from CSV file.
    If file does not exist, create an empty DataFrame.
    """
    try:
        df = pd.read_csv("C:/abc/hotel.csv")
        print("Data loaded successfully!\n")
    except FileNotFoundError:
        print("File not found! Creating a new empty database.")
        df = pd.DataFrame(columns=[
            "BookingID", "Name", "Phone", "CheckInDate",
            "CheckOutDate", "RoomType", "RoomNo",
            "NoOfDays", "FinalAmount"
        ])
        df.to_csv("hotel.csv", index=False)
    return df


#SAVE CHANGES
def saveChanges(df):
    """
    Ask the user whether to save changes to the CSV database.
    """
    while True:
        choice = input("Do you want to save changes to the database? (yes/no): ").strip().lower()
        if choice == 'yes':
            df.to_csv("C:/abc/hotel.csv", index=False)
            print("Changes saved successfully!\n")
            break
        elif choice == 'no':
            print("Changes were not saved to the database.\n")
            break
        else:
            print("Invalid input. Please enter yes or no.\n")


#MODIFY DATA
def modifyData(df):
    """
    Menu-driven function to add or delete bookings.
    Calculates final amount automatically.
    """
    room_rates = {
        "Single": 2000,
        "Double": 3500,
        "Deluxe": 5000,
        "Suite": 8000
    }

    while True:
        print("Modify Data Menu")
        print("Enter 1 to Add Booking")
        print("Enter 2 to Delete Booking")
        print("Enter 3 to Go Back")

        choice = input("Enter your choice: ")

        if choice == '1':
            bookingID = int(input("Enter Booking ID: "))
            if bookingID in df['BookingID'].values:
                print("Booking ID already exists! Cannot add.\n")
                continue

            name = input("Enter Customer Name: ")
            phone = input("Enter Phone Number: ")

            print("\nEnter Check-In and Check-Out Day (1–31)")
            checkInDay = int(input("Enter Check-In Day: "))
            checkOutDay = int(input("Enter Check-Out Day: "))

            if checkOutDay <= checkInDay:
                print("Invalid dates! Check-Out Day must be after Check-In Day.\n")
                continue

            noOfDays = checkOutDay - checkInDay

            roomType = input("Enter Room Type (Single/Double/Deluxe/Suite): ").capitalize()
            if roomType not in room_rates:
                print("Invalid Room Type! Please enter a valid type.\n")
                continue

            roomNo = int(input("Enter Room Number: "))

            print("\nRoom Rates (per day):")
            for k, v in room_rates.items():
                print(k, ":", "₹", v)

            finalAmount = round(room_rates[roomType] * noOfDays * 1.12, 2)

            df.loc[len(df)] = [
                bookingID, name, phone, checkInDay, checkOutDay,
                roomType, roomNo, noOfDays, finalAmount
            ]

            print("\nBooking added successfully!")
            print("Total Amount (including tax):", "₹", finalAmount, "\n")

            saveChanges(df)

        elif choice == '2':
            bookingID = int(input("Enter Booking ID to delete: "))
            if bookingID in df['BookingID'].values:
                df = df.drop(df[df['BookingID'] == bookingID].index)
                print("Booking deleted successfully!\n")
                saveChanges(df)
            else:
                print("Booking ID not found!\n")

        elif choice == '3':
            print("Going back to main page...\n")
            break

        else:
            print("Invalid choice. Please enter 1, 2, or 3.\n")

    return df



#DATA ANALYSIS FUNCTION
def dataAnalysis(df):
    """
    Menu-driven function for analyzing hotel data:
    Display data, show vacant rooms, sort, total/average/highest/lowest bill.
    """
    # Define all room numbers
    all_rooms = [101, 102, 103, 104, 105, 106, 107, 108, 109, 110]

    while True:
        print("\n--- Data Analysis Menu ---")
        print("Enter 1 to Display Full Data")
        print("Enter 2 to Show Vacant Rooms")
        print("Enter 3 to Sort Data by Booking ID")
        print("Enter 4 to Show Total Earnings")
        print("Enter 5 to Show Average Bill Amount")
        print("Enter 6 to Show Highest Bill")
        print("Enter 7 to Show Lowest Bill")
        print("Enter 8 to Go Back")

        choice = input("Enter your choice: ")

        if choice == '1':
            print("\nFull Booking Data:\n")
            print(df)

        elif choice == '2':
            booked_rooms = df["RoomNo"].tolist()
            vacant_rooms = [room for room in all_rooms if room not in booked_rooms]
            print("\nVacant Rooms are:", vacant_rooms)

        elif choice == '3':
            sorted_df = df.sort_values("BookingID")
            print("\nData Sorted by Booking ID:\n")
            print(sorted_df)

        elif choice == '4':
            total = df["FinalAmount"].sum()
            print("\nTotal Earnings of Hotel: Rs.", total)

        elif choice == '5':
            avg = df["FinalAmount"].mean()
            print("\nAverage Bill Amount: Rs.", round(avg, 2))

        elif choice == '6':
            high = df["FinalAmount"].max()
            print("\nHighest Bill Amount: Rs.", high)

        elif choice == '7':
            low = df["FinalAmount"].min()
            print("\nLowest Bill Amount: Rs.", low)

        elif choice == '8':
            print("\nReturning to Main Menu...")
            break

        else:
            print("Invalid choice! Please enter a number between 1 and 8.")




#VISUALIZATION FUNCTION
def visualization(df):
    """
    Menu-driven function to plot graphs using matplotlib:
    Histogram, Bar Chart, Line Chart.
    """
    while True:
        print("\n--- Visualization Menu ---")
        print("Enter 1 to Plot Line Chart of Booking IDs vs Final Amount")
        print("Enter 2 to Plot Bar Chart of Number of Bookings per Check-In Day")
        print("Enter 3 to Plot Pie Chart of Bookings by Room Type")
        print("Enter 4 to Go Back")

        choice = input("Enter your choice: ")

        if choice == '1':
            plt.figure(figsize=(8,5))
            plt.plot(df["BookingID"], df["FinalAmount"], marker='o', linestyle='-', color='blue')
            plt.title("Final Amount per Booking ID")
            plt.xlabel("Booking ID")
            plt.ylabel("Final Amount (₹)")
            plt.grid(axis='y', linestyle='--', alpha=0.7)
            plt.show()

        elif choice == '2':
            checkin_counts = df["CheckInDate"].value_counts().sort_index()
            plt.figure(figsize=(8,5))
            plt.bar(checkin_counts.index, checkin_counts.values, color='green', edgecolor='black')
            plt.title("Number of Bookings per Check-In Day")
            plt.xlabel("Check-In Day")
            plt.ylabel("Number of Bookings")
            plt.grid(axis='y', linestyle='--', alpha=0.7)
            plt.show()


        elif choice == '3':
            room_counts = df["RoomType"].value_counts()
            plt.figure(figsize=(6,6))
            plt.pie(room_counts.values, labels=room_counts.index, autopct='%1.1f%%', startangle=140, colors=['skyblue','orange','green','red'])
            plt.title("Percentage of Bookings by Room Type")
            plt.show()

        elif choice == '4':
            print("Returning to Main Menu...")
            break
        else:
            print("Invalid choice! Please enter 1, 2, 3, or 4.")







#MAIN PAGE
def mainPage(df):
    """
    Main menu page to navigate between Modify Data, Data Analysis, Visualization, or Exit.
    """
    while True:
        print("Main Page")
        print("Enter 1 to Modify Data")
        print("Enter 2 to Perform Data Analysis")
        print("Enter 3 for Visualization")
        print("Enter 4 to Exit")

        choice = input("Enter your choice: ")

        if choice == '1':
            df = modifyData(df)
        elif choice == '2':
            dataAnalysis(df)
        elif choice == '3':
            visualization(df)
        elif choice == '4':
            print("Exiting program. Goodbye!")
            break
        else:
            print("Invalid choice. Please enter 1, 2, 3, or 4.\n")


#MAIN FUNCTION
def main():
    """
    Main function to run the hotel management system.
    """
    if login():
        df = loadData()
        mainPage(df)


# Run the program
main()

