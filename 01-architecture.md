# System Architecture — Member One

**Project:** SAT Building Classroom Navigation System  
**Role:** Member One

---

## 1. Architectural Layer and Step

### Architectural Layers: 3-Tier (3-Layer) Architecture

We use a standard **3-Layer Architecture**. It separates the system into three simple parts:

1. **Presentation Layer (Frontend):** The website that students, lecturers, and visitors use on their phones or laptops. It has a search bar, classroom details, floor information, a basic SAT Building map, and simple directions.
2. **Application Layer (Backend):** The server that receives requests from the website, searches for the requested classroom, and sends back the room location, floor, map information, and directions.
3. **Data Layer (Database):** Stores all the SAT Building information, including classrooms, floors, maps, and directions.

### Architectural Steps: How a Request Works

1. **User Search:** A student, lecturer, or visitor opens the website and types a classroom number into the search bar.
2. **Send Request:** The website sends the room number to the backend over HTTP using a REST API.
3. **Find Data:** The backend checks the input and searches the database for the classroom's floor, location, map pin, and simple directions.
4. **Return Result:** The database sends the matching record to the backend, which returns it to the website as JSON.
5. **Display to User:** The website shows the classroom location, floor, building map, and directions on screen.

---

## 2. Components of the Backend

1. **API Routes:** Receives requests from the website, such as searching for a room or loading the building map, and sends back responses.
2. **Classroom Search Module:** Looks up classrooms by room number and quickly returns matching results.
3. **Location and Directions Module:** Gets the room's exact floor, building area, and simple step-by-step directions.
4. **Map Module:** Provides basic SAT Building map data and shows where the room is located on the map.
5. **Admin Update Module:** Allows an authorized admin to add or update room details and directions when anything changes.
6. **Database Handler:** Connects the backend to the database to safely read and update classroom records.

---

## 3. Why We Chose the Technology

- **Backend Technology:** Node.js with Express.js using JavaScript
- **API Style:** REST API using JSON

### Reasons

1. **Simple and widely used:** Node.js and Express.js are common web backend tools with plenty of documentation and an easy setup.
2. **One language for everything:** Websites already use JavaScript on the frontend. Using JavaScript on the backend too makes it easier for a small student team to build and maintain the system.
3. **Fast search responses:** Express is lightweight, so classroom searches load quickly for students trying to get to class on time.
4. **Works on any device:** A REST API works in any phone or computer browser, so students, lecturers, and visitors do not need to install a separate mobile app.
