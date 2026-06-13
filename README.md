# Hotel Reservation System

A Java Swing GUI application for managing hotel reservations.

---

## Features

- **Create Hotel** — Set up a new hotel with Standard, Deluxe, and Executive rooms (up to 50 rooms total)
- **Manage Hotel** — Rename the hotel, add/remove rooms, update room base price, apply date-based price modifiers, and cancel reservations
- **View Hotel** — Check high-level hotel info and drill down into specific dates, rooms, and reservations
- **Simulate Booking** — Book a room for a guest with optional discount codes

### Room Types & Pricing

| Type      | Multiplier | Example (base 1,299) |
|-----------|------------|----------------------|
| Standard  | 1.00×      | ₱1,299.00/night      |
| Deluxe    | 1.20×      | ₱1,558.80/night      |
| Executive | 1.35×      | ₱1,753.65/night      |

### Discount Codes

| Code          | Benefit                                                    |
|---------------|------------------------------------------------------------|
| `I_WORK_HERE` | 10% off total price                                        |
| `STAY4_GET1`  | First night free (requires 5+ night stay)                  |
| `PAYDAY`      | 7% off total price (stay must cover day 15 or day 30)      |

---

## Project Structure

```
hotel-reservation-system/
├── src/
│   ├── HRSDriver.java           # Entry point — run this
│   ├── HotelReservationGUI.java # View layer (Swing GUI)
│   ├── HRSController.java       # Controller layer (MVC)
│   ├── Hotel.java               # Hotel model
│   ├── Room.java                # Abstract room model
│   ├── StandardRoom.java        # Standard room (1.0× rate)
│   ├── DeluxeRoom.java          # Deluxe room (1.2× rate)
│   ├── ExecutiveRoom.java       # Executive room (1.35× rate)
│   ├── Reservation.java         # Reservation model
│   └── HRS.java                 # Original CLI driver (reference)
├── archive/
│   └── MCO1/                    # Earlier CLI-only version (MCO1)
├── .gitignore
└── README.md
```

---

## Requirements

- **Java 8 or later** (tested on Java 11+)
- No external libraries — uses only the Java standard library and Swing

---

## How to Run

### Option 1 — Command Line (recommended)

1. Open a terminal and navigate to the project root.

2. Compile all source files:

   ```bash
   cd src
   javac *.java
   ```

3. Run the application:

   ```bash
   java HRSDriver
   ```

The main menu window will appear.

### Option 2 — VS Code

1. Install the **Extension Pack for Java** (Microsoft).
2. Open the `src/` folder in VS Code.
3. Open `HRSDriver.java` and click **Run** (▶) above the `main` method.

### Option 3 — IntelliJ IDEA

1. Open the project root as a new project.
2. Mark the `src/` folder as **Sources Root** (right-click → Mark Directory as → Sources Root).
3. Run `HRSDriver`.

---

## Usage Walkthrough

1. **Create a hotel** — Click "Create Hotel", enter a hotel name and the number of rooms per type, then click "Finish".
2. **Book a room** — Click "Simulate Booking", select a hotel, enter guest details and dates, choose a room, optionally enter a discount code, and confirm.
3. **Manage a hotel** — Click "Manage Hotel" to rename the hotel, adjust rooms, update pricing, or remove a reservation.
4. **View hotel info** — Click "View Hotel" to see occupancy by date, room details, and reservation summaries.

---

## Design

The application follows the **MVC (Model-View-Controller)** pattern:

| Layer      | Class(es)                                          |
|------------|----------------------------------------------------|
| Model      | `Hotel`, `Room`, `StandardRoom`, `DeluxeRoom`, `ExecutiveRoom`, `Reservation` |
| View       | `HotelReservationGUI`                              |
| Controller | `HRSController`                                    |
| Driver     | `HRSDriver`                                        |
