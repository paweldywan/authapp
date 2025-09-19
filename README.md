# AuthApp - Azure AD Authentication Console Application

A simple .NET 9.0 console application that demonstrates Azure Active Directory (Azure AD) authentication using Microsoft Authentication Library (MSAL).

## Description

This application shows how to:
- Authenticate users with Azure AD using MSAL
- Acquire access tokens both silently and interactively
- Use environment variables for secure configuration
- Access Microsoft Graph API with proper scopes

## Prerequisites

- .NET 9.0 SDK or later
- Azure AD tenant and application registration
- Visual Studio, Visual Studio Code, or any .NET compatible IDE

## Setup

### 1. Azure AD App Registration

1. Go to the [Azure Portal](https://portal.azure.com)
2. Navigate to **Azure Active Directory** > **App registrations**
3. Click **New registration**
4. Configure your application:
   - **Name**: Choose a descriptive name (e.g., "AuthApp")
   - **Supported account types**: Select appropriate option for your needs
   - **Redirect URI**: Select "Public client/native (mobile & desktop)" and use `http://localhost`
5. After registration, note down:
   - **Application (client) ID**
   - **Directory (tenant) ID**

### 2. Environment Configuration

Create a `.env` file in the project root directory:

```env
CLIENT_ID=your-application-client-id
TENANT_ID=your-tenant-id
```

**Important**: Never commit the `.env` file to version control. Add it to your `.gitignore` file:

```gitignore
.env
```

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd authapp
   ```

2. Restore NuGet packages:
   ```bash
   dotnet restore
   ```

3. Create and configure your `.env` file as described above.

## Usage

Run the application:

```bash
dotnet run
```

The application will:
1. Load configuration from the `.env` file
2. Attempt to acquire an access token silently (from cache)
3. If silent acquisition fails, prompt for interactive authentication
4. Display the acquired access token

## Dependencies

- **Microsoft.Identity.Client** (4.77.0) - Microsoft Authentication Library for .NET
- **dotenv.net** (4.0.0) - Environment variable management

## Project Structure

```
authapp/
├── Program.cs              # Main application logic
├── authapp.csproj         # Project configuration
├── authapp.sln           # Solution file
├── .env                  # Environment variables (not in repo)
└── README.md            # This file
```

## Authentication Flow

1. **Silent Token Acquisition**: The app first tries to get a token from the cache
2. **Interactive Authentication**: If no cached token exists, the user is prompted to sign in
3. **Token Display**: The acquired access token is displayed in the console

## Security Considerations

- Store sensitive configuration in environment variables or Azure Key Vault
- Never hardcode client secrets or other sensitive data
- The access token should be handled securely and not logged in production
- Consider token caching and refresh strategies for production applications

## Troubleshooting

### Common Issues

1. **Environment variables not found**:
   - Ensure the `.env` file exists in the project root
   - Verify the variable names match exactly (`CLIENT_ID`, `TENANT_ID`)

2. **Authentication errors**:
   - Check that the Azure AD app registration is configured correctly
   - Verify the tenant ID and client ID are correct
   - Ensure the redirect URI is configured in Azure AD

3. **Permission errors**:
   - Verify that the required API permissions are granted in Azure AD
   - Check if admin consent is required for the requested scopes

## Next Steps

Consider extending this application with:
- Microsoft Graph API calls using the acquired token
- Token caching improvements
- Error handling and retry logic
- Configuration for different environments
- Logging and monitoring

## License

This project is provided as-is for educational and demonstration purposes.

## Contributing

Feel free to submit issues and pull requests to improve this example application.