# cde-transformer

## Overview
The `cde-transformer` microservice is designed to aggregate file metadata from multiple Construction Data Environments (CDEs). This service provides a unified API to access file information from various sources, facilitating better data management and integration in construction projects.

## Features
- Aggregates file metadata from multiple CDE providers.
- Implements pagination and rate limiting for efficient data retrieval.
- Provides a RESTful API for accessing aggregated file metadata.

## Project Structure
```
cde-transformer
├── src
│   ├── app.ts                  # Entry point of the microservice
│   ├── config
│   │   └── index.ts            # Configuration settings
│   ├── controllers
│   │   └── metadataController.ts # Handles incoming requests for file metadata
│   ├── routes
│   │   └── metadataRoutes.ts    # Defines API routes for metadata
│   ├── services
│   │   └── metadataAggregator.ts # Logic for fetching and aggregating metadata
│   ├── utils
│   │   └── index.ts             # Utility functions for data handling
│   └── types
│       └── index.ts             # TypeScript interfaces for data structures
├── package.json                 # npm configuration file
├── tsconfig.json                # TypeScript configuration file
└── README.md                    # Project documentation
```

## Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   cd cde-transformer
   ```

2. Install dependencies:
   ```
   npm install
   ```

3. Create a `.env` file in the root directory and configure your environment variables as needed.

## Usage
To start the microservice, run:
```
npm start
```
The service will be available at `http://localhost:3000/v1/files`.

## Design Choices
- **Microservice Architecture**: The project is structured as a microservice to allow for scalability and independent deployment.
- **TypeScript**: TypeScript is used for type safety and better development experience.
- **Express**: The Express framework is utilized for handling HTTP requests and routing.

## Contributing
Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License
This project is licensed under the MIT License."# Microservice---Node.Js" 
