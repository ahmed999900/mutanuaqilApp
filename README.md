# MutanuaqilApp


MutanuaqilApp is a Node.js application designed to streamline and manage various aspects of transportation services, including trips, drivers, users, cars, fines, reviews, and support. Developed using the Express.js framework and MongoDB for data storage, MutanuaqilApp offers a robust and scalable solution for transportation businesses.


## Key Features:

1- Trip Management: Organize and manage trip details such as start and end locations, timings, prices, and available seats. Users can book trips, and drivers can accept or decline trip requests.

2- Driver Management: Maintain driver profiles with essential information such as name, email, phone number, and car details. Drivers can update their availability, view trip requests, and manage their schedules.

3- User Management: User authentication and profile management functionalities ensure secure access to the platform. Users can book trips, view trip history, and leave reviews for drivers.

4- Car Management: Keep track of cars associated with drivers, including car name, number, and image. This feature enables better management of vehicle resources and ensures compliance with regulatory requirements.

5- Fine Management: Track fines associated with users and manage fine records efficiently. This feature helps in enforcing penalties for violations and maintaining accountability.

6- Review System: Enable users to leave reviews and ratings for drivers based on their experiences. This feature promotes transparency and helps in maintaining service quality.

7- Support System: Provide users with a support system for addressing queries, complaints, and other assistance needs. This feature enhances user satisfaction and improves overall customer experience.

# Technologies Used:

- Node.js: Server-side runtime environment for building scalable and high-performance applications.

- Express.js: Web application framework for Node.js, used for building APIs and handling server-side logic.

- MongoDB: NoSQL database for storing and managing application data efficiently.

- Mongoose: MongoDB object modeling tool for Node.js, used for data modeling and schema validation.

- bcrypt: Library for hashing passwords securely, enhancing user authentication and data security.

- Firebase Admin: For push notifications and authentication services.

- Cloudinary: For image upload and management.

- JWT: For secure user authentication and authorization.

## Installation and Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- Firebase project (for notifications)

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ahmed999900/mutanuaqilApp.git
   cd mutanuaqilApp
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Configuration:**
   - Copy `.env.example` to `.env`
   - Update the environment variables with your actual values:
     ```bash
     cp .env.example .env
     ```
   - Edit `.env` file with your database connection string, JWT secret, Firebase credentials, etc.

4. **Firebase Setup:**
   - Create a Firebase project
   - Generate a service account key
   - Place the JSON file in the project root
   - Update the filename in your code if different from `wassallni-firebase-adminsdk-drj6g-a22505abb2.json`

5. **Database Setup:**
   - Ensure MongoDB is running
   - The application will connect using the connection string in your `.env` file

6. **Start the application:**
   ```bash
   npm start
   ```

The server will start on the port specified in your `.env` file (default: 3000).

## API Endpoints

The application provides RESTful APIs for:
- User authentication and management
- Driver management
- Trip booking and management
- Car registration
- Fine management
- Review system
- Support tickets

## Project Structure

```
mutanuaqilApp/
├── src/
│   ├── components/
│   │   ├── user/           # User management
│   │   ├── driver/         # Driver management
│   │   ├── Trip/           # Trip management
│   │   ├── driverCar/      # Car management
│   │   ├── Fines/          # Fine management
│   │   ├── review/         # Review system
│   │   ├── supportUser/    # Support system
│   │   ├── apologies/      # Apologies management
│   │   ├── flightTrip/     # Flight trip management
│   │   └── Handlers/       # Common handlers
│   ├── database/           # Database connection
│   └── utils/              # Utility functions
├── uploads/                # File uploads (excluded from git)
├── config/                 # Configuration files
├── app.js                  # Main application file
└── package.json           # Dependencies and scripts
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## License

This project is licensed under the ISC License.
