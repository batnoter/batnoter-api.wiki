# Host GitNoter API Docker Application on Heroku

## Create github environments for staging and production deployment
- Go to github repository and open `Settings > Environments`
- Create environments `Staging` and `Production`

## Setup heroku api key secret in github
- Go to [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)
- Scroll down to `API Key` secret
- Click on Reveal button and copy the api key
- Now go to github repository and open `Settings > Secrets > Action`
- Add a secret `HEROKU_API_KEY` with the copied value

## Login to heroku
```
heroku login
```

## Create gitnoter app & set the stack to container
```
# create staging instance
heroku create gitnoter-staging
heroku stack:set container -a gitnoter-staging

# create production instance
heroku create gitnoter
heroku stack:set container -a gitnoter
```

## Point api subdomain to heroku app
### Using heroku's custom domain feature
```
heroku domains:add api.gitnoter.com -a gitnoter
```
Then go to your domain registrar and configure the the CNAME DNS record to point to heroku app
```
Type:CNAME Host:api Value:gitnoter.herokuapp.com
```
**NOTE:** To add a custom domain using heroku, you will need to have your heroku account verified by adding credit card (heroku does not charge you for custom subdomain). If you don't have a credit card or you do not wish to use it with heroku you can use the below alternate method that makes use of Cloudflare workers and creates a reverse proxy to heroku app.

### Using Cloudflare reverse proxy worker
- Login to your cloudflare account
- Add the site, setup the cloudflare name servers as instructed in the process
- Click on `Workers > Create a Service`
- Add the following
  ```
  addEventListener('fetch', event => {
    event.respondWith(handleRequest(event.request))
  })

  async function handleRequest(request) {
    // new URL object to play with,
    // based on the one being requested.
    // e.g. https://domain.com/blog/page
    var url = new URL(request.url)
    // set hostname to the place we're proxying requests from
    url.hostname = "gitnoter.herokuapp.com"
  
    // pass the modified url back to the request,
    let response = await fetch(url, request)
    return response;
  }
  ```
  Name the service as `batnoter-api`
- Now go to `Websites > batnoter.com > Workers > HTTP Routes > Add Route` and add the following route
- Add route as `api.batnoter.com/*` and choose `batnoter-api` from dropdown and save the route

This will now reverse proxy all the requests to the `api.batnoter.com` to `batnoter.herokuapp.com`

## Create postgres inside inside heroku app using addons
```
# create staging instance
heroku addons:create heroku-postgresql:hobby-dev -a gitnoter-staging

# create production instance
heroku addons:create heroku-postgresql:hobby-dev -a gitnoter
```
This will create a postgres instances inside respective heroku apps and it also sets the `DATABASE_URL` environment variable (heroku app config).

## Setup environment variables using heroku config
```
# setup staging app configs
heroku config:set APP_SECRETKEY='<secret>' -a gitnoter-staging
heroku config:set APP_CLIENTURL='http://localhost:3000' -a gitnoter-staging
heroku config:set DATABASE_SSLMODE='require' -a gitnoter-staging
heroku config:set DATABASE_DEBUG='true' -a gitnoter-staging
heroku config:set HTTPSERVER_PORT='$PORT' -a gitnoter-staging
heroku config:set HTTPSERVER_DEBUG='true' -a gitnoter-staging
heroku config:set OAUTH2_GITHUB_CLIENTID='<github_client_id>' -a gitnoter-staging
heroku config:set OAUTH2_GITHUB_CLIENTSECRET='<github_client_secret>' -a gitnoter-staging
heroku config:set OAUTH2_GITHUB_REDIRECTURL='https://gitnoter-staging.herokuapp.com/api/v1/oauth2/github/callback' -a gitnoter-staging

# setup production app configs
heroku config:set APP_SECRETKEY='<secret>' -a gitnoter
heroku config:set APP_CLIENTURL='https://gitnoter.com' -a gitnoter
heroku config:set DATABASE_SSLMODE='require' -a gitnoter
heroku config:set DATABASE_DEBUG='true' -a gitnoter
heroku config:set HTTPSERVER_PORT='$PORT' -a gitnoter
heroku config:set HTTPSERVER_DEBUG='true' -a gitnoter
heroku config:set OAUTH2_GITHUB_CLIENTID='<github_client_id>' -a gitnoter
heroku config:set OAUTH2_GITHUB_CLIENTSECRET='<github_client_secret>' -a gitnoter
heroku config:set OAUTH2_GITHUB_REDIRECTURL='https://gitnoter.herokuapp.com/api/v1/oauth2/github/callback' -a gitnoter
```

## Prepare database
### Install postgres client psql if not installed already
```
brew install libpq
```

### Create `gitnoter` schema
```
# create schema in staging instance
heroku pg:psql -a gitnoter-staging
CREATE SCHEMA IF NOT EXISTS gitnoter;

# create schema in production instance
heroku pg:psql -a gitnoter
CREATE SCHEMA IF NOT EXISTS gitnoter;
```

### Run database migration locally
Unfortunately heroku does not have an option to update the docker command (`CMD`) and run the image. So we can not use gitnoter docker image on heroku to run migrations. We can do it locally simply be running
```
migrate -path migrations -database "postgresql://user:password@host:5432/database?search_path=gitnoter&sslmode=require" -verbose up
```
Just replace the postgres url with the [heroku config](https://dashboard.heroku.com/apps/gitnoter/settings) `DATABASE_URL` value.

**NOTE:** Make sure to provide `?search_path=gitnoter&sslmode=require` in the connection url

After successful migration restart the respective heroku app
```
heroku restart -a gitnoter-staging
heroku restart -a gitnoter
```

## Check application logs using below heroku cli
```
heroku logs -a gitnoter-staging --tail
heroku logs -a gitnoter --tail
```

## Download & apply postgres database dump
```
# take the db dump
pg_dump -Fc -c --no-acl --no-owner -h <DB_HOST> -U <DB_USER> <DB_NAME> > db.dump

# restore the db dump by overriding any existing database if exist
pg_restore --verbose --clean --no-acl --no-owner -h <DB_HOST> -U <DB_USER> -d <DB_NAME> db.dump
```

## Convert postgres database dump to sql file
```
pg_restore db.dump > db.sql
```

## References & useful links
- [Manage Hero Postgres using CLI](https://devcenter.heroku.com/articles/managing-heroku-postgres-using-cli)
- [Pushing an Existing Image to Heroku](https://devcenter.heroku.com/articles/container-registry-and-runtime#pushing-an-existing-image)