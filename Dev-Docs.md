<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="https://stackedit.io/style.css" />
</head>

<body class="stackedit">
  <div class="stackedit__html"><h1 id="welcome-to-exam-hall-seat-allocator">Welcome to Exam Hall Seat Allocator!</h1>
<p>Exam Hall Seat Allocator (EHSA) is an application built in <strong>Rust, Flutter, and Python</strong> that automates the allocation of student seats during examinations. The application simplifies the process for educational institutions by efficiently separating students by subjects and classes and generating PDFs containing the seat assignments.</p>
<h1 id="files-and-components">Files and Components</h1>
<p>Here’s a brief overview of the various files and components within the GitHub repository:</p>
<ul>
<li><strong>allocator</strong>: This is the Rust component of EHSA that handles the seat assignment algorithm.</li>
<li><strong>ehsa_frontend</strong>: This is the Flutter component of EHSA that handles the front-end of the application.</li>
<li><strong>pdf_generator</strong>: This is the Python component of EHSA that generates PDFs containing seat assignments.</li>
<li><strong>build_flutter_win.bat</strong>: This is a batch file that builds the Flutter component for Windows.</li>
<li><strong>build_python_win.bat</strong>: This is a batch file that builds the Python component for Windows.</li>
<li><strong>build_rust_release.bat</strong>: This is a batch file that builds the Rust component for release.</li>
<li><strong>nsis_script.nsi</strong>: This is an NSIS script that combines all three .exe files into a single .exe file.</li>
</ul>
<p>Quick Navigation:</p>
<ol>
<li><a href="#the-allocator-">The Allocator</a></li>
<li><a href="#the-pdf-generator">The pdf Generator</a></li>
<li><a href="#the-flutter-component-">The Flutter Component</a></li>
</ol>
<h2 id="system-requirements-and-installation">System Requirements and Installation</h2>
<p>Do refer the readme section in our GitHub Repository!</p>
<blockquote>
<p>Click here : <a href="https://github.com/Govind-S-B/ExamHall-SeatAllocator/tree/main#readme">EHSA</a>.</p>
</blockquote>
<h2 id="the-allocator-a-nameallocatora">The Allocator <a></a></h2>
<p>The Allocator is the core component of the exam hall seat allocation system, responsible for efficiently distributing students across examination halls .<br>
It utilizes three distinct allocation modes to achieve optimal seat assignments:</p>
<h3 id="allocation-modes">Allocation Modes:</h3>
<ol>
<li><strong>Separate Subject</strong>: This mode aims to distribute students across examination halls based on the subject. It works by placing students from subjects that haven’t been allocated yet or subjects that have more students.</li>
<li><strong>Separate Class</strong>: This mode aims to distribute students across examination halls based on classes. It works by placing students from classes that haven’t been allocated yet.</li>
<li><strong>Any</strong> : Any students that weren’t allocated in the previous modes are allocated in roll number order across the remaining halls.</li>
</ol>
<h3 id="main.rs"><code>main.rs</code></h3>
<p>The main entry point of the application is <code>main()</code>, which handles the allocation process. The code reads command-line arguments, connects to an SQLite database for input data, and implements the core allocation logic.</p>
<h3 id="code-structure">Code Structure</h3>
<p>Here’s an overview of the key components and their purposes within <code>main.rs</code>:</p>
<h3 id="command-line-arguments-args-module">Command-Line Arguments (<code>args</code> Module)</h3>
<p><em><strong>Purpose and Functionality</strong></em> :The code uses the <code>args</code> module to manage and parse command-line arguments. These arguments influence the program’s behavior, including the randomization of seat allocation.</p>
<h4 id="functions-used">Functions Used</h4>
<ul>
<li><code>args::get()</code>: Retrieves and parses command-line arguments.</li>
</ul>
<h3 id="database-operations-db-module">Database Operations (<code>db</code> Module)</h3>
<p><em><strong>Purpose and Functionality</strong></em> : The <code>db</code> module contains functions for reading and writing data to the SQLite database. It includes operations like reading hall and student information, as well as writing the allocation report.</p>
<h4 id="functions-used-1">Functions Used</h4>
<ul>
<li><code>db::read_students_table()</code>: Reads student information from the database.</li>
<li><code>db::read_halls_table()</code>: Reads hall information from the database.</li>
<li><code>db::write_report_table()</code>: Writes the allocation report to the output database.</li>
</ul>
<h4 id="hall-and-student-definitions-hall-and-student-modules">Hall and Student Definitions (<code>hall</code> and <code>student</code> Modules)</h4>
<p><em><strong>Purpose and Functionality</strong></em> : The <code>hall</code> and <code>student</code> modules define the <code>Hall</code> and <code>Student</code> structs, respectively. These structs represent examination halls and individual students, and they are used to organize and manipulate data throughout the allocation process.</p>
<h4 id="functions-used-2">Functions Used</h4>
<ul>
<li><code>Hall::new()</code>: Creates a new <code>Hall</code> instance.</li>
<li><code>hall::push()</code>: Adds a student to a hall if there is available space.</li>
<li><code>hall::push_empty()</code>: Adds an empty seat to a hall if there is available space.</li>
<li><code>Student::new()</code>: Creates a new <code>Student</code> instance.</li>
</ul>
<h3 id="core-allocation-logic">Core Allocation Logic</h3>
<p><em><strong>Purpose and Functionality</strong></em> : The core allocation logic resides within the <code>main()</code> function. It reads students and hall information, implements the allocation process, handles scenarios like empty seats, and writes the allocation report.</p>
<h4 id="functions-used-3">Functions Used</h4>
<h3 id="get_next_student"><code>get_next_student</code></h3>
<p><em><strong>Purpose and Functionality</strong></em>: Retrieves the next student to be allocated to a hall.</p>
<p><em><strong>Arguments</strong></em>:</p>
<ul>
<li><code>students: &amp;mut HashMap&lt;String, Vec&lt;Student&gt;&gt;</code>: A mutable reference to a hash map containing students organized by a key (subject or class).</li>
<li><code>key: &amp;str</code>: The key (subject or class) from which to retrieve the next student.</li>
<li></li>
</ul>
<h3 id="get_next_key"><code>get_next_key</code></h3>
<p><em><strong>Purpose and Functionality</strong></em>: Determines the next key (class or subject) to be used for student allocation.</p>
<p><em><strong>Arguments</strong></em>:</p>
<ul>
<li><code>students: &amp;HashMap&lt;String, Vec&lt;Student&gt;&gt;</code>: A reference to a hash map containing students organized by a key (subject or class).</li>
<li><code>placed_keys: &amp;HashSet&lt;String&gt;</code>: A reference to a set containing keys that have already been allocated.</li>
<li><code>previously_placed_key: Option&lt;&amp;String&gt;</code>: An optional reference to the key that was previously used for allocation.</li>
</ul>
<h3 id="log_sparse_halls"><code>log_sparse_halls</code></h3>
<p><em><strong>Purpose and Functionality</strong></em>: Logs information about examination halls with low student counts (debug mode).</p>
<p><em><strong>Arguments</strong></em>:</p>
<ul>
<li><code>halls: &amp;[Hall]</code>: A slice containing references to examination halls.</li>
</ul>
<h3 id="students.rs"><code>students.rs</code></h3>
<p>The <code>students.rs</code> module defines the <code>Student</code> struct, representing individual students in the seat allocation system.</p>
<h3 id="code-structure-1">Code Structure</h3>
<p>Here’s an overview of the key components and their purposes within <code>students.rs</code>:</p>
<h3 id="student-struct-student">Student Struct (<code>Student</code>)</h3>
<p><em><strong>Purpose and Functionality</strong></em>: The <code>Student</code> struct stores information about individual students, including their ID, class, roll number, and subject. It provides methods for creating new student instances and accessing their attributes.</p>
<h4 id="functions-used-4">Functions Used</h4>
<ul>
<li><code>Student::new()</code>: Creates a new <code>Student</code> instance by parsing the student’s ID to extract class and roll number.</li>
<li>Accessor Methods (<code>id()</code>, <code>class()</code>, <code>roll_no()</code>, <code>subject()</code>): These methods allow users to retrieve specific attributes of a student instance.</li>
</ul>
<h3 id="halls.rs"><code>halls.rs</code></h3>
<p>The <code>halls.rs</code> module defines the <code>Hall</code> struct, representing examination halls in the seat allocation system.</p>
<h3 id="code-structure-2">Code Structure</h3>
<p>Here’s an overview of the key components and their purposes within <code>halls.rs</code>:</p>
<h4 id="hall-struct-hall">Hall Struct (<code>Hall</code>)</h4>
<p><em><strong>Purpose and Functionality</strong></em>: The <code>Hall</code> struct represents an examination hall with a specific capacity and a list of students. It allows for adding students to the hall and tracking seat availability.</p>
<h4 id="functions-used-5">Functions Used</h4>
<ul>
<li><code>Hall::new()</code>: Creates a new <code>Hall</code> instance with a specified name and capacity.</li>
<li><code>push()</code>: Adds a student to the hall if there is available space. It returns an error if the hall is full.</li>
<li><code>push_empty()</code>: Adds an empty seat to the hall if there is available space. It returns an error if the hall is full.</li>
<li>Accessor Methods (<code>name()</code>, <code>students()</code>, <code>is_full()</code>, <code>seats_left()</code>, <code>capacity()</code>): These methods provide access to various hall attributes, such as name, student list, capacity, seat availability, and more.</li>
</ul>
<h3 id="db.rs"><code>db.rs</code></h3>
<p>The <code>db.rs</code> module contains functions responsible for database operations, including reading and writing data in the seat allocation system.</p>
<h3 id="code-structure-3">Code Structure</h3>
<p>Here’s an overview of the key components and their purposes within <code>db.rs</code>:</p>
<h4 id="reading-halls-table-read_halls_table">Reading Halls Table (<code>read_halls_table()</code>)</h4>
<p><em><strong>Purpose and Functionality</strong></em>: The <code>read_halls_table()</code> function reads hall information from the database, populates <code>Hall</code> instances, and returns them as a vector. It retrieves data such as hall names and capacities.</p>
<h4 id="reading-students-table-read_students_table">Reading Students Table (<code>read_students_table()</code>)</h4>
<p><em><strong>Purpose and Functionality</strong></em>: The <code>read_students_table()</code> function reads student information from the database, organizes them by subject, and returns a <code>HashMap</code> that maps subjects to lists of students.</p>
<h4 id="writing-report-table-write_report_table">Writing Report Table (<code>write_report_table()</code>)</h4>
<p><em><strong>Purpose and Functionality</strong></em>: The <code>write_report_table()</code> function writes the allocation report to the output database using SQL queries. It takes a vector of <code>Hall</code> instances and inserts student allocation data into the report table.</p>
<h3 id="args.rs"><code>args.rs</code></h3>
<ul>
<li><em><strong>Purpose and functionality</strong></em>: Manages command-line arguments for the program.
<ul>
<li>Defines the <code>Arguments</code> struct to store argument values.</li>
<li>Implements the <code>get</code> function to parse and retrieve command-line arguments.</li>
<li>Supports the <code>-r</code> or <code>--randomize</code> flag for specifying randomization of seat allocation.</li>
</ul>
</li>
</ul>
<h2 id="the-pdf-generatora-namegeneratora">The pdf Generator<a></a></h2>
<h3 id="overview">Overview:</h3>
<p>This script is responsible for generating PDF reports based on data fetched from a database. It utilizes the FPDF library to create PDF files containing hall allocation information. It generates 3 pdfs, namely -</p>
<ol>
<li>
<p><code>Halls</code> : It shows the halls occupied by students of various classes, along with their roll numbers.</p>
</li>
<li>
<p><code>Packaging</code>: The packaging list provides information about candidates, their classes, subjects, and the number of candidates for each hall.</p>
</li>
<li>
<p><code>Seating</code>: It contains the seating arrangement of all the students in that hall.</p>
</li>
</ol>
<h3 id="table-of-contents">Table of Contents:</h3>
<ol>
<li>
<p><a href="#pdf1-generation">Halls PDF Generation</a></p>
<ol>
<li>
<p><a href="#Data-organization-pdf1">Data Organization</a></p>
</li>
<li>
<p><a href="##Data-processing-pdf1">Data Processing</a></p>
</li>
<li>
<p><a href="#pdf1">PDF Generation</a></p>
</li>
</ol>
</li>
<li>
<p><a href="#pdf2-generation">Packaging PDF Generation</a></p>
<ol>
<li>
<p><a href="#Data-organization-pdf2">Data Organization</a></p>
</li>
<li>
<p><a href="#Data-processing-pdf2">Data Processing</a></p>
</li>
<li>
<p><a href="#pdf2">PDF Generation</a></p>
</li>
</ol>
</li>
<li>
<p><a href="#pdf3-generation">Seating Arrangement PDF Generation</a></p>
<ol>
<li>
<p><a href="#Data-organization-pdf3">Data Organization</a></p>
</li>
<li>
<p><a href="#Data-processing-pdf3">Data Processing</a></p>
</li>
<li>
<p><a href="#pdf3">PDF Generation</a></p>
</li>
</ol>
</li>
</ol>
<h3 id="halls-pdf-generation-a-namepdf1-generationa">Halls PDF Generation <a></a></h3>
<hr>
<p>The “Halls PDF Generation” script is responsible for creating PDF documents that display class allocations to various halls. These PDFs are intended for easy access on notice boards. The script retrieves data from a database and organizes it into the PDF document. The data organization process involves three main steps:</p>
<h4 id="data-organization-a-namedata-organization-pdf1a"><strong>Data Organization</strong> <a></a></h4>
<ol>
<li><strong>Fetching Data</strong>:</li>
</ol>
<ul>
<li>The script executes an SQL query to retrieve hall and roll number information, sorting the results by hall and class.</li>
</ul>
<ol start="2">
<li><strong>Data Structuring</strong>:</li>
</ol>
<ul>
<li><code>Q_list</code> Q_list contains the fetched data, structured as tuples in the format: (<strong>‘class’</strong>, <strong>‘hall’</strong>, <strong>‘roll_no’</strong>).</li>
</ul>
<ol start="3">
<li><strong>Initializing PDF List</strong>:</li>
</ol>
<ul>
<li>
<p><code>temp_PDF_list</code> is initialized to temporarily hold data before it is appended to the <code>PDF_list</code>.</p>
</li>
<li>
<p><code>PDF_list</code> is initialized to hold the lists of roll numbers, in each hall.</p>
</li>
</ul>
<h4 id="data-processing-a-namedata-processing-pdf1a"><strong>Data Processing</strong> <a></a></h4>
<ul>
<li>
<p>The script processes the data by checking if the class and hall match the previous record.</p>
</li>
<li>
<p>If they match, the roll number is appended to the current list.</p>
</li>
<li>
<p>If not, the script counts the roll numbers, marks them with the count (e.g., “(15)”), and adds them with the class and hall to <code>temp_PDF_lis</code>t. Class and hall are updated accordingly.</p>
</li>
<li>
<p><code>temp_PDF_list</code> is sorted class-wise to ensure organized data.</p>
</li>
</ul>
<p><em><strong>Example Data</strong></em>:</p>
<p>Consider the following dataset:</p>
<p><code>[('A','H1',1),('A','H1',2),('A','H2',3), ('A','H2',4),('A','H2',5), ('B','H1',1),('B','H1',2),('B','H1',3),('B','H2',4),('B','H2',5)]</code></p>
<p><em><strong>Expected Output</strong></em>:</p>
<pre><code>- Class 'A', Hall 'H1': (1, 2)
- Class 'A', Hall 'H2': (3, 4,5)
- Class 'B', Hall 'H1': (1,2,3)
- Class 'B', Hall 'H2': (4,5)
</code></pre>
<h4 id="pdf-generation-a-namepdf1a"><strong>PDF Generation</strong> <a></a></h4>
<p>The pdf generation involves the following steps:</p>
<ul>
<li>
<p><strong>Initialization</strong>: Auto page breaks are set. A title, class, date, and session info are centered.</p>
</li>
<li>
<p><strong>Table Creation</strong>:</p>
<ul>
<li>A table is created with columns: “Class,” “Hall,” and “Roll No.s.”</li>
<li>Roll numbers are formatted and divided into rows if necessary.</li>
<li>Class names are displayed once per group.</li>
</ul>
</li>
<li>
<p><strong>Saving</strong>: The PDF is saved with a filename that includes the date and session.</p>
</li>
</ul>
<h3 id="packaging-pdf-generation-a-namepdf2-generationa">Packaging PDF Generation <a></a></h3>
<hr>
<p>The “Packaging List PDF Generation” script creates PDF reports displaying information about candidates, their respective classes, subjects, and the number of candidates for each hall.</p>
<h4 id="data-organizationa-namedata-organization-pdf2a">Data Organization<a></a></h4>
<p>The “Packaging PDF Generation” script generates PDF reports displaying candidate information, including their classes, subjects, and the number of candidates for each hall. The process for this script is as follows:</p>
<ol>
<li>
<p><strong>Fetching Data</strong>:</p>
<ul>
<li>The script executes SQL queries to retrieve relevant data from the database.</li>
<li>The first query retrieves hall, class, subject, and roll number information, sorting the results by hall, class, and subject.</li>
<li>The second query counts the number of roll numbers per hall.</li>
</ul>
</li>
<li>
<p><strong>Data Structuring</strong>:</p>
<ul>
<li><code>Q_list</code> contains the fetched data, organized as tuples.</li>
<li><code>R_list</code> holds the number of candidates per hall.</li>
</ul>
</li>
<li>
<p><strong>Initializing PDF List</strong>:</p>
<ul>
<li><code>PDF_list</code> is initialized as a 2D list with headers.</li>
</ul>
</li>
</ol>
<h4 id="data-processinga-namedata-processing-pdf2a">Data Processing<a></a></h4>
<p>This section processes the retrieved data and organizes it for inclusion in the PDF.</p>
<ul>
<li>A loop iterates through <code>Q_list</code>.</li>
<li>For each record:
<ul>
<li>If the hall, class, and subject match the previous, the roll number is added to the <code>roll_list</code> and sorted.</li>
<li>If any of these values change, it signifies a new set of data.</li>
<li>The previous data is formatted and added to <code>PDF_list</code>.</li>
<li>The variables are updated for the new set of data.</li>
<li>The loop ensures that all data is processed.</li>
</ul>
</li>
</ul>
<h4 id="pdf-generation-a-namepdf2a"><strong>PDF Generation</strong> <a></a></h4>
<p>The PDF Generation process involves the following steps:</p>
<ul>
<li>
<p><strong>Initialization</strong>: The script initializes the PDF by setting auto page breaks and key information like the title, Hall number, date, and session are centered on the page.</p>
</li>
<li>
<p><strong>Table Creation</strong>:</p>
<ul>
<li>A table is created within the PDF with columns for “Class,” “Subject,” “Roll No.s of Candidates,” “No. of Candidates,” and “Roll No.s of Absentees.”</li>
<li>Class and subject names are formatted and split into rows if necessary.</li>
<li>Roll number ranges are included in the PDF, and the number of candidates is displayed in the appropriate column.</li>
<li>An additional blank column is reserved for displaying the roll numbers of absentees.</li>
<li>The PDF also includes important instructions for invigilators.</li>
<li>If there are multiple halls, the script generates a new page and repeats the table creation process for each hall.</li>
</ul>
</li>
<li>
<p><strong>Saving</strong>: The resulting PDF is saved with a filename that includes the session information for easy reference.</p>
</li>
</ul>
<h3 id="seating-arrangement-pdf-generation-a-name-pdf3-generationa">Seating Arrangement PDF Generation <a></a></h3>
<hr>
<p>The “Seating Arrangement PDF Generation” script is responsible for creating PDF documents that display the seating arrangement of students in various halls. The script retrieves data from a database and organizes it into the PDF document. The process involves three main steps:</p>
<h4 id="data-organization-a-namedata-organization-pdf3a"><strong>Data Organization</strong> <a></a></h4>
<ol>
<li>
<p><strong>Fetching Data</strong>:</p>
<ul>
<li>The script executes an SQL query to retrieve the hall and class information, then sorting the results by hall.</li>
<li>The script executes an SQL query to retrieve hall, seat number, and student ID information, sorting the results by hall and seat number.</li>
</ul>
</li>
<li>
<p><strong>Data Structuring</strong>:</p>
<ul>
<li><code>distinct_class</code> contains the query results that has information about hall and class allocations. This list holds unique combinations of hall and class.</li>
<li><code>query_list</code> contains the fetched data, organized as a list of lists, where each inner list represents a record in the format: <code>[hall, seat_no, id]</code>.</li>
</ul>
</li>
<li>
<p><strong>Initializing Hall List</strong>:</p>
<ul>
<li><code>hall_distinct_list</code> is initialized as a list of lists to group classes by hall.</li>
</ul>
</li>
<li>
<p><strong>Grouping Classes by Hall</strong>:</p>
<ul>
<li>The script iterates through the <code>distinct_class</code> list (which contains unique hall and class combinations) and groups classes by hall in <code>hall_distinct_list</code>. It also appends seat numbers to each hall’s group.</li>
</ul>
<p><em><strong>Example Data</strong></em><br>
<code>[('Hall A', 'Class X'), ('Hall A', 'Class Y'), ('Hall B', 'Class Z')]</code></p>
<p><em><strong>Expected Output</strong></em><br>
<code>[['Hall A', 'Class X', 'Class Y'], ['Hall B', 'Class Z']]</code></p>
</li>
</ol>
<h4 id="data-processing-a-namedata-processing-pdf3a"><strong>Data Processing</strong> <a></a></h4>
<p>The script processes the data to create the seating arrangement:</p>
<ul>
<li>For each hall, the script combines a list of seats and the corresponding student roll numbers.</li>
<li>If seat numbers are missing in the data, the script adds them with a placeholder ("-").</li>
<li>The script calculates the number of rows required based on the number of seats and divides the seating information into chunks for each row.</li>
</ul>
<h4 id="pdf-generation-a-namepdf3a"><strong>PDF Generation</strong> <a></a></h4>
<p>The PDF generation process is as follows:</p>
<ul>
<li>
<p><strong>Initialization</strong>: Auto page breaks are set, and important information like the title, hall number, date, and session are centered on the page.</p>
</li>
<li>
<p><strong>Class List Table</strong>: The script generates a table displaying the list of classes for the hall.</p>
</li>
<li>
<p><strong>Seating Table</strong>:</p>
<ul>
<li>The seating information is organized into a table with columns for seat numbers and student roll numbers.</li>
<li>Seat numbers are displayed in the “Seat” column, and student roll numbers are displayed in the “Roll No.” column.</li>
<li>The script handles page breaks and ensures that the table spans multiple pages if necessary.</li>
<li>The script organizes the seating information into tables with appropriate column widths, including seat numbers and roll numbers.</li>
</ul>
</li>
<li>
<p><strong>Saving</strong>: The resulting PDF is saved with a filename that includes the date and session information for easy reference.</p>
</li>
</ul>
<h2 id="the-flutter-component-a-namefluttera">The Flutter Component <a></a></h2>
<p>This component is responsible for creating the user interface (UI) and handling user interactions for the Exam Hall Seat Allocator system. Here’s an overview of the main components and how they work:</p>
<h3 id="project-structure">Project Structure</h3>
<hr>
<ol>
<li>
<p><strong><code>bloc/main_screen</code></strong> : This is the entry point of the Flutter application. It initializes the app and sets up the main user interface. It manages the state and logic for the main screen, including handling overlay visibility, opening/closing <em><strong>the drawer</strong></em>, and managing <em><strong>the selected page</strong></em>.</p>
</li>
<li>
<p><strong><code>constants/contributordata.dart</code></strong> : This file contains information [name, contributions, GitHub profile link and avatar] of all the contributors to the project.</p>
</li>
<li>
<p><strong><code>enums/page_type.dart</code></strong> : This contains the names of various pages in the application, which may be seen in the <a href="#mainstruct">main application structure</a>.</p>
</li>
<li>
<p><strong><code>models</code></strong>:</p>
<ul>
<li>
<p>This file defines a <code>Hall</code> class with attributes for a hall’s name and capacity, along with variables to store edited versions of these attributes.</p>
</li>
<li>
<p>It also provides a method to convert an instance of the class into a map for easy storage in to a database.</p>
</li>
<li>
<p>It also defines a contributor class for storing information about the contributors.</p>
</li>
</ul>
</li>
<li>
<p><code>service/database</code>: This file sets up a class for working with an SQLite database, initializes the database with a ‘halls’ table (with columns halls and capacity) if it doesn’t exist, and provides a method for fetching data from that table.</p>
</li>
<li>
<p><code>widgets/stateless</code>: The files together create and showcase a grid of our contributors, each with an avatar, name, and role. When a contributor is clicked, their GitHub profile URL is launched in a web browser.</p>
</li>
<li>
<p><code>hall_page.dart</code> : This file is responsible for managing examination halls. It provides a user interface for users to interact with and manage data related to examination halls.</p>
</li>
<li>
<p><code>students_page.dart</code> : This file handles the inputted student data- class, roll number range and subject. It also provides an option to edit the data once entered.</p>
</li>
<li>
<p><code>generate_page.dart</code> : This file loads the allocator , to allocate the seats by providing it with the necessary arguments :- The name of the input database and the output database.<br>
If allocation is successful, then it loads the pdf generator , that generates 3 pdf files - Halls, Packing and the seating arrangement of students. For further info see <a href="#Generator">generator</a>.</p>
</li>
<li>
<p><code>manual_edit.dart</code> : It provides a user interface for manual seat allocation editing and PDF generation. Users can select a hall, allocate and deallocate seats, and generate PDF reports.</p>
</li>
<li>
<p><code>main.dart</code> : This is the main entry point for the Flutter app, managing navigation, state, and the primary app structure.</p>
</li>
</ol>
<h3 id="main-application-structure-a-name-mainstruct-a">Main Application Structure <a> </a></h3>
<p>EHSA’s Flutter component is organized into 3 different pages:</p>
<ol>
<li><a href="#halls">Halls Page</a></li>
<li><a href="#students">Students Page</a></li>
<li><a href="#generatorpage">Generate Page</a>
<ul>
<li><a href="#Manual">Manual Edit</a></li>
</ul>
</li>
</ol>
<p><img src="image.png" alt="here"></p>
<h3 id="halls-page--a--namehalls--a"><strong>Halls Page</strong>  <a>  </a></h3>
<hr>
<ul>
<li>
<p><a href="https://github.com/Govind-S-B/ExamHall-SeatAllocator/blob/dev/ehsa_frontend/lib/hall_page.dart">Click here</a> to view the code on the GitHub Repository.</p>
</li>
<li>
<p><strong>Purpose</strong>: The <code>halls_page.dart</code> file is a part of the Flutter application responsible for managing examination halls. It provides a user interface for users to interact with and manage data related to examination halls.</p>
</li>
<li>
<p><strong>User Interface Components</strong>: The page includes various user interface components, such as text fields for entering hall names and capacities, buttons for adding, editing, and deleting halls, and a data table for displaying hall information.</p>
</li>
<li>
<p><strong>Code Overview</strong> :<br>
- Initially the SQLite Database is initialized and 2 columns - halls and capacity are created. The data entered by the user is then inserted in to the table and is then displayed on the screen.<br>
- The <code>edit</code> option and <code>delete</code> options perform the respective operations.<br>
- The <code>Clear Table</code> option deletes the table and clears the screen.</p>
</li>
</ul>
<h3 id="students-page-a--namestudents--a"><strong>Students Page</strong> <a>  </a></h3>
<hr>
<ul>
<li>
<p><a href="https://github.com/Govind-S-B/ExamHall-SeatAllocator/blob/dev/ehsa_frontend/lib/students_page.dart">Click here</a> to view the code on the GitHub Repository.</p>
</li>
<li>
<p><strong>Purpose</strong> :The Students Page provides functionalities for managing student data - class, roll list, subject.</p>
</li>
<li>
<p><strong>Actions</strong>:</p>
<ul>
<li><strong>Add</strong>: Users can add students by specifying their class, subject, and roll numbers individually or in range format (e.g., 101-110).</li>
<li><strong>Edit</strong>: Existing student data can be modified, including changes to class, subject, and roll numbers.</li>
<li><strong>Delete</strong>: Unwanted student records can be removed from the database.</li>
<li><strong>Clear Table</strong>: The entire student database can be cleared.</li>
</ul>
</li>
<li>
<p><strong>User Interface Components</strong>:</p>
<ul>
<li><strong>Table View</strong>: Displays a table containing student IDs (in the format of Class - Roll No.) and their respective subjects.</li>
<li><strong>Subject View</strong>: Lists all subjects currently available in the database.</li>
<li><strong>Class View</strong>: Shows a breakdown of classes, associated subjects, and roll number lists.</li>
</ul>
</li>
<li>
<p><strong>Code Overview</strong>:</p>
<ul>
<li>
<p><strong>Data Processing Functions</strong>:</p>
<ul>
<li><code>expandRanges(String string)</code>: Converts range-formatted strings into individual values for roll numbers.</li>
<li><code>convertStringToList(String numbersString)</code>: Parses and sorts a comma-separated list of numbers.</li>
<li><code>compareLists(List&lt;int&gt; oldList, List&lt;int&gt; newList)</code>: Compares two lists of integers to identify common values, removed values, and added values. Useful for data change detection.</li>
</ul>
</li>
<li>
<p><strong>Data Submission</strong>:</p>
<ul>
<li><code>trySubmitForm()</code>: Processes and inserts student data into the database based on user input, including class, subjects, and roll numbers. It handles range-based roll numbers as well.</li>
</ul>
</li>
<li>
<p><strong>Data Retrieval</strong>:</p>
<ul>
<li><code>_fetchTableViewRows()</code>: Retrieves student data from the database for Table View, updating <code>tableViewRows</code>.</li>
<li><code>_fetchSubjectViewRows()</code>: Retrieves subject data from the database for SubjectView, updating <code>subjectViewRows</code>.</li>
<li><code>_subjectListinit()</code>: Initializes the list of subjects from database records. This function is called during initialization.</li>
<li><code>_fetchClassViewRows()</code>: Retrieves class and roll number data from the database for ClassView, updating <code>classViewRows</code>.</li>
</ul>
</li>
<li>
<p><strong>Data Manipulation</strong>:</p>
<ul>
<li>Functions like <code>_updateClassViewRowrollList</code>, <code>_dropTable</code>, <code>_deleteTableViewRow</code>, and <code>_deleteClassViewRow</code> manage data updates and deletions within the database.</li>
</ul>
</li>
<li>
<p><strong>User Interface Control</strong>:</p>
<ul>
<li><code>addSubjectToSubjectList()</code>: Adds a subject to the list if it doesn’t exist and updates the filtered subjects.</li>
<li><code>nextUnfilledTextField()</code>: Determines the next unfilled text field in the form.</li>
<li><code>onPressEnter()</code>: Handles user interactions when the Enter key is pressed.</li>
<li><code>showClearConfirmationDialog()</code>: Asks for confirmation from the user when <code>clear table</code> button is pressed.</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3 id="generate-page-a--namegeneratorpage--a"><strong>Generate Page</strong> <a>  </a></h3>
<hr>
<ul>
<li>
<p><a href="https://github.com/Govind-S-B/ExamHall-SeatAllocator/blob/dev/ehsa_frontend/lib/generate_page.dart">Click here</a> to view the code on the GitHub Repository.</p>
</li>
<li>
<p><strong>Purpose</strong>: This page is dedicated to generating seat allocation reports [See the various PDF Reports on the <a href="#Generator">Pdf Generator Section</a>].</p>
</li>
<li>
<p><strong>User Interface Components</strong> :</p>
<ul>
<li>The session ID is entered in the Session ID Text field.</li>
<li>It contains an <code>Enable randomisation</code> check box ,buttons for generating PDFs, <a href="#Manual">manual editing</a>, and viewing generated files.</li>
</ul>
</li>
<li>
<p><strong>Code Overview</strong>:</p>
<ul>
<li>
<p><code>onSubmitSessionId(String input)</code>:It validates the input session ID format (DD-MM-YYYY [A/F]N). If valid, updates the <code>_sessionId</code> and stores it in the database. Otherwise, displays an error.</p>
</li>
<li>
<p>The <code>build</code> method constructs the user interface for the Generate page.</p>
</li>
<li>
<p><strong>PDF Generation</strong>:</p>
<ul>
<li>The “Generate” button triggers PDF generation using external executables (<code>allocator.exe</code> and <code>pdf_generator.exe</code>) with optional randomization based on the “Enable Randomisation” checkbox.</li>
<li>It displays a Snackbar with the result of the PDF generation process.</li>
</ul>
</li>
<li>
<p><strong>Manual Editing</strong>:</p>
<ul>
<li>The “Manual Edit” button navigates to a new screen for making certain specific changes. See <a href="#Manual">Manual Edit</a>.</li>
</ul>
</li>
<li>
<p><strong>File Viewing</strong>:</p>
<ul>
<li>The “View Generated Files” button checks if generated PDF files exist and opens them using the default file handler.</li>
<li>The “Open Output Folder” button opens the output folder in the default file explorer.</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3 id="manual-edit-a-name--manuala">Manual Edit <a></a></h3>
<p>The manual edit option is provided for making changes in the allocated seats, by the allocator program.</p>
<hr>
<p><em><strong>User Interface</strong></em></p>
<ul>
<li>
<p><strong>Dropdown for Hall Selection</strong></p>
<ul>
<li><strong>Description</strong>: Allows the user to select a hall.</li>
<li><strong>Functionality</strong>:
<ul>
<li>Populates the dropdown with hall names.</li>
<li>Updates seat allocation lists when a hall is selected.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Seat Allocation Lists</strong></p>
<ul>
<li><strong>Description</strong>: Displays seat allocation lists, including unallocated and allocated seats.</li>
<li><strong>Functionality</strong>:
<ul>
<li>Lists seat allocation records with drag-and-drop functionality.</li>
<li>Updates database and UI when seats are allocated or deallocated.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Drag-and-Drop Area</strong></p>
<ul>
<li><strong>Description</strong>: Provides a drag-and-drop area for transferring seat allocations.</li>
<li><strong>Functionality</strong>:
<ul>
<li>Accepts transferred seat allocations and updates the UI.</li>
<li>Transfers seat allocations back to the unallocated area if needed.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Generate PDF Button</strong></p>
<ul>
<li><strong>Description</strong>: Initiates PDF generation based on seat allocations.</li>
<li><strong>Functionality</strong>:
<ul>
<li>Executes an external PDF generation tool.</li>
<li>Displays success or failure messages based on the tool’s exit code.</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<p><em><strong>Functions</strong></em></p>
<ul>
<li>
<p><code>addToDatabase</code>-</p>
<ul>
<li><strong>Description</strong>: Adds a seat allocation record to the local database.</li>
<li><strong>Parameters</strong>: <code>Map&lt;String, dynamic&gt; seat</code> - The seat allocation data to be added.</li>
<li><strong>Usage</strong>: Called when a seat allocation is dragged and dropped into the allocated area.</li>
</ul>
</li>
<li>
<p><code>removeFromDatabase</code></p>
<ul>
<li><strong>Description</strong>: Removes a seat allocation record from the local database.</li>
<li><strong>Parameters</strong>: <code>Map&lt;String, dynamic&gt; seat</code> - The seat allocation data to be removed.</li>
<li><strong>Usage</strong>: Called when a seat allocation is dragged back to the unallocated area.</li>
</ul>
</li>
<li>
<p><code>updateSeatsList</code></p>
<ul>
<li><strong>Description</strong>: Updates the list of seats with new seat allocation data.</li>
<li><strong>Parameters</strong>:
<ul>
<li><code>Map&lt;String, dynamic&gt; transferredItem</code> - The seat allocation data is transferred.</li>
<li><code>bool isReverting</code> - Indicates if the update is due to reverting a drag-and-drop operation.</li>
</ul>
</li>
<li><strong>Usage</strong>: Called when a seat allocation is transferred or reverted.</li>
</ul>
</li>
<li>
<p><code>getHallsInfo</code></p>
<ul>
<li><strong>Description</strong>: Fetches hall information from the local database.</li>
<li><strong>Usage</strong>: Called during widget initialization to populate the hall selection dropdown.</li>
</ul>
</li>
<li>
<p><code>getSeatsInfo</code></p>
<ul>
<li><strong>Description</strong>: Fetches seat allocation data for a selected hall from the local database.</li>
<li><strong>Parameters</strong>: <code>String hall</code> - The selected hall.</li>
<li><strong>Usage</strong>: Called when a hall is selected from the dropdown to populate the seat allocation lists.</li>
</ul>
</li>
</ul>
<hr>
<h3 id="page-selection">Page Selection</h3>
<ul>
<li>
<p>Users can navigate between these pages using the navigation menu in the app.</p>
</li>
<li>
<p>The app maintains the currently selected page, which determines what the user sees.</p>
</li>
</ul>
<p><code>_selectedPage</code> holds the currently selected page.</p>
<h3 id="credits-overlay">Credits Overlay</h3>
<ul>
<li>The overlay provides information about the EHSA contributors.</li>
<li>The User may visit their GitHub pages by clicking on the tile that shows each contributor’s details.</li>
</ul>
<h1 id="summary">Summary</h1>
<p>This documentation presents a comprehensive overview of the EHSA (Exam Hall Seat Allocator) system, seamlessly integrating Rust, Flutter, and Python components. Rust powers the backend seat allocation algorithm, Flutter provides an intuitive user interface, and Python handles PDF report generation. This synergy creates an efficient and user-friendly solution for managing examination hall seat allocations.</p>
<h2 id="version-history">Version History</h2>
<ul>
<li><a href="#https://github.com/Govind-S-B/ExamHall-SeatAllocator/releases/tag/v2.1">EHSA v2.1</a> : CLI version, released Dec 20, 2022</li>
<li><a href="#https://github.com/Govind-S-B/ExamHall-SeatAllocator/releases/tag/v3a">EHSA v3a</a> : Alpha Version, released June 06, 2023.</li>
</ul>
<h2 id="issues-and-bug-reports">Issues and Bug reports</h2>
<p>We encourage you to explore EHSA and provide feedback to help us improve and expand this project. To report and issues or bugs, follow the instructions in the readme section in our GitHub Repository!</p>
<blockquote>
<p>Click here : <a href="https://github.com/Govind-S-B/ExamHall-SeatAllocator/tree/main#readme">EHSA readMe</a>.</p>
</blockquote>
<div align="center">
  <p><em>Created by protoRes</em></p>
</div>
</div>
</body>

</html>