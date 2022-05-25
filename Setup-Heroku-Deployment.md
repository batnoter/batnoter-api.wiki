## Create `Production` environment in github
- Access environments from [https://github.com/vivekweb2013/gitnoter-api/settings/environments](https://github.com/vivekweb2013/gitnoter-api/settings/environments)

## Setup `HEROKU_API_KEY` secret in github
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
heroku create gitnoter
heroku stack:set container -a gitnoter
```

## Create postgres inside inside heroku app using addons
```
heroku addons:create heroku-postgresql:hobby-dev -a gitnoter
```
This will create a postgres instance inside `gitnoter` heroku app and it also sets the `DATABASE_URL` environment variable (heroku app config).

## Setup environment variables using heroku config
```
heroku config:set SECRETKEY='<secret>'
heroku config:set DATABASE_URL='<auto-set-by-heroku>'
heroku config:set DATABASE_SSLMODE='require'
heroku config:set DATABASE_DEBUG='true'
heroku config:set HTTPSERVER_PORT='$PORT'
heroku config:set HTTPSERVER_DEBUG='true'
heroku config:set OAUTH2_GITHUB_CLIENTID='<github_client_id>'
heroku config:set OAUTH2_GITHUB_CLIENTSECRET='<github_client_secret>'
heroku config:set OAUTH2_GITHUB_REDIRECTURL='https://gitnoter.herokuapp.com/api/v1/oauth2/github/callback'
```

## Prepare database
### Install postgres client psql if not installed already
```
brew install libpq
```

### Create `gitnoter` schema
```
heroku pg:psql -a gitnoter
CREATE SCHEMA IF NOT EXISTS gitnoter;
```

### Run database migration locally
Unfortunately heroku does not have an option to update the docker command (`CMD`) and run the image. So we can not use gitnoter docker image on heroku to run migrations. We can do it locally simply be running
```
migrate -path migrations -database "postgresql://user:password@host:5432/database?search_path=gitnoter&sslmode=require" -verbose up
```
Just replace the postgres url with the [heroku config](https://dashboard.heroku.com/apps/gitnoter/settings) `DATABASE_URL` value.

After successful migration restart heroku app
```
heroku restart -a gitnoter
```

## Check application logs using below heroku cli
```
heroku logs -a gitnoter --tail
```

## References & useful links
- [Manage Hero Postgres using CLI](https://devcenter.heroku.com/articles/managing-heroku-postgres-using-cli)
- [Pushing an Existing Image to Heroku](https://devcenter.heroku.com/articles/container-registry-and-runtime#pushing-an-existing-image)