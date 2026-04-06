# TeachGrid Backend

This repository contains the backend code for the TeachGrid web application. It is a Node.js/Express application providing a RESTful API and connecting to a MongoDB database.

## Features

- **RESTful API** built with Express.js
- **User Authentication & Authorization** using JWT (JSON Web Tokens) and bcryptjs
- **Database connections** using Mongoose for MongoDB
- **File Uploads & Cloud Storage** integration with Multer and Cloudinary
- **Email Notifications** via Nodemailer
- **Document Generation** including PDF generation (pdfkit) and CSV exports (csv-stringify)

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB via Mongoose
- **Authentication:** jsonwebtoken, bcryptjs

## Getting Started

### Prerequisites

- Node.js installed
- MongoDB instance (local or MongoDB Atlas)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository_url>
   ```
2. Navigate to the project directory:
   ```bash
   cd wahs_01_teachgrid_backend
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

### Environment Variables

Create a `.env` file in the root directory and add the necessary environment variables. The `.env` file typically requires the following configuration:

```env
PORT=3000
# Add your MongoDB connection string
MONGODB_URI=your_mongodb_connection_string
# JWT configuration
JWT_SECRET=your_jwt_secret
# Cloudinary configuration
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
# Nodemailer configuration
EMAIL_USER=your_smtp_email
EMAIL_PASS=your_smtp_password
```

### Running the Application

To start the server in development mode (with hot-reloading using nodemon):
```bash
npm run dev
```

To start the server for production:
```bash
npm start
```

## License

This project is licensed under the ISC License.