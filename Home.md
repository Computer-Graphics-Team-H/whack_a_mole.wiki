# Pull Request
![](https://k.kakaocdn.net/dn/bmLHdw/btqSAT8P41o/N4JI0Yw6DhX5vZQGhukBUk/img.png)

1. Fork another person/team repository
2. Clone forked repo to local storage
``` 
$ git clone https://github.com/본인레포주소.git
```
3. Create branch
4. Add, commit, push after modification 
- if not only me but also another contributor (team member) modified the source, bring the code to fetch to resolve the conflict
5. Create Pull Request
6. Merge Pull Request
7. Synchronize and delete branches after Merge

<br>

# Commit Message Convention
### 1. Commit Message Structure
By default, commit messages consist of subject/body/footer as follows
```
type : subject
body
footer
```

### 2. Commit Type
- feat: Add new function
- fix: Fix a bug
- docs : Fix a documentation
- test : Add test code, refactoring code


### 3. Subject
- The title does not exceed 50 characters and begins with a capital letter and does not end with a period
- Write in commands without using the past tense

### 4. Body
- This is an option, so don't have to write it on every commit
- Write it when you need additional explanation or explain the reason for the commit
- Write a space to distinguish it from the title without exceeding 72 characters

### 5. footer
- This is an option, so don't have to write it on every commit
- Use to write 'issue tracker id'