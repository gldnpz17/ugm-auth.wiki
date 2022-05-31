# Building a Demo App
In order to better understand how this service works, we're going to build a demo application that uses it. ([View the full demo app here](https://github.com/gldnpz17/ugm-auth-demo-app))

## Register your application
Fill in the registration form at https://ugm-auth.vercel.app. Then press `Submit`

![image](https://user-images.githubusercontent.com/55144706/171150289-0f8b86bd-eb40-43fe-8a9d-e1b45fa2f353.png)

## Note the client ID and client secret
Keep the client secret well... secret. 

![image](https://user-images.githubusercontent.com/55144706/171152489-c3926d5f-79fa-42f9-8330-56df15e1a2ac.png)

## Initialize an express project
We're going to use ejs as the view/template engine. Then install the `axios` (To handle HTTP requests) and `jsonwebtoken` (To decode JWTs) package.

## Create a simple authentication system
This wouldn't be fit for any production system and is heavily simplified for demonstration purposes. We'll store the user data in an array. The login screen is just simple form.

**Server code :**
```javascript
const users = [
  {
    username: 'alice',
    password: 'alice-password',
    sessions: [],
    accessToken: null
  },
  {
    username: 'bob',
    password: 'bob-password',
    sessions: [],
    accessToken: null
  }
]

app.get('/login', (req, res) => res.render('login'))
app.post('/login', (req, res) => {
  const user = users.find(user => user.username === req.body.username)

  if (user && user.password === req.body.password) {
    const sessionId = Math.random().toString(36).substring(7)
    user.sessions.push(sessionId)
    res.cookie('session-cookie', sessionId, { maxAge: 3600 * 1000 })
    res.redirect('/')
  } else {
    res.redirect('/login')
  }
})
```

**Login page template :**
```html
<!DOCTYPE html>
<html>
  <head>
    <title>[Login] Demo App</title>
  </head>
  <body>
    <h1>Login to Demo App</h1>
    <form method="post">
      <label>username
        <input name="username" />
      </label>
      <label>password
        <input name="password" type="password" />
      </label>
      <button type="submit">login</button>
    </form>
  </body>
</html>
```

## Handle redirects and auth tokens
Get the logged in user from the session cookie, exchange the auth token for an access token and store the access token in the user object. Now we've paired the user with their UGM identity.

**Server code :**
```javascript
const CLIENT_ID = '<<Your client ID>>'
const CLIENT_SECRET = '<<Your client secret>>'

app.get('/handle-redirect', async (req, res) => {
  const sessionId = req.cookies['session-cookie']
  const user = users.find(u => u.sessions.find(s => s === sessionId))

  const response = await axios.post(`https://ugm-auth.vercel.app/api/auth/get-access-token`, {
    authToken: req.query.authToken,
    clientId: CLIENT_ID,
    clientSecret: CLIENT_SECRET
  })

  const accessToken = response.data.accessToken

  if (user) {
    user.accessToken = accessToken
    res.render('handle-auth-token', { status: 'successful' })
  } else {
    res.render('handle-auth-token', { status: 'failed' })
  }
})
```

**Redirect page template :**
```html
<!DOCTYPE html>
<html>
  <head>
    <title>[Handle Redirect] Demo App</title>
  </head>
  <body>
    <p>Account linking <%= status %></p>
    <a href="/">Back to Profile</a>
  </body>
</html>
```
## Display the user's data
Decode the access token JWT and obtain the student's information.

**Server code :**
```javascript
app.get('/', async (req, res) => {
  const sessionId = req.cookies['session-cookie']
  const user = users.find(u => u.sessions.find(s => s === sessionId))

  if (user) {
    let ugmIdentity = null
    if (user.accessToken) {
      const decodedAccessToken = jwt.decode(user.accessToken)
  
      const response = await axios.get(`https://ugm-auth.vercel.app/api/identity/${decodedAccessToken.student.id}`, {
        headers: {
          'Authorization': `Bearer ${user.accessToken}`
        }
      })
  
      ugmIdentity = response.data
    }

    res.render('profile', {
      clientId: CLIENT_ID,
      username: user.username, 
      ugmIdentity: ugmIdentity ? JSON.stringify(ugmIdentity) : 'Account not yet linked.'
    })
  } else {
    res.redirect('/login')
  }
})
```

**Profile page template :**
```html
<!DOCTYPE html>
<html>
  <head>
    <title>[Profile] Demo App</title>
  </head>
  <body>
    <h1>Profile</h1>
    <p>Welcome, <%= username %>!</p>
    <a href="/logout">Log Out</a>
    <a href="https://ugm-auth.vercel.app/login?clientId=<%= clientId %>">Link with UGM identity</a>
    <p><%= ugmIdentity %></p>
  </body>
</html>
```

## (Optional) handle user logout
**Server code :**
```javascript
app.get('/logout', (req, res) => {
  res.clearCookie('session-cookie')
  res.redirect('/login')
})
```