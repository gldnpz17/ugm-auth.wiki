# Getting Started

## Some Basic Terminologies
I made up some of these terms. But it's better than nothing.
* Identity Verification Server : It's the back end of this service you're about to use.
* Client : Your application. We'll assume it's a web app. ([what if it isn't?](https://github.com/gldnpz17/ugm-auth/wiki/Getting-Started#what-if-i-dont-want-to-build-a-web-app-what-if-i-want-to-build-a-mobile-app))
  * Client front end : The front end of your application.
  * Client back end : The back end of your application.

## The Identity Verification Flow
![image](https://user-images.githubusercontent.com/55144706/171125913-0a46b800-1fa9-4695-9d71-6917441cc15d.png)

The steps you'll have to handle are marked in **bold**.
1. **The first step is to direct the web browser to the identity verification login page. Include the client ID (which you'll obtain once you've registered your app) in the query string. The URL looks something like this : `https://ugm-auth.vercel.app/login?clientId=<<YOUR CLIENT ID>>`**
2. The browser will then display the identity verification server login page. Your end users will fill in this login form with their UGM ID and UGM password. The form looks more or less like this :
![image](https://user-images.githubusercontent.com/55144706/171127314-a2859b32-a54a-4727-857f-2f6f9b26171b.png)

3. Once the user clicks "Login" the browser will send their UGM ID, password, and your application's client ID.
4. **The browser will be redirected to the redirect URL you've provided in the registration process. An auth token will be provided in the query string.**
5. **Send the aforementioned auth token in the query string alongside any of your cookies or other such things you use to identify your user from your front end to your back end. ([Why do this?](https://github.com/gldnpz17/ugm-auth/wiki/Getting-Started#why-do-i-need-to-exchange-the-auth-token-with-an-access-token)**
6. **Exchange the auth token for an access token by making an HTTP request the identity verification server containing the auth token, your client ID, and your client secret. ([See what the HTTP request looks like](https://github.com/gldnpz17/ugm-auth/wiki/Getting-Started#what-does-the-http-request-to-exchange-the-auth-token-with-an-access-token-look-like))**
7. **You'll receive your access token in the HTTP response. The access token you received is only valid for a certain student. And it's actually a JSON Web Token (JWT). Decode the JWT using whatever library you prefer to get the student's information. ([What information?](https://github.com/gldnpz17/ugm-auth/wiki/Getting-Started#what-information-is-actually-contained-in-the-access-token-jwt))**
8. **Send an HTTP request to get even more information about a particular student. Include the access token for that particular student in the header. ([What does the HTTP request look like?](https://github.com/gldnpz17/ugm-auth/wiki/Getting-Started#what-does-the-http-request-to-get-a-particular-students-information-look-like))**
9. **The identity verification server will send the details about the student you requested.**

## FAQ (idk why it's called a FAQ since no one asked, but whatever.)
### Why do i need to exchange the auth token with an access token?
You might be asking, "Why do i have to exchange the auth token with an access token? Why not use the auth token directly?" (why else would you be here?). The reason for that is security. Since the auth token is sent from the front end there's a risk that it might've been compromised. Therefore we exchange it with an access token by providing it alongside the client secret (which hopefully is stored securely in the back end).

### What does the HTTP request to exchange the auth token with an access token look like?
#### Request
`POST https://ugm-auth.vercel.app/api/auth/get-access-token`

Body: 
```
{
  authToken: <<The auth token you received from the front end>>
  clientId: <<The client ID you received after registering your application>>
  clientSecret: <<The client secret you received after registering your application>>
}
```
#### Response
`200 OK`

Body: 
```
{
  accessToken: <<Your access token>>
}
```

### What information is actually contained in the access token JWT?
```
sub: <<Your client ID>>
type: "AccessToken" (A constant string, no need to care about it.)
student: {
  id: <<The student ID>>
  niu: <<The student NIU>>
}
```

### What's the difference between the student ID and NIU?
I'm not actually sure whether or not NIUs are recycled after a student graduates. So every student added to the identity verification server's database gets a unique ID even if they have the same NIU.

### What does the HTTP request to get a particular student's information look like?
#### Request
`GET https://ugm-auth.vercel.app/api/identity/<<Student ID>>`

Headers:
* `Authorization`: `Bearer <<The access token for the student you're requesting>>`

#### Response
`200 OK`

Body: 
```
{
  _id: <<The student ID>>
  name: <<The student's full name>>
  values: [
    {
       attribute: {
          _id: <<The attribute ID>>
          name: <<The attribute name>>
          description: <<The attribute description>>
       }
       value: <<The value of this attribute(as a string)>>
    }
  ]
}
```

## What if i don't want to build a web app? What if i want to build a mobile app?
Uhh, just treat the client front end and the client back end as the same application for now. You'll still need to redirect the user to the browser and handle the redirect back to your application though.
