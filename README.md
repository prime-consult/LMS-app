# Library Management System — prime-consult

Kivy Android app with login, book browsing, favorites, and ratings against a Django LMS backend.

**Owner:** [prime-consult](https://github.com/prime-consult)

As the user of this app, sign in using email and password, see books with authors and ratings, add/remove favorites, and keep your session across launches.


> Includes .kv file

- Login page


![alt text](https://github.com/prime-consult/LMS-app/blob/main/image/Screenshot_5.png?raw=true)


- Signup page


![alt text](https://github.com/prime-consult/LMS-app/blob/main/image/Screenshot_1.png?raw=true)


- Book List page with author, description, price, rating and favorite (add/remove)


![alt text](https://github.com/prime-consult/LMS-app/blob/main/image/Screenshot_2.png?raw=true)


- Book favorite page


![alt text](https://github.com/prime-consult/LMS-app/blob/main/image/Screenshot_3.png?raw=true) 


- Profile page


![alt text](https://github.com/prime-consult/LMS-app/blob/main/image/Screenshot_4.png?raw=true) 


- Background image
- Action bar
- Search bar
- Dark theme
- Session restore (stay logged in)
- Rate books (5★) via `/api/review/`

#### 

# Install

- clone

```bash
git clone https://github.com/prime-consult/LMS-app
```

- requiremets

```bash
pip install -r requirements.txt
```

- run

```bash
python3 main.py
```
