# Nextech

A corporate website built with NextJS.

| Previews                             |
| ------------------------------------ |
| *Homepage*<br/>![](previews/1.png)   |
| *About Page*<br/>![](previews/2.png) |

---

## Requirements

- npm >= 10.7.0

- node >= 20.12.2

- mongodb compass

---

## Environment Variables

- Download and install `MongoDB Compass` on your computer.

- Create a `MongoDB` database.

- Create an GitHub `OAuth` App and the "*Homepage URL*" will be:
  
  `http://localhost:3000/`

- "*Authorization callback URL*" will be: `http://localhost:3000/api/auth/callback/github`

- To generate `AUTH_SECRET` open `Bash` and paste the command or use any online `Auth Secret Generator`:
  
  ```bash
  openssl rand -base64 32
  ```

- Now, you will need to create and add the following environment variables to your `.env` file

`mongoDB = YOUR_MONGO_DB_CONNECTION_STRING`

`AUTH_SECRET = ANY_SECRET_KEY`

`AUTH_URL = http://localhost:3000/api/auth`

`GITHUB_ID = YOUR_GITHUB_OAUTH_APP_CLIENT_ID`

`GITHUB_SECRET = YOUR_GITHUB_OAUTH_APP_SECRET_KEY`

---

## Allow your IP (for MongoDB Atlas)

- Log in to your `MongoDB Atlas` account.

- Navigate to your project.

- In the sidebar under `Security`, click `Database & Network Access.`

- Under `Network Access`, click `IP Access List.`

- Click `Add IP Address.`

- Choose `Add Current IP Address`, manually enter your public IP address, or select `Allow Access from Anywhere.`

- Click `Confirm.`

---

## Installation

Open `cmd` or `bash` in the project directory.

```bash
npm install
```

---

## Run Locally

```bash
npm run dev
```

---

## To Access Admin Panel

First, register as a regular user. Then, open the `MongoDB shell`, connect to your database, and run the following command to switch to the admin user.  
Before running the command, make sure to replace **`username`** and **`email`** with your actual username and email address.

```mongodb
db.users.updateOne(
  { username: "your_username", email: "your_email" },
  { $set: { isAdmin: true } }
)
```

---

## License

[MIT](https://choosealicense.com/licenses/mit/)
