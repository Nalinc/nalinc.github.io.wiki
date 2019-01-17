Welcome to the nalinc.github.io wiki!

Source lives in **source** branch. **master** branch is automatically maintained via deployment script. So make sure to change/update things only in 'source'. 

1. `$ git checkout source`

2. Change things

3. `$ bundle install`

4. `$ bundle exec jekyll serve`

5. `git add .`

6. `git commit -m "<commit message>"`

7. `$ ./bin/deploy [--user]`