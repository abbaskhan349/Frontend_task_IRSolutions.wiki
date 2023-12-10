Muhammad Abbas Khan

# AuthContext.tsx
## AuthContextType Interface
* AuthContextType defines the shape of the authentication context.
> isAuthenticated: A boolean indicating whether the user is authenticated.
> token: A string representing the authentication token.
> updateAuthState: A function to update the authentication state.
AuthContext Creation
AuthContext is created using createContext to provide a context for managing authentication state.
AuthProvider is a functional component that serves as the provider for the authentication context.
It uses the useState hook to manage the authentication state.
The updateAuthState function is defined to update the authentication state in a flexible manner.
The provider wraps its children with the AuthContext.Provider, providing access to the authentication state and update function.
useAuth Hook
useAuth is a custom hook that uses the useContext hook to access the authentication context.
If used outside the AuthProvider, it throws an error instructing to use it within the provider.
Login.tsx
Imports
Various modules and components are imported, including React, Axios, and custom components.
Interface
ResponseData interface defines the expected structure of the response data from the authentication API.
Login Component
Login is a functional component representing the login page.
It includes state variables for email and password, uses the useAuth hook to get authentication context, and useNavigate for navigation.
handleLogin is an asynchronous function handling the login process.
It sends a POST request to the authentication API with the provided email and password.
If successful, it updates the authentication state and navigates to the home page.
If there's an error, it handles Axios errors and logs relevant information.
JSX Structure
The component's JSX structure includes input fields for email and password, a "Keep me
logged in" checkbox, and buttons for signing in and signing in with Google.

Styled components and layout adhere to the provided design reference in Figma.
Responsive design considerations are evident in the structure, ensuring a seamless experience across devices.
Button.tsx
ButtonProps Interface
ButtonProps interface extends ButtonHTMLAttributes and adds a variant property for styling customization.
Button Component
Button is a functional component representing a customizable button.
It accepts a variant prop to determine the button's styling (default, primary, or secondary).
The getButtonStyle function returns the appropriate styling based on the variant.
The component renders a button with the calculated styling, maintaining fidelity to the design.
InputField.tsx
InputFieldProps Interface
InputFieldProps interface defines the properties accepted by the InputField component.
InputField Component
InputField is a functional component representing a customizable input field.
It includes a label, input type, value, onChange handler, placeholder, and optional minLength.
The component renders an input field with the provided properties, aligning with the design specifications.
Implementation Details for Frontend Task
Design Replication

The implementation closely replicates the design provided in the Figma reference, emphasizing attention to detail.
HTML, CSS/Tailwind CSS, and JavaScript/TypeScript are used for the implementation.
No UI frameworks like Antd or MUI are utilized.
Login and Authentication

The login page is integrated with the provided [Login API](https://dummyjson.com/auth/login).
Authentication flow is implemented using the Context API, managing the isAuthenticated state and the user token.
Private and public routes are set up to redirect users appropriately based on their authentication status.
Code Quality

Industry-standard best practices for HTML, CSS, and JavaScript/TypeScript are followed.
Code is organized effectively, promoting readability and maintainability.
Optional: ESLint and Prettier can be integrated for code linting and formatting.
Additional Features

Proper error handling is implemented for API interactions, providing a robust user experience.
A logout button is included on the homepage, demonstrating the authentication flow.
Vite is used for frontend tooling.
TypeScript is preferred for development.
Code splitting and lazy loading are implemented for scalability.
Accessibility best practices are considered to ensure a user-friendly experience for all users.
Submission Guidelines
Repository Sharing: Share your code repository with us for review.
Evaluation Criteria
Fidelity to Design: The implementation is evaluated based on its fidelity to the provided design in Figma.
Code Quality: The codebase is assessed for organization, documentation, and adherence to best practices.
Responsiveness: The responsiveness and user experience across different devices are considered.
Authentication Flow: The implementation of the authentication flow and routing is reviewed.
Performance Optimization and Accessibility: Best practices in performance optimization and accessibility are crucial evaluation criteria.