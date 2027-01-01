**Library\_Management\_System**


===

### \# Library Management System

### 

### 

### \## 📖 Overview



The \*\*Library Management System\*\* is a standalone desktop application developed as part of a Bachelor's degree project. Built using \*\*Python\*\*, \*\*Tkinter\*\* for the graphical user interface, and \*\*SQL\*\* for robust data storage, this system is designed to streamline library operations.



The application provides a comprehensive solution for managing library records, supporting full CRUD (Create, Read, Update, Delete) functionality for \*\*Books\*\*, \*\*Students\*\*, and \*\*Admins\*\*. It also features integrated \*\*photo management\*\* for student identification and book covers, ensuring an efficient and visually organized approach to record-keeping.



## \## IMPORTANT NOTICE



> \*\*Do not open or run the DB.py file.\*\*



This file is reserved for database initialization and configuration. Running it directly may cause unintended database resets or errors. The database is initialized automatically when you run the main application file.



## \## Key Features



\- \*\*Book Management:\*\* Add, update, remove, and search for books in the library catalog.

\- \*\*Student Management:\*\* Maintain detailed student records, including photo uploads for ID cards.

\- \*\*Admin Management:\*\* Secure access and management of administrator profiles.

\- \*\*Search Functionality:\*\* Quickly locate books, students, or admin records using various filters.

\- \*\*Photo Management:\*\* Easily associate and store images with student and book records for better identification.

\- \*\*SQL Database Integration:\*\* Persistent storage of all records using a reliable SQL database backend.

\- \*\*User-Friendly Interface:\*\* Clean and intuitive GUI built with Tkinter for seamless navigation.



## \## Technology Stack



\- \*\*Programming Language:\*\* Python 3.x

\- \*\*GUI Framework:\*\* Tkinter

\- \*\*Database:\*\* SQL (SQLite / MySQL)

\- \*\*Image Processing:\*\* Pillow (PIL) \*(if used for photo management)\*



## \## Prerequisites



Before running the application, ensure you have the following installed:



\- Python 3.x

\- Required Python libraries (see `requirements.txt` or install manually):

&#x20; - `tkinter` (usually included with Python)

&#x20; - `Pillow` (for image handling)

&#x20; - `sqlite3` (built-in) or `mysql-connector-python` (if using MySQL)



## \## Installation \& Setup



1\.  \*\*Clone the Repository\*\*

&#x20;   ```bash

&#x20;   git clone https://github.com/piks09/library-management-system.git

&#x20;   cd library-management-system

&#x20;   



2\.  \*\*Install Dependencies\*\*

&#x20;   ```bash

&#x20;   pip install -r requirements.txt

&#x20;   



3\.  \*\*Configure Database\*\*

&#x20;   - Ensure the database configuration settings (if any) are correctly set in the `config.py` or similar file.

&#x20;   - \*\*Reminder:\*\* Do not run `DB.py` manually. The database will be set up automatically.



4\.  \*\*Run the Application\*\*

&#x20;   ```bash

&#x20;   python main.py





## \## Usage



1\.  Launch the application using `python main.py`.

2\.  Log in with your admin credentials (default credentials, if any, can be found in the documentation).

3\.  Navigate through the menu to manage books, students, and admin records.

4\.  Use the search bar to quickly find specific entries.

5\.  Upload photos when adding or updating student and book records.



## \## Contributing



This project was developed as part of a Bachelor's project. Contributions, suggestions, and feedback are welcome. Please feel free to open an issue or submit a pull request.



## \## 👤 Author



\*\*Dipanjan Banik\*\*

\- GitHub: \[@piks09](https://github.com/piks09)

\- Email: your.dipanjanbanik45193p.com



## \## 🙏 Acknowledgments



\- Thanks to the open-source community for providing valuable resources and libraries.

\- Special thanks to my project guide and peers for their support and feedback.



\---



## \*\*Happy Managing!\*\* 📚

