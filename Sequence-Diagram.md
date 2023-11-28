# Sign-in

```mermaid
sequenceDiagram
	participant Browser
	participant mrc-api
	participant Google

	Browser ->> +mrc-api: Initiate sign-in request
	activate Browser
	activate Browser
	
	mrc-api ->> mrc-api: Generate anti-forgery state
	
	mrc-api ->> -Browser: Provide authentication URL
	deactivate Browser

	Browser ->> +Google: Request user authentication
	activate Browser
	
	Google ->> -Browser: Return sign-in redirect URL and authorization code
	deactivate Browser

	Browser ->> +mrc-api: Request sign-in with authorization code
	activate Browser
	
	mrc-api ->> mrc-api: Confirm state token
	
	mrc-api ->> +Google: Request access token and ID token
	activate mrc-api

	Google ->> Google: Validate authorization code
		
	Google ->> -mrc-api: Return access token and ID token
	deactivate mrc-api
	
	mrc-api ->> mrc-api: Build user token

	mrc-api ->> -Browser: Provide user token cookie and redirect URL
	deactivate Browser
	deactivate Browser
```

# Sign-out
```mermaid
sequenceDiagram
	participant mrc-ui
	participant mrc-api
	
	mrc-ui ->> mrc-api: Request sign-out
	
	mrc-api ->> mrc-ui: Clear cookie
```