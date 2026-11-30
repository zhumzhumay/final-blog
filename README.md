<div align="center">

# Final Blog

*A social-style blog for posts, comments, likes, and profiles.*

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Django REST Framework](https://img.shields.io/badge/Django%20REST%20Framework-ff1709?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
![License: not specified](https://img.shields.io/badge/License-not%20specified-lightgrey?style=for-the-badge)
[![Last commit](https://img.shields.io/github/last-commit/zhumzhumay/final-blog?style=for-the-badge)](https://github.com/zhumzhumay/final-blog/commits/main)

</div>

Diploma project. The site continues an earlier news blog, [newspaper](https://github.com/zhumzhumay/newspaper). Interface copy is in Russian.

## 📖 About

Final Blog is a Django site built as a small social blog. Registered readers publish posts with images, comment on them, and leave likes. Anyone can browse the home feed, open a profile, search and sort posts, and look up a Russian Wikipedia article from the site.

It was written to cover a personal cabinet, CRUD, registration and authentication, a relational database, search, sorting, a third-party API, and client geolocation. A REST API, OpenAPI docs, and a Jazzmin admin sit next to the HTML pages.

## ✨ Features

- Registration and session sign-in with a custom user model (username, name, email, avatar, bio, reader or superuser role).
- Home feed of posts, loaded from the posts API, with search by title, text, username, or first name and sort by newest or oldest.
- Create a post with a title, text, and image. Open a single post page.
- Comments on a profile and on a single post.
- Like and unlike a post. Votes are stored per user and post.
- Public profile pages that list that user's posts, plus edit and delete for the signed-in user's own profile.
- Russian Wikipedia lookup at `/wiki/`, using `wikipedia-api`.
- Country and city on the signed-in user's profile, read from a local MaxMind GeoLite2 City database.
- Sidebar advertisement taken from the active `Advertising` record (image, title, link, company).
- Django admin (Jazzmin) for users, posts, comments, and ads.
- REST API for users, posts, and likes, plus JWT obtain and refresh, Swagger UI, and ReDoc.

## 🛠 Tech Stack

| Area | Choice |
| --- | --- |
| Language | Python |
| Web | Django 4.1 |
| API | Django REST Framework, SimpleJWT, drf-spectacular, django-rest-swagger |
| Database | SQLite (`db.sqlite3`) |
| Admin | django-jazzmin |
| Forms and filters | django-crispy-forms, django-filter |
| Images | Pillow |
| Geolocation | geoip2 (MaxMind GeoLite2 City) |
| External API | wikipedia-api (Russian Wikipedia) |
| Frontend | Django templates, Bootstrap CSS, jQuery, Font Awesome |
| Declared dependency | django-bootstrap5 (listed in `requirements.txt`) |

## 📁 Project Structure

```
final-blog/
├── manage.py              # Django command-line entry point
├── requirements.txt       # Python dependencies
├── diplom.txt             # Diploma checklist and working notes
├── core/
│   ├── settings.py        # SQLite, DRF, JWT, Jazzmin, GeoIP path
│   ├── urls.py            # Admin, blog routes, Swagger, ReDoc
│   ├── asgi.py
│   └── wsgi.py
├── blog/
│   ├── models.py          # User, Post, Comment, LikeDislike, Advertising, PostSort
│   ├── views.py           # HTML pages and API viewsets
│   ├── urls.py            # Site and API routes
│   ├── serializers.py     # User, post, comment, like, and token serializers
│   ├── forms.py           # Post, auth, search, comment, wiki, and sort forms
│   ├── admin.py           # Admin registration
│   ├── managers.py        # Custom user manager
│   ├── migrations/        # Schema history
│   ├── templates/         # Feed, profile, post, wiki, and auth pages
│   └── static/            # Bootstrap, site CSS/JS, and Sass sources
├── static/                # Collected static files (admin, Jazzmin, DRF, Swagger)
└── media/                 # Uploaded avatars, post images, and ads
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or newer (required by Django 4.1) and pip
- A MaxMind GeoLite2 City database if you open your own profile (see below)

### Installation

```bash
git clone https://github.com/zhumzhumay/final-blog.git
cd final-blog
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
```

`migrate` creates the SQLite database. Settings live in `core/settings.py`.

**GeoIP.** Profile geolocation opens `geoip/GeoLite2-City.mmdb`. That folder is gitignored. Download a GeoLite2 City database from MaxMind and place the `.mmdb` file at that path. The profile view currently looks up the fixed address `5.34.91.6` inside `blog/views.py` (`profile`).

**Home page ad.** `/` loads exactly one `Advertising` row with `is_active=True`. Create that row in the admin before opening the home page, or the view raises `DoesNotExist` (or `MultipleObjectsReturned` if more than one row is active).

### Run

```bash
python manage.py runserver
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). Page scripts call that host by absolute URL, so use this address while developing.

## 💡 Usage

| Page | URL |
| --- | --- |
| Home feed | http://127.0.0.1:8000/ |
| Sign in | http://127.0.0.1:8000/signin/ |
| Register | http://127.0.0.1:8000/register/ |
| New post (signed in) | http://127.0.0.1:8000/post/new/ |
| Profile | http://127.0.0.1:8000/`<username>`/profile/ |
| Edit profile | http://127.0.0.1:8000/`<user id>`/update/ |
| Delete profile | http://127.0.0.1:8000/`<user id>`/delete/ |
| Single post | http://127.0.0.1:8000/single_post/`<id>`/`<title>` |
| Wikipedia search | http://127.0.0.1:8000/wiki/ |
| Admin | http://127.0.0.1:8000/admin/ |
| Swagger UI | http://127.0.0.1:8000/api/schema/swagger-ui/ |
| ReDoc | http://127.0.0.1:8000/api/schema/redoc/ |

Register, sign in, then add a post. The feed supports the search box and the date sort (`-date_post` for newest, `date_post` for oldest). On a profile or a single post, submit the comment form to leave a comment. The like control posts to `/api/like/`.

List posts from the API:

```bash
curl "http://127.0.0.1:8000/api/post/?search=&ordering=-date_post"
```

Other API routes: `/api/user/`, `/api/like/`, `/<user id>/getuserpost/`, `/<post id>/getpostcomment/`, `/getlike/<post id>/<user id>`, `/token/`, and `/token/refresh/`.

Obtain a token (SimpleJWT sliding token):

```bash
curl -X POST http://127.0.0.1:8000/token/ \
  -H "Content-Type: application/json" \
  -d '{"username": "yourname", "password": "yourpassword"}'
```

## 🤝 Contributing

1. Fork the repository.
2. Create a branch for your change.
3. Commit with a clear message.
4. Open a pull request.

Issues are welcome.

## 📄 License

No license has been chosen yet, so all rights are reserved by default. A `LICENSE` file may be added later.

## 👤 Author

**Aiman Zhumabayeva** — [github.com/zhumzhumay](https://github.com/zhumzhumay)
