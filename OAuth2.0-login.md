# Python code for OAuth2.0 login
Reusable Python script for logging in using OAuth 2.0, you can use the requests library along with requests-oauthlib. Below is a basic example of how to implement OAuth 2.0 login. This example assumes you are using a generic OAuth 2.0 provider.

### Prerequisites
Make sure you have the required libraries installed. You can install them using pip:

```bash
pip install requests requests-oauthlib
```
### OAuth 2.0 Login Script
```python
import requests
from requests_oauthlib import OAuth2Session

# Replace these values with your application's credentials
CLIENT_ID = 'your_client_id'
CLIENT_SECRET = 'your_client_secret'
AUTHORIZATION_BASE_URL = 'https://provider.com/oauth2/auth'
TOKEN_URL = 'https://provider.com/oauth2/token'
REDIRECT_URI = 'https://your_redirect_uri.com/callback'
SCOPE = ['your_scope']  # Define the scopes you need

def oauth_login():
    # Create an OAuth2 session
    oauth = OAuth2Session(CLIENT_ID, redirect_uri=REDIRECT_URI, scope=SCOPE)

    # Redirect user to the authorization URL
    authorization_url, state = oauth.authorization_url(AUTHORIZATION_BASE_URL)
    print('Please go to this URL and authorize:', authorization_url)

    # Get the authorization response from the user
    redirect_response = input('Paste the full redirect URL here: ')

    # Fetch the access token
    oauth.fetch_token(TOKEN_URL, authorization_response=redirect_response,
                      client_secret=CLIENT_SECRET)

    # Now you can use the oauth session to make requests
    return oauth

if __name__ == '__main__':
    oauth_session = oauth_login()
    
    # Example of making an authenticated request
    response = oauth_session.get('https://provider.com/api/user')
    print('User info:', response.json())
```

### Explanation
1. **Configuration**: Replace `CLIENT_ID`, `CLIENT_SECRET`, `AUTHORIZATION_BASE_URL`, `TOKEN_URL`, `REDIRECT_URI`, and SCOPE with your OAuth provider's details.
1. **OAuth2Session**: This class manages the OAuth 2.0 flow.
1. **Authorization URL**: The user is redirected to this URL to authorize the application.
1. **Redirect Response**: After authorization, the user is redirected back to your application with a code. The user needs to paste this URL back into the script.
1. **Fetch Token**: The script exchanges the authorization code for an access token.
1. **Authenticated Requests**: You can use the `oauth_session` to make authenticated requests to the API.

### Usage
Run the script, follow the printed URL to authorize, and paste the redirect URL back into the script. The script will then fetch the access token and allow you to make authenticated requests.

## To convert the OAuth 2.0 login script into a reusable module or library
follow these steps:

1. **Organize the Code**: Structure the code into a class or functions that can be easily imported and used in other scripts.
1. **Create a Module**: Save the code in a Python file (e.g., `oauth2_login.py`).
1. **Add Documentation**: Include docstrings to explain the purpose of the module and its functions.
1. **Handle Configuration**: Allow configuration through parameters or environment variables.

Here’s how you can refactor the script into a module:
### Step 1: Create the Module
Create a file named `oauth2_login.py` and add the following code:
```python
import requests
from requests_oauthlib import OAuth2Session

class OAuth2Login:
    def __init__(self, client_id, client_secret, authorization_base_url, token_url, redirect_uri, scope=None):
        self.client_id = client_id
        self.client_secret = client_secret
        self.authorization_base_url = authorization_base_url
        self.token_url = token_url
        self.redirect_uri = redirect_uri
        self.scope = scope or []

    def get_authorization_url(self):
        """Generate the authorization URL."""
        oauth = OAuth2Session(self.client_id, redirect_uri=self.redirect_uri, scope=self.scope)
        authorization_url, state = oauth.authorization_url(self.authorization_base_url)
        return authorization_url

    def fetch_token(self, redirect_response):
        """Fetch the access token using the redirect response."""
        oauth = OAuth2Session(self.client_id, redirect_uri=self.redirect_uri)
        token = oauth.fetch_token(self.token_url, authorization_response=redirect_response,
                                  client_secret=self.client_secret)
        return oauth, token

    def get_user_info(self, oauth):
        """Fetch user information using the authenticated session."""
        response = oauth.get('https://provider.com/api/user')  # Change to your user info endpoint
        return response.json()

# Example usage
if __name__ == '__main__':
    # Replace these values with your application's credentials
    CLIENT_ID = 'your_client_id'
    CLIENT_SECRET = 'your_client_secret'
    AUTHORIZATION_BASE_URL = 'https://provider.com/oauth2/auth'
    TOKEN_URL = 'https://provider.com/oauth2/token'
    REDIRECT_URI = 'https://your_redirect_uri.com/callback'
    SCOPE = ['your_scope']

    oauth2_login = OAuth2Login(CLIENT_ID, CLIENT_SECRET, AUTHORIZATION_BASE_URL, TOKEN_URL, REDIRECT_URI, SCOPE)

    # Get the authorization URL
    print('Please go to this URL and authorize:', oauth2_login.get_authorization_url())

    # Get the redirect response from the user
    redirect_response = input('Paste the full redirect URL here: ')

    # Fetch the access token
    oauth_session, token = oauth2_login.fetch_token(redirect_response)

    # Get user info
    user_info = oauth2_login.get_user_info(oauth_session)
    print('User info:', user_info)
```
### Step 2: Using the Module
You can now import this module in other Python scripts. Here’s an example of how to use it:
```python
from oauth2_login import OAuth2Login

# Replace these values with your application's credentials
CLIENT_ID = 'your_client_id'
CLIENT_SECRET = 'your_client_secret'
AUTHORIZATION_BASE_URL = 'https://provider.com/oauth2/auth'
TOKEN_URL = 'https://provider.com/oauth2/token'
REDIRECT_URI = 'https://your_redirect_uri.com/callback'
SCOPE = ['your_scope']

oauth2_login = OAuth2Login(CLIENT_ID, CLIENT_SECRET, AUTHORIZATION_BASE_URL, TOKEN_URL, REDIRECT_URI, SCOPE)

# Get the authorization URL
print('Please go to this URL and authorize:', oauth2_login.get_authorization_url())

# Get the redirect response from the user
redirect_response = input('Paste the full redirect URL here: ')

# Fetch the access token
oauth_session, token = oauth2_login.fetch_token(redirect_response)

# Get user info
user_info = oauth2_login.get_user_info(oauth_session)
print('User info:', user_info)
```
### Step 3: Documentation and Configuration

* **Docstrings**: Ensure that each method has a docstring explaining its purpose.
* **Configuration**: You can enhance the module by allowing configuration through environment variables or a configuration file for better security and flexibility.
### Step 4: Packaging 
To package your Python module for distribution, you can create a `setup.py` file. This file contains metadata about your package and instructions on how to install it. Below is an example of a setup.py file for the `oauth2_login` module.

### `setup.py`
```python
from setuptools import setup, find_packages

setup(
    name='oauth2_login',  # Name of your package
    version='0.1.0',  # Version of your package
    author='Your Name',  # Your name
    author_email='your.email@example.com',  # Your email
    description='A simple OAuth 2.0 login module for Python',  # Short description
    long_description=open('README.md').read(),  # Long description from README file
    long_description_content_type='text/markdown',  # Format of the long description
    url='https://github.com/yourusername/oauth2_login',  # URL to your project (if applicable)
    packages=find_packages(),  # Automatically find packages in the directory
    install_requires=[
        'requests',  # List of dependencies
        'requests-oauthlib',
    ],
    classifiers=[
        'Programming Language :: Python :: 3',  # Specify the Python version
        'License :: OSI Approved :: MIT License',  # License type
        'Operating System :: OS Independent',  # OS compatibility
    ],
    python_requires='>=3.6',  # Minimum Python version required
)
```
### Explanation of the Fields

* **name**: The name of your package. This is how it will be referenced when installed via pip.
* **version**: The current version of your package. Follow semantic versioning (e.g., `0.1.0`).
* **author**: Your name or the name of the organization.
* **author_email**: Your email address for contact.
* **description**: A short summary of what your package does.
* **long_description**: A detailed description of your package, typically pulled from a `README.md` file.
* **long_description_content_type**: Specifies the format of the long description (e.g., Markdown).
* **url**: The URL for your project, such as a GitHub repository.
* **packages**: Automatically finds and includes all packages in the directory.
* **install_requires**: A list of dependencies that your package needs to function.
* **classifiers**: A list of classifiers that provide metadata about your package (e.g., supported Python versions, license).
* **python_requires**: Specifies the minimum Python version required to use your package.
### Step 1: Build the Package
To build your package, navigate to the directory containing your setup.py file and run the following command:
```bash
python setup.py sdist bdist_wheel
```
This command will create a `dist` directory containing the packaged files.
### Step 2: Install the Package Locally
You can install your package locally using pip:
```bash
pip install .
```
### Step 4: Upload to PyPI
If you want to share your package with others, you can upload it to the Python Package Index (PyPI). You will need to create an account on PyPI and use `twine` to upload your package:
1. Install `twine` if you haven't already:
```bash
pip install twine
```
1. Upload your package: 
```bash
twine upload dist/*
```
