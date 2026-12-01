
## Dorm Bill Splitter and Payment Tracker

## Project Description

The Dorm Bill Splitter and Payment Tracker is a Java-based console application designed to manage dormitory residents, slot assignments, shared bills, individual payments, and outstanding balances. The system simplifies bill allocation and payment tracking while maintaining organized records through local file storage.

## Problem Being Addressed

Manually dividing shared dormitory expenses and tracking individual payments can lead to calculation errors, inaccurate balances, misplaced records, and misunderstandings among residents. The system addresses these problems by automating bill allocation, payment tracking, and record management.

## Project Objectives

- Manage dormitory resident and slot records.
- Divide shared bills equally across occupied slots and distribute each slot's share among its occupants.
- Record individual and partial payments.
- Monitor outstanding balances by resident and slot.
- Generate reports for specific billing periods.
- Save and reload system records.
- Apply Object-Oriented Programming (OOP) concepts in Java.

## Target Users

- **Dormitory Managers** – Manage resident records, slot assignments, bills, payments, and financial reports.
- **Dormitory Residents** – Benefit from accurate bill allocations, organized payment records, and transparent outstanding balances.

The system operates through a manager-controlled console interface.

## Main Features

- **Resident Management** – Manage dormitory resident information.
- **Slot Management** – Assign residents to available dormitory slots.
- **Bill Management** – Record shared dormitory expenses.
- **Automatic Bill Allocation** – Calculate individual bill shares based on occupied slots and their occupants.
- **Payment Management** – Record individual and partial payments.
- **Resident Payment Status** – Monitor resident payments and outstanding balances.
- **Slot Balance** – View outstanding balances associated with dormitory slots.
- **Billing-Period Reports** – Generate summaries of bills, payments, and balances.
- **File Persistence** – Save and reload system records through local file storage.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 17+ | Primary programming language |
| Java Standard Library | Core application functionality |
| Java Collections Framework | Data organization and management |
| Java Object Serialization | Saving and loading records |
| Console Interface | User interaction |
| Git | Version control |
| GitHub | Repository hosting and collaboration |

## Team Members and Roles

| Team Member | Role |
|---|---|
| Calingasan, Yael John P. | Lead Programmer |
| Malubago, John Dominic M. | Team Leader |
| Montalbo, Alexander John P. | Documentation |
| Mortel, Paul Adrian M. | Design Programmer |

## OOP Concepts Demonstrated

- **Classes and Objects** – Classes such as `Resident`, `Slot`, `Bill`, and `Payment` represent real-world entities and their corresponding attributes and behaviors.

- **Encapsulation** – Private fields and controlled access through methods protect object data and maintain data integrity.

public class Resident implements Serializable {
    private static final long serialVersionUID = 1L;
    private final String id;
    private String name;
    private String slotId;
    private boolean active = true;

    Resident(String id, String name) { this.id = id; this.name = name; }

    String getId() { return id; }
    String getName() { return name; }
    void setName(String name) { this.name = name; }
    String getSlotId() { return slotId; }
    void setSlotId(String id) { slotId = id; }
    boolean isActive() { return active; }
    void setActive(boolean value) { active = value; }
}

- **Abstraction** – The abstract `Transaction` class defines common properties and behaviors shared by different transaction types.

- **Inheritance** – The `Bill` and `Payment` classes extend the `Transaction` class, allowing them to reuse common properties and methods.

- **Polymorphism** – The `description()` method is overridden by transaction subclasses to provide behavior specific to each transaction type.

The system also demonstrates additional programming concepts, including:

- Exception Handling
- Java Collections
- File Handling
- Object Serialization
- Modular Programming

## Instructions for Running the Program

### Prerequisites

- Java Development Kit (JDK) 17 or higher
- Terminal or Command Prompt
- Git (optional)

### Step 1: Download the Repository

Clone or download the project repository from GitHub.

### Step 2: Open the Project Directory

Open a terminal or command prompt in the project's root directory.

### Step 3: Compile the Program

```bash
javac -d out src/*.java
```

### Step 4: Run the Program

```bash
java -cp out Main
```

### Step 5: Use the Application

Navigate through the main menu and select the desired operation for managing residents, slots, bills, payments, and reports.

The program creates a `dorm_records.dat` file in the directory where it is launched to store system records.

The same compilation and execution commands can be used in Windows PowerShell.

## Sample Screenshots

### Main Menu

![Main Menu](screenshots/01-main-menu.png)

### Resident Management

![Resident Management](screenshots/02-add-resident.png)

### Slot Management

![Slot Management](screenshots/03-slot-assignment.png)

### Bill Allocation

![Bill Allocation](screenshots/04-bill-allocation.png)

### Payment Management

![Payment Management](screenshots/05-payment-record.png)

### Resident Payment Status

![Resident Status](screenshots/06-resident-status.png)

### Slot Balance

![Slot Balance](screenshots/07-slot-balance.png)

### Generated Report

![Billing Report](screenshots/08-billing-report.png)

## Known Limitations

- The system currently operates through a console-based interface.
- The application supports local, single-user operation only.
- The system does not support online payment gateways or online synchronization.
- The current slot-balance view uses current occupants, while historical bills retain their original resident allocations.
- The separate-class serialization format is incompatible with existing `.dat` files created by the original single-file version. Existing records should be backed up before switching versions.

## Future Improvements

- **Historical Slot Occupancy Reports** – Track previous resident assignments and changes in slot occupancy.

- **Exportable Reports** – Allow users to export billing and payment reports in PDF or CSV format.

- **Graphical User Interface (GUI)** – Develop a user-friendly graphical interface to replace the console-based system.

- **User Authentication** – Implement individual login accounts and access permissions for dormitory managers and residents.

## Project Contributors

The following members contributed to the planning, development, design, testing, and documentation of the Dorm Bill Splitter and Payment Tracker:

- Calingasan, Yael John P.
- Malubago, John Dominic M.
- Montalbo, Alexander John P.
- Mortel, Paul Adrian M.

Individual contributions and commit history can be viewed on the repository's [GitHub Contributors Page](../../graphs/contributors).
