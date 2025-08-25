# Storage Management Solution

This is a personal project for managing storage using Appwrite as the backend. The application allows you to manage users, files, and storage buckets efficiently.

## Features

- User management
- File uploads and downloads
- Storage bucket management
- Secure authentication with Appwrite

## Getting Started

### Prerequisites

- Node.js (v16 or above)
- npm

### Installation

1. Clone the repository:
   ```sh
   git clone <your-repo-url>
   cd storage_management_solution
   ```

2. Install dependencies:
   ```sh
   npm install
   ```

3. Set up environment variables:
   - Copy the provided `.env.local` file or create your own in the project root.
   - Fill in your Appwrite credentials as shown below:

     ```
     NEXT_PUBLIC_APPWRITE_ENDPOINT="https://cloud.appwrite.io/v1"
     NEXT_PUBLIC_APPWRITE_PROJECT="your_project_id"
     NEXT_PUBLIC_APPWRITE_DATABASE="your_database_id"
     NEXT_PUBLIC_APPWRITE_USERS_COLLECTION="your_users_collection_id"
     NEXT_PUBLIC_APPWRITE_FILES_COLLECTION="your_files_collection_id"
     NEXT_PUBLIC_APPWRITE_BUCKET="your_bucket_id"
     NEXT_APPWRITE_KEY="your_api_key"
     ```

4. Start the development server:
   ```sh
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) to view the app in your browser.

## Usage

- Manage users and files through the web interface.
- All data is securely stored and managed via Appwrite.

## License

This project is for personal use.