# AuthApp

# Description:
The AuthApp is a React-based web application designed to replicate a specified design with high fidelity. It features a login page with an integrated authentication system, focusing on clean code, responsiveness, and adherence to best practices.

## Technologies Used:
**React**: JavaScript library for building user interfaces.
**TypeScript**: A statically typed superset of JavaScript for improved code quality.
**Tailwind CSS**: A utility-first CSS framework for styling components.
****Axios**: A promise-based HTTP client for making API requests.**
**Vite:** A fast, opinionated frontend build tool.

## Features:
### Design Replication:

The application closely replicates the provided design using HTML, CSS (Tailwind CSS), and React.
Login and Authentication:

Integration with a provided login API (https://dummyjson.com/auth/login) is implemented.
Authentication flow is managed using the Context API or a similar mechanism.
Private and public routes are established with appropriate user redirection based on authentication status.
Login credentials ({"username": "kminchelle", "password": "0lelplR"}) are provided for testing## .

### Code Standard:
The code follows industry-standard best practices for HTML, CSS, and TypeScript.
Effective organization and documentation of the codebase are prioritized.
Optional: ESLint and Prettier can be set up for code linting and formatting.

## ### Additional Features:
Proper error handling is implemented for API interactions.
A logout button on the homepage demonstrates the authentication flow.
Vite is recommended for frontend tooling.
TypeScript is preferred for development.
Code splitting and lazy loading are implemented for scalability.
Accessibility considerations are embedded throughout the development process.

## Flow:
The user interacts with the login page, entering credentials and clicking the "Sign In" button.
The application makes an API request to the login endpoint with the provided credentials.
If authentication is successful, the user is redirected to the homepage; otherwise, appropriate error handling is applied.
The homepage includes a logout button to demonstrate the logout functionality.
Private routes ensure that unauthenticated users are redirected to the login page.