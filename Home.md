Welcome to the Docs wiki!
Reusable Python script for logging in using OAuth 2.0, you can use the requests library along with requests-oauthlib. Below is a basic example of how to implement OAuth 2.0 login. This example assumes you are using a generic OAuth 2.0 provider.
Prerequisites

Make sure you have the required libraries installed. You can install them using pip:

bash

pip install requests requests-oauthlib

OAuth 2.0 Login Script

python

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

Explanation

    Configuration: Replace CLIENT_ID, CLIENT_SECRET, AUTHORIZATION_BASE_URL, TOKEN_URL, REDIRECT_URI, and SCOPE with your OAuth provider's details.
    OAuth2Session: This class manages the OAuth 2.0 flow.
    Authorization URL: The user is redirected to this URL to authorize the application.
    Redirect Response: After authorization, the user is redirected back to your application with a code. The user needs to paste this URL back into the script.
    Fetch Token: The script exchanges the authorization code for an access token.
    Authenticated Requests: You can use the oauth_session to make authenticated requests to the API.

Usage

Run the script, follow the printed URL to authorize, and paste the redirect URL back into the script. The script will then fetch the access token and allow you to make authenticated requests.