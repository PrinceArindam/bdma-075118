# Assignment 1 — MongoDB Basics & Data Preparation (Library Book Tracker)

## 1. Domain, Document Meaning & Synthetic Data Rules
- **Domain:** Community Library Book Lending System (`library_tracker` database)
- **What One Document Represents:**
  - `members`: One document represents one registered library member (`MEM-101` to `MEM-108`).
  - `loans`: One document represents one book borrowing transaction (`LN-1001` to `LN-1024`).
- **Synthetic Data Label & Generation Rules:**
  - All records in `members.json` and `raw_loans.json` are **synthetic (made-up) sample data** created specifically for this assignment.
  - Member IDs follow `MEM-101` to `MEM-108` (8 members across Student, Faculty, and Public tiers).
  - Loan IDs follow `LN-1001` to `LN-1024` (25 raw borrowing slips, including 5 deliberate data quality issues for cleaning demonstration).
  - Borrow dates occur in October 2026; standard loan period is 14 days; overdue fine is `₹10` per late day.

---

## 2. Data Model & Relationships (Embedded vs. Referenced)

| Collection | Key Identifier | Linked To | Relationship Type | Design Rationale |
| :--- | :--- | :--- | :--- | :--- |
| `members` | `member_id` (`MEM-101`) | Referenced by `loans.member_id` | **Referenced** (separate collection) | Member profile details repeat across multiple loans and can be updated once without modifying historical loan records. |
| `loans` | `loan_id` (`LN-1001`) | Embeds `book` object; references `member_id` | **Embedded** (`book` sub-document inside `loans`) | Book metadata (`isbn`, `title`, `genre`) is tightly coupled to each loan slip, read together with the loan, and immutable for that transaction. |

### Sample `members` Document
```json
{
  "member_id": "MEM-101",
  "full_name": "Ananya Sharma",
  "membership_tier": "Student",
  "joined_date": "2026-08-15",
  "active": true
}
```

### Sample `loans` Document
```json
{
  "loan_id": "LN-1001",
  "member_id": "MEM-101",
  "book": {
    "isbn": "978-0140449136",
    "title": "Crime and Punishment",
    "genre": "Fiction"
  },
  "borrow_date": "2026-10-02",
  "due_date": "2026-10-16",
  "return_date": "2026-10-14",
  "days_borrowed": 12,
  "fine_inr": 0,
  "status": "returned"
}
```

---

## 3. Data Dictionary

### `members` Collection
| Field Name | Meaning | Data Type | Units | Allowed Values | Missing Allowed? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `member_id` | Unique library card ID | String | N/A | Format `MEM-XXX` | No |
| `full_name` | Member's full name | String | N/A | Non-empty string | No |
| `membership_tier` | Category of library account | String | N/A | `Student`, `Faculty`, `Public` | No |
| `joined_date` | Registration date | Date (`YYYY-MM-DD`) | Days | Valid ISO date in 2026 | No |
| `active` | Whether card is currently active | Boolean | N/A | `true`, `false` | No |

### `loans` Collection
| Field Name | Meaning | Data Type | Units | Allowed Values | Missing Allowed? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `loan_id` | Unique borrowing slip ID | String | N/A | Format `LN-XXXX` | No |
| `member_id` | ID of borrowing member | String | N/A | Must exist in `members.member_id` | No |
| `book.isbn` | Book's ISBN identifier | String | N/A | 13-digit ISBN string | No |
| `book.title` | Title of the borrowed book | String | N/A | Non-empty text | No |
| `book.genre` | Category of the book | String | N/A | `Fiction`, `Non-Fiction`, `Science`, `History`, `Biography` | No |
| `borrow_date` | Date book was issued | Date (`YYYY-MM-DD`) | Days | Valid ISO date in 2026 | No |
| `due_date` | Date book is due back | Date (`YYYY-MM-DD`) | Days | Must be >= `borrow_date` | No |
| `return_date` | Actual date book was returned | Date (`YYYY-MM-DD`) or `null` | Days | Valid ISO date >= `borrow_date`, or `null` | Yes (`null` when `borrowed` or `overdue`) |
| `days_borrowed` | Total days kept by member | Integer | Days | Whole number >= 0 | No |
| `fine_inr` | Late fee charged | Number | INR (`₹`) | Number >= 0 | No |
| `status` | Current state of the loan | String | N/A | `returned`, `borrowed`, `overdue` | No |

---

## 4. Cleaning & Validation Log

Raw dataset (`raw_loans.json`) started with **25 documents** and **8 member documents**. After validation and cleaning, **23 clean loan documents** remain.

| Check Category | Issue Discovered | Fix Applied | Before Count | After Count |
| :--- | :--- | :--- | :--- | :--- |
| **Duplicates** | `LN-1004` appeared twice with identical fields | Deleted 1 duplicate document | 25 loans | 24 loans |
| **Broken Reference** | `LN-1011` referenced `MEM-999` (non-existent member) | Removed orphan record `LN-1011` | 24 loans | 23 loans |
| **Category Variants** | 3 records had `"Returned"` or `"RETURNED"` instead of `"returned"` | Standardized `status` to lowercase `"returned"` | 23 loans (3 inconsistent) | 23 loans (0 inconsistent) |
| **Inconsistent Type & Date** | `LN-1015` had `fine_inr: "50"` (string) and `borrow_date: "12/10/2026"` | Converted `fine_inr` to integer `50` and date to `"2026-10-12"` | 23 loans (1 bad type/date) | 23 loans (0 bad type/date) |
| **Invalid Range** | `LN-1019` had `days_borrowed: -3` due to swapped borrow/return dates | Corrected dates (`2026-10-19` to `2026-10-22`) and set `days_borrowed: 3` | 23 loans (1 negative value) | 23 loans (0 negative values) |

### Cleaning Script (`mongosh`)
```javascript
use("library_tracker");

const dup = db.loans.findOne({ loan_id: "LN-1004" });
if (dup) { db.loans.deleteOne({ _id: dup._id }); }

db.loans.deleteOne({ loan_id: "LN-1011" });

db.loans.updateMany(
  { status: { $in: ["Returned", "RETURNED"] } },
  { $set: { status: "returned" } }
);

db.loans.updateOne(
  { loan_id: "LN-1015" },
  { $set: { fine_inr: 50, borrow_date: "2026-10-12" } }
);

db.loans.updateOne(
  { loan_id: "LN-1019" },
  { $set: { borrow_date: "2026-10-19", return_date: "2026-10-22", days_borrowed: 3 } }
);
```

---

## 5. Runnable MongoDB Queries, Outputs & Explanations

### Query 1 — Count by Embedded Field (`Fiction` Genre)
```javascript
db.loans.countDocuments({ "book.genre": "Fiction" });
```
- **Output:** `14`
- **Explanation:** Out of 23 valid borrowing slips, 14 are for Fiction books (about 61% of total borrowing activity).

### Query 2 — Filter Overdue Loans
```javascript
db.loans.find({ status: "overdue" });
```
- **Output:** Returns 3 documents (`LN-1002`, `LN-1012`, `LN-1018`).
- **Explanation:** Filters the collection to isolate all books currently past their due date and not yet returned.

### Query 3 — Projection (Loans with Fines > ₹0)
```javascript
db.loans.find(
  { fine_inr: { $gt: 0 } },
  { _id: 0, loan_id: 1, "book.title": 1, fine_inr: 1 }
);
```
- **Output:** 5 loans with positive fines (`LN-1002`: ₹80, `LN-1006`: ₹20, `LN-1012`: ₹110, `LN-1015`: ₹50, `LN-1018`: ₹40).
- **Explanation:** Hides unnecessary fields (`_id`, dates, ISBN) so staff can immediately inspect fine amounts and book titles.

### Query 4 — Sort by Highest Fine First
```javascript
db.loans.find({}, { _id: 0, loan_id: 1, member_id: 1, fine_inr: 1 })
        .sort({ fine_inr: -1 });
```
- **Output:** Orders all 23 loans descending from `LN-1012` (`fine_inr: 110`) down to loans with `fine_inr: 0`.
- **Explanation:** Ranks borrowing records by penalty severity to prioritize follow-ups.

### Query 5 — Relationship-Aware Query (`$lookup` Between `loans` and `members`)
```javascript
db.loans.aggregate([
  { $match: { status: "overdue" } },
  {
    $lookup: {
      from: "members",
      localField: "member_id",
      foreignField: "member_id",
      as: "member"
    }
  },
  { $unwind: "$member" },
  {
    $project: {
      _id: 0,
      loan_id: 1,
      member_name: "$member.full_name",
      book_title: "$book.title",
      fine_inr: 1
    }
  }
]);
```
- **Output:**
  - `LN-1002` | Rohan Verma | *A Brief History of Time* | ₹80
  - `LN-1012` | Neha Kulkarni | *To Kill a Mockingbird* | ₹110
  - `LN-1018` | Rohan Verma | *A Game of Thrones* | ₹40
- **Explanation:** Joins `loans` with `members` via `member_id` to resolve member names for overdue slips, showing that Rohan Verma holds two overdue books totaling ₹120 in fines.

---

## 6. AI Usage Disclosure
- Used an AI assistant to help structure the synthetic dataset schema, cleaning checks, and MongoDB query syntax; all records, cleaning operations, and query outputs were executed and verified directly in MongoDB Compass (`mongosh`).
