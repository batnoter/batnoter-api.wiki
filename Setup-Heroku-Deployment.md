#### Create `Production` environment in github
- Access environments from [https://github.com/vivekweb2013/gitnoter-api/settings/environments](https://github.com/vivekweb2013/gitnoter-api/settings/environments)

#### Setup `HEROKU_API_KEY` secret in Production environment.
- Get the heroku api create from [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

#### Login to heroku
```
heroku login
```

#### Set heroku remote link in local git repo
```
heroku git:remote -a gitnoter
```

#### Push heroku.yml file to heroku repo
```
git add heroku.yml
git commit -m "Add heroku.yml"
heroku stack:set container
git push heroku master
```