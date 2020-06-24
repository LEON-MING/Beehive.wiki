Please read this doc: https://docs.google.com/document/d/15aUaZvXgN4vx0uydY9dOGFsGi6fUIIlI4yiJIS02Lyg/edit

# First Time Setup
Install docker  
Install rbenv  
Install the right version of ruby with rbenv
```
git clone https://github.com/asuc-octo/Beehive.git
git clone https://github.com/LEON-MING/beehive-secrets
cp beehive-secrets/.env Beehive/
cp beehive-secrets/database.yml Beehive/config/
cp beehive-secrets/*.pem Beehive/config/apache2/
```

# Running the Server
Locally this can take 1 of 2 forms: 1) spinning up the Docker container, or 2) running puma, the local app server.
Method 1:
```
cd Beehive
docker-compose up --build
sudo vim /etc/hosts
add “127.0.0.1 beehive.berkeley.edu” to the end of /etc/hosts

```
Method 2:
```
cd Beehive
rails serve
```
The second method is sufficient most of the time, but the first one is very helpful if you would like to emulate the production environment.