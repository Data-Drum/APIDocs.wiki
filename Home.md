First time:

`sudo gem install bundler`

`bundle install`

Every time you want to edit and see:
`bundle exec middleman server` then docs will be available at http://localhost:4567

When you want to build:
`bundle exec middleman build --clean`

Then copy the built folder contents to the `API` repo in the `public` folder.

Then add `<script id="ze-snippet" src="https://static.zdassets.com/ekr/snippet.js?key=71097c52-ed7a-4e63-b9d8-ab82a823829c"> </script>` just above `</head>`