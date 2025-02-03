# Run Your Own Wasl

## Installing Core Dependencies

### Install Nodejs with npm

**Windows:**

```sh
# Download and install fnm:
winget install Schniz.fnm

# Download and install Node.js:
fnm install 22

# Verify the Node.js version:
node -v # Should print "v22.13.1".

# Verify npm version:
npm -v # Should print "10.9.2".
```

**Linux:**

```sh
# Download and install fnm:
curl -o- https://fnm.vercel.app/install | bash

# Download and install Node.js:
fnm install 22

# Verify the Node.js version:
node -v # Should print "v22.13.1".

# Verify npm version:
npm -v # Should print "10.9.2".
```


### Install Mongodb
You can use Their [Cloud M0](https://www.mongodb.com/) offering for free or you can install it locally 
- [Windows](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/#std-label-install-mdb-community-windows)
- [Linux](https://www.mongodb.com/docs/manual/administration/install-on-linux/#std-label-install-mdb-community-edition-linux)
- [MacOS](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-os-x/#std-label-install-mdb-community-macos)
- [Docker](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-community-with-docker/#std-label-docker-mongodb-community-install)

## Running the Code

**Get the code from github**

```sh
git clone https://github.com/abo3skr2019/Student-Club-Management-System
```

**cd to directory**

```sh
cd Student-Club-Management-System
```
**Fill out Environment Variables**

```env
PORT=


GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
GOOGLE_CALLBACK_URI="http://localhost:5000/google/callback"

GITHUB_CLIENT_ID=""
GITHUB_CLIENT_SECRET=""
GITHUB_CALLBACK_URI="http://localhost:5000/github/callback"

MONGODB_URI=""

```
**Install NPM packages**

```sh
npm i
```

**Run the code for development**

```sh
npm run dev
```