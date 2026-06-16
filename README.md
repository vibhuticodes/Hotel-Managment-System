# 🏨 Hotel Management System

A **Python-based console application** to manage hotel bookings for *Royal Orchid Hotel, Jaipur*. The system handles login authentication, booking management, data analysis, and visual reports — all stored in a local CSV database.

---

## 📌 Features

- 🔐 **Secure Login** — Username & password protected access
- ➕ **Add Bookings** — Record guest details, room type, check-in/check-out days, and auto-calculate bill with 12% tax
- ❌ **Delete Bookings** — Remove records by Booking ID
- 💾 **CSV Database** — All data persisted in a local CSV file
- 📊 **Data Analysis** — View full data, vacant rooms, sorted records, total/average/highest/lowest earnings
- 📈 **Visualizations** — Line chart, bar chart, and pie chart using Matplotlib

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.x | Core programming language |
| Pandas | Data storage and analysis |
| Matplotlib | Data visualization (charts) |
| CSV | Lightweight file-based database |

---

## 📁 Project Structure

```
hotel-management-system/
│
├── hotel_management        # Main source code
├── hotel.csv               # Auto-generated CSV database (created on first run)
└── README.md               # Project documentation
```

---

## ⚙️ Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/vibhuticodes/hotel-management-system.git
cd hotel-management-system
```

### 2. Install Required Libraries
```bash
pip install pandas matplotlib
```

### 3. Run the Program
```bash
python hotel_management
```

---

## 🔑 Default Login Credentials

| Field | Value |
|-------|-------|
| Username | `admin` |
| Password | `1234` |

---

## 🏠 Room Types & Rates

| Room Type | Rate per Day |
|-----------|-------------|
| Single | ₹2,000 |
| Double | ₹3,500 |
| Deluxe | ₹5,000 |
| Suite | ₹8,000 |

> **Note:** A 12% tax is automatically added to all bookings.

---

## 📊 Data Analysis Options

Once logged in, the **Data Analysis** menu provides:

1. Display full booking data
2. Show vacant rooms (out of rooms 101–110)
3. Sort data by Booking ID
4. Total hotel earnings
5. Average bill amount
6. Highest bill
7. Lowest bill

---

## 📈 Visualization Options

The **Visualization** menu generates:

1. **Line Chart** — Booking IDs vs Final Amount
2. **Bar Chart** — Number of bookings per Check-In Day
3. **Pie Chart** — Percentage of bookings by Room Type

---

## 📋 CSV Data Format

The database file (`hotel.csv`) stores data in the following format:

| Column | Description |
|--------|-------------|
| BookingID | Unique booking identifier |
| Name | Guest name |
| Phone | Contact number |
| CheckInDate | Check-in day (1–31) |
| CheckOutDate | Check-out day (1–31) |
| RoomType | Single / Double / Deluxe / Suite |
| RoomNo | Room number (101–110) |
| NoOfDays | Duration of stay |
| FinalAmount | Total bill including 12% tax |