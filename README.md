## Installation

1. **Clone the repository** 
   ```bash
   git clone 
   ```

2. **Install dependencies**:
   Run the following command to install all necessary packages defined in `package.json`:
   ```bash
   npm install
   ```

## Running the Application

To start the server, use the following command:
```bash
npm start
```
The server will run on `http://localhost:9000`.

## API Endpoints

The API supports the following features:
- **POST** `/books` - Add a new book.
- **GET** `/books` - Get all books.
- **GET** `/books/{id}` - Get book details by ID.
- **PUT** `/books/{id}` - Update book data by ID.
- **DELETE** `/books/{id}` - Delete a book by ID.

## Features
- Modular code structure using ES6 Modules.
- Integration with `@hapi/hapi` framework.
- Unique ID generation using `nanoid`.
- CORS enabled for all origins.