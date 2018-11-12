First time:

`sudo gem install bundler`
`Bundle install`

Every time you want to edit and see:
`bundle exec middleman server` then docs will be available at http://localhost:4567

When you want to build:
`bundle exec middleman build --clean`

And then the docs are in `/opt/bitnami/apps/API/public` on the API instance. However, I haven't got permission to upload the files created by the last command by FTP. How to do?