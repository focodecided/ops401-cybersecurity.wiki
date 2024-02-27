## Explain how a cross-site scripting attack works in non-technical terms.
A cross-site scripting (XSS) attack involves manipulating a website to return malicious code to users. When a user visits the compromised website, the malicious code executes in their browser and lets the attacker circumvent security controls. This gives the attacker access to anything the user can access on that website.

## What are the three types of XSS attacks?
The three main types of XSS attacks are:
- Reflected XSS: The malicious script comes from the current web request.
- Stored XSS: The malicious script is stored on the website's database and returned to users when they visit a compromised page.
- DOM-based XSS: The vulnerability exists in the website's client-side JavaScript code rather than server-side code.

## If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
An attacker could:
- Impersonate the victim user
- Carry out any actions the user can perform
- Access any data the user can access
- Capture the user's login credentials
- Deface the website
- Inject malicious functionality into the website

## What are some security controls that can be implemented to prevent XSS attacks?
Some key security controls include:

- Input validation/filtering
- Output encoding
- Using appropriate response headers
- Implementing Content Security Policy
- Code reviews to find and fix vulnerabilities
- Web vulnerability scanning to identify XSS flaws

## Source:
https://portswigger.net/web-security/cross-site-scripting

## Things I want to learn more about.