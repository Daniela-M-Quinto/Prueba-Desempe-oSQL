# Expert Soft

Expert Soft
Transaction Management System
A comprehensive solution designed to help users efficiently manage clients, invoices, and transaction records. Features include CSV bulk upload and advanced transaction analytics.

---

## Instructions to Run the Project

1. **Clone the repository and navigate into the     project:**

	```sh
	git clone    **https://github.com/Daniela-M-Quinto/Prueba-Desempe-oSQL.git**
	cd ExpertSoft
	```

2. **Install dependencies:**
	```sh
	npm install
	```

3. **Set up the MySQL database by running the provided SQL script:**

	- Make sure you have MySQL installed and running.
	- Execute the SQL script located at `docs/pd_daniela_martinez_caiman.sql` to create the database and tables:

4. **Start the backend server:**
	```sh
	npm run server
	```

5. **Start the frontend (Vite dev server):**
	```sh
	npm run dev
	```
	- Open your browser and go to `http://localhost:5173` (or the port shown in your terminal).

---

## Technologies Used

Technologies Used
- Frontend: HTML, CSS, JavaScript, Vite
- Backend: Node.js, Express.js
- Database: MySQL
Key Libraries:
- csv-parser – CSV file processing
- multer – File upload handling
- mysql2 – MySQL driver for Node.js
- SweetAlert2 – Interactive alerts
cors – Cross-Origin Resource Sharing for API access contro

---

## Normalization Explanation

The database is normalized as follows:

- **Clients Table:** Stores client information.
- **Invoices Table:** Stores invoice details.
- **Transactions Table:** Stores transaction records, referencing clients and invoices via foreign keys.

This structure avoids data redundancy and ensures data integrity through the use of primary and foreign keys.

---

## Instructions for Bulk Upload via CSV

1. Prepare a CSV file with the following columns:
Transaction ID
Transaction Date & Time
Transaction Amount
Transaction Status
Transaction Type
Client Name
Client ID Number
Address
Phone Number
Email
Platform Used (e.g., Nequi, Daviplata)
Invoice Number
Billing Period
Billed Amount
Amount Paid
Use the file upload form available on the main interface to upload your CSV file.
The system processes the file and populates the clients, invoices, and transactions tables accordingly.
---

## Advanced Queries Explanation

The backend provides several advanced endpoints:

- `/clients/total-paid/:id`: Returns the total paid by this client.
- `/invoices/with-delays`: Lists of pending invoices.
- `/transactions/platforms/:name`: Lists transactions filtered by platform (Nequi or Daviplata).

See the root endpoint (`/`) for a full list of available API routes.

---

## Relational Model Screenshot

See [`docs/ExpertSoft DB.png`](docs/ExpertSoft DB.png ) for the relational model diagram.
<img src="./docs/ExpertSoft DB.png">

---

## Developer Information

- **Name:** [Daniela Martinez Quinto]
- **Clan:** [Caiman]
- **Email:** [daniela.m.quinto@outlook.es]