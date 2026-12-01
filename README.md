## Dorm Bill Splitter and Payment Tracker

## Project Description

The **Dorm Bill Splitter and Payment Tracker** is a Java-based console application built to streamline dormitory expense management. It organizes resident records, slot assignments, shared bills, individual payments, and outstanding balances through automated slot-based bill splitting and persistent local file storage (`dorm_records.dat`).

## Problem Being Addressed

Managing shared dormitory expenses—such as rent, electricity, water, and internet—using notebooks, chat threads, or manual spreadsheets often leads to miscalculations, misplaced records, and disputes among residents. These challenges intensify when multiple residents share a single slot, occupants move or change slots, or payments are made partially across different dates. This system eliminates manual guesswork through automated, cent-accurate bill allocation and structured payment tracking.

## Project Objectives

- Manage dormitory resident profiles and slot assignments, including multiple occupants per slot.
- Divide shared bills equally across occupied slots and distribute each slot's share evenly among its assigned residents.
- Record full, partial, and excess individual payments with transaction dates.
- Monitor real-time outstanding balances and payment statuses by resident and by slot.
- Generate consolidated financial summaries for specific billing periods.
- Persist and reload all dormitory records automatically using local file storage.
- Apply core Object-Oriented Programming (OOP) principles in Java.

## Target Users

- **Dormitory Managers** – Operate the manager-controlled console application to register residents, manage slot occupancy, record shared bills, log payments, and generate period reports.
- **Dormitory Residents** – Review their individual bill shares, payment histories, and remaining or excess balances through the locally operated console with the dorm manager's assistance.

The system operates locally through a single manager-controlled console interface without requiring individual user accounts.

## Main Features

- **Resident Management** – Add, update, search, deactivate (while retaining billing history), or safely remove dormitory resident records.
- **Slot Management** – Create dormitory slots, assign or unassign multiple residents per slot, and view slot occupancy directories.
- **Bill Management** – Record, update, delete, and view shared dormitory expenses categorized by bill type and billing period.
- **Automatic Bill Allocation** – Split bills equally across occupied slots first, then divide each slot's share among its occupants using exact integer-cent arithmetic to prevent rounding errors.
- **Payment Management** – Log dated individual payments, view payment histories, and remove or correct erroneous entries.
- **Resident Payment Status** – Track each resident's total share, amount paid, remaining balance, and payment status (`Unpaid`, `Partial`, `Paid`, or `Excess`).
- **Slot Balance** – View combined dues, payments received, and net balances for all current occupants of a specific slot.
- **Billing-Period Reports** – Generate period-wide financial summaries detailing total billed amounts, total collections, net balances, and per-resident breakdowns.
- **File Persistence** – Automatically save and reload system records using local binary serialization (`dorm_records.dat`).

## Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **Java 17+** | Primary programming language |
| **Java Standard Library** | Core application logic, exact decimal arithmetic (`BigDecimal`), and date handling (`LocalDate`) |
| **Java Collections Framework** | Structured data storage and lookups using `LinkedHashMap` and `ArrayList` |
| **Java Object Serialization** | Persistent storage and retrieval of system records (`Serializable`) |
| **Console Interface** | Formatted ASCII menus, tables, and validated CLI prompts |
| **Git** | Local version control and branching |
| **GitHub** | Remote repository hosting and team collaboration |

## Team Members and Roles

| Team Member | Role |
| :--- | :--- |
| Calingasan, Yael John P. | Lead Programmer |
| Malubago, John Dominic M. | Team Leader |
| Montalbo, Alexander John P. | Documentation |
| Mortel, Paul Adrian M. | Design Programmer |

## OOP Concepts Demonstrated

- **Classes and Objects** – Real-world dormitory entities and system components are modeled as dedicated classes (`Resident`, `Slot`, `Bill`, `Payment`, `Transaction`, `DormData`, `DormManagementSystem`, `FileManager`, and `Main`), each encapsulating its own state and responsibilities.

- **Encapsulation** – Class attributes are declared `private` (and `final` where immutable) to prevent unauthorized direct modification, exposing controlled access strictly through constructors, getters, and setters.

  ```java
  // Resident.java
  public class Resident implements Serializable {
      private static final long serialVersionUID = 1L;
      private final String id;
      private String name;
      private String slotId;
      private boolean active = true;

      Resident(String id, String name) {
          this.id = id;
          this.name = name;
      }

      String getId() { return id; }
      String getName() { return name; }
      void setName(String name) { this.name = name; }
      String getSlotId() { return slotId; }
      void setSlotId(String id) { slotId = id; }
      boolean isActive() { return active; }
      void setActive(boolean value) { active = value; }
  }
  ```

- **Abstraction** – The abstract `Transaction` superclass defines common financial properties and contracts shared by `Bill` and `Payment`, while `FileManager` abstracts low-level file stream I/O behind clean `load()` and `save()` methods.

  ```java
  // DormManagementSystem.java
  private static DormData data = FileManager.load();

  private static void save() {
      FileManager.save(data);
  }

  // FileManager.java
  public static void save(DormData data) {
      try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream(DATA_FILE))) {
          out.writeObject(data);
          System.out.println("Records saved to " + DATA_FILE);
      } catch (IOException e) {
          System.out.println("Save failed: " + e.getMessage());
      }
  }
  ```

- **Inheritance** – The `Bill` and `Payment` subclasses extend `Transaction` using `extends` and `super(...)`, reusing shared attributes (`id`, `period`, `amount`) and inherited getter methods.

  ```java
  // Bill.java
  public class Bill extends Transaction {
      private static final long serialVersionUID = 1L;
      private String type;
      private Map<String, BigDecimal> shares;

      Bill(String id, String period, String type, BigDecimal amount, Map<String, BigDecimal> shares) {
          super(id, period, amount);
          this.type = type;
          this.shares = new LinkedHashMap<>(shares);
      }
  }

  // Payment.java
  public class Payment extends Transaction {
      private static final long serialVersionUID = 1L;
      private final String residentId;
      private final LocalDate date;

      Payment(String id, String period, String residentId, BigDecimal amount, LocalDate date) {
          super(id, period, amount);
          this.residentId = residentId;
          this.date = date;
      }
  }
  ```

- **Polymorphism** – Both `Bill` and `Payment` override the `description()` method to deliver transaction-specific formatting at runtime.

  ```java
  // Bill.java
  @Override
  String description() {
      return "Bill: " + type;
  }

  // Payment.java
  @Override
  String description() {
      return "Payment by " + residentId;
  }
  ```

The system also demonstrates additional programming concepts, including:

- **Exception Handling** – Validates numeric entries, positive currency amounts, ISO date formats (`YYYY-MM-DD`), and file I/O operations without crashing.
- **Java Collections** – Uses `LinkedHashMap` and `ArrayList` to maintain insertion-ordered records and fast ID lookups.
- **File Handling** – Reads and writes persistent binary data files automatically on startup and exit.
- **Object Serialization** – Serializes the entire `DormData` object graph (`Resident`, `Slot`, `Bill`, and `Payment` collections) to disk.
- **Modular Programming** – Separates UI navigation, business logic, data storage, and file persistence into cohesive, single-responsibility classes.

## Instructions for Running the Program

### Prerequisites

- **Java Development Kit (JDK) 17** or higher
- **Terminal, Command Prompt, or Windows PowerShell**
- **Git** (optional, for cloning the repository)

### Step 1: Download the Repository

Clone the repository using Git or download and extract the ZIP archive from GitHub:

```bash
git clone [https://github.com/domthemaker/Dorm-Bill-Splitter-and-Payment-Tracker.git](https://github.com/domthemaker/Dorm-Bill-Splitter-and-Payment-Tracker.git)
```

### Step 2: Open the Project Directory

Open a terminal or command prompt and navigate to the project's root directory:

```bash
cd Dorm-Bill-Splitter-and-Payment-Tracker
```

### Step 3: Compile the Program

Compile all Java source files into an `out` directory:

```bash
javac -d out src/*.java
```

### Step 4: Run the Program

Launch the application from the compiled output directory:

```bash
java -cp out Main
```

### Step 5: Use the Application

- Enter the corresponding menu numbers (`[1]`–`[8]`) to manage residents, slots, bills, payments, balances, and reports.
- Select `[8] Save Records` or `[0] Save and Exit` to persist your data. The program creates/updates `dorm_records.dat` in the working directory and automatically reloads it on the next launch.
- *Note: All compilation and execution commands work identically in Command Prompt, Windows PowerShell, and Unix-based terminals.*

## Sample Screenshots

### Main Menu

Displays the primary navigation menu for accessing all resident, slot, billing, payment, and reporting modules.

![Main Menu](screenshots/01-main-menu.png)

### Resident Management

Allows the dorm manager to add, update, search, deactivate, view, or remove resident records.

![Resident Management](screenshots/02-add-resident.png)

### Slot Management

Enables creating dormitory slots and assigning one or more active residents to each slot.

![Slot Management](screenshots/03-slot-assignment.png)

### Bill Allocation

Automatically splits a recorded bill across occupied slots and displays each resident's exact peso share.

![Bill Allocation](screenshots/04-bill-allocation.png)

### Payment Management

Records dated resident payments and updates their payment status in real time.

![Payment Management](screenshots/05-payment-record.png)

### Resident Payment Status

Displays an individual resident's total billed share, amount paid, remaining balance, and payment status for a selected period.

![Resident Status](screenshots/06-resident-status.png)

### Slot Balance

Summarizes combined dues, payments, and balances for all current occupants assigned to a specific dormitory slot.

![Slot Balance](screenshots/07-slot-balance.png)

### Generated Report

Provides a consolidated financial summary of all bills, received payments, net balances, and resident statuses for a billing period.

![Billing Report](screenshots/08-billing-report.png)

## Known Limitations

- **Console-Based Interface** – Operates strictly through a text-based terminal interface without a graphical user interface (GUI).
- **Single-User Local Operation** – Designed for local operation by a single dorm manager without multi-user login authentication.
- **No Online Integration** – Does not connect to online payment gateways (e.g., GCash, Maya) or cloud synchronization services.
- **Current-Occupant Slot Balance View** – Slot balance summaries calculate totals based on current slot occupants, whereas historical bills retain the original resident allocations captured at the time of billing.
- **Serialization Format Compatibility** – The multi-class serialization structure is incompatible with `.dat` files generated by earlier single-file versions; back up existing records before switching versions.

## Future Improvements

- **Historical Slot Occupancy Reports** – Track past resident slot assignments and occupancy timelines across billing periods.
- **Exportable Reports** – Support exporting billing and payment summaries to PDF or CSV files for printing and external record-keeping.
- **Graphical User Interface (GUI)** – Develop an intuitive desktop or web interface to replace the command-line menu system.
- **User Authentication** – Implement role-based login accounts so residents can independently view their personal billing statements and payment histories.

## Project Contributors

The following members contributed to the planning, development, design, testing, and documentation of the **Dorm Bill Splitter and Payment Tracker**:

- **Calingasan, Yael John P.** – Lead Programmer
- **Malubago, John Dominic M.** – Team Leader
- **Montalbo, Alexander John P.** – Documentation
- **Mortel, Paul Adrian M.** – Design Programmer

Individual contributions and commit history can be viewed on the repository's [GitHub Contributors Page](../../graphs/contributors).
