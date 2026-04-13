# Student Study Tracker Backend

## Documentation

### Setup
1. Clone the repository:  
   `git clone https://github.com/samhitha911/student-study-tracker.git`
2. Navigate into the backend directory:  
   `cd student-study-tracker/backend`
3. Install dependencies:  
   ```bash
   npm install
   ```

### Installation
- Ensure you have Node.js (version X.X.X) and npm installed.
- Set up a `.env` file in the root directory with the appropriate environment variables:
  - `DATABASE_URL=<your_database_url>`
  - `PORT=3000`
- Run the following command to start the server:
  ```bash
  npm start
  ```

### API Endpoints
1. **GET /api/students**: Retrieve a list of all students  
   - Response: JSON array of student objects

2. **POST /api/students**: Add a new student  
   - Body: JSON object with student details
   - Response: JSON object of the created student

3. **GET /api/students/:id**: Get details of a specific student  
   - Response: JSON object of the student

4. **PUT /api/students/:id**: Update details of a specific student  
   - Body: JSON object with updated student details
   - Response: JSON object of the updated student

5. **DELETE /api/students/:id**: Remove a student from the list  
   - Response: JSON object of the deleted student

### Usage Instructions
- Use an API client like Postman or cURL to test the endpoints.
- Ensure your server is running before making requests.

## Note
Make sure to check the repository for additional configuration options and setup instructions.