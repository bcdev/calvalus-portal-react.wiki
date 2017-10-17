## Rationale
The backend component (Java) is protected by authentication because it has direct access to Calvalus. It is non-trivial for the frontend component (Javascript) to store credential information without exposing the security. 

## Ideas
To achieve this, it was proposed to deploy both the Java and JS applications under one servlet in Tomcat. This will then require the following workflow:
* Deploy both Java and JS applications on the same servlet
* A request comes to the servlet, initially handled by the javax filter, to extract the user name information
* This request is then forwarded/redirected to the frontend application with the user name information passed as URL path or query parameter
* Because the frontend app is located on the same servlet, no credential is required for this forwarding/redirection access
* Frontend app stores username information (just the user name) and use it the next time a request is sent to the Java application (for some endpoints only). There is no authentication required to access the Java application endpoints.