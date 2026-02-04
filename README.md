# BeatHub Backend

A MongoDB and Mongoose–based data layer for a music streaming application. This project demonstrates schema design, data relationships, and database seeding.

## How to Run

1. Install dependencies:
   npm install
   npm i express mongoose dotenv

2. Create a .env file in the root directory and add your MongoDB connection string:
   MONGO_URI=your_mongodb_connection_string_here

3. Run the seed script:
   node scripts/seed.js

If the script runs without errors, the database will be populated with sample data.
