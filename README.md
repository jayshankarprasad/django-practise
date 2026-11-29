# django-practise

Django practice repo with three separate Django projects, each with its own `manage.py` and `db.sqlite3`:

| Folder | What it is |
|--------|------------|
| `blog/` | Main project: a blog with posts, tags, search, pagination, comments and user accounts (apps `posts`, `accounts`) |
| `Todos/` | Todo app (`todo`): list, add, update, delete, detail, about and redirect views |
| `relationships/` | Model relationships (`relations`: Husband/Wife one-to-one) and file uploads (`fileuploads`: `UserData` with an image) |

The rest of this README covers the `blog/` project unless stated otherwise.

```
django-practise/
├── django_env/          # virtual environment (do not commit)
├── Todos/               # todo practice project (manage.py, todo app)
├── relationships/       # relationships + file upload practice project
├── blog/
│   ├── manage.py        # run all Django commands from this folder
│   ├── requirement.txt  # Django, Pillow, ...
│   ├── db.sqlite3
│   ├── media/           # uploaded post images (media/post/)
│   ├── templates/       # shared templates (base.html, 404.html)
│   ├── blog/            # project package (settings.py, urls.py, ...)
│   ├── posts/           # app: posts, tags, comments, search, pagination
│   └── accounts/        # app: register, login, logout
└── README.md
```

## Features

- Post list with pagination (4 per page) and post detail page
- Tags (`/tags/<id>/`) and search (`/search/?query=...`)
- Comments on posts (login required)
- Register / login / logout using Django's auth
- Image upload for posts (needs Pillow) and admin at `/admin/`
- All pages extend `templates/base.html` (Bootstrap 5)
- Custom `404.html` page (shown when `DEBUG = False`)

## URLs

| URL | Purpose |
|-----|---------|
| `/` | Home, latest posts (`?page=2` for more) |
| `/<id>/` | Post detail and comments |
| `/search/?query=django` | Search posts |
| `/tags/<id>/` | Posts for a tag |
| `/accounts/register/` | Create an account |
| `/accounts/login/` | Log in |
| `/accounts/logout/` | Log out (POST only, via the navbar button) |
| `/admin/` | Admin site (create posts and tags here) |

## Models

- `Post`: `post_title`, `post_content`, `published_date`, `tags` (many-to-many), `post_image`
- `Tag`: `name`
- `Comment`: `comment`, `post`, `user`

> **Important:** run `python manage.py ...` from the project folder that holds `manage.py` (`blog/`, `Todos/` or `relationships/`), not from the repo root or the inner settings package (e.g. `blog/blog/`). All three projects share the one `django_env` venv.

---

## 1. First-time setup

### Create and activate a virtual environment

```powershell
# from the repo root (PowerShell)
python -m venv django_env          # or: uv venv django_env
.\django_env\Scripts\Activate.ps1
```

```bash
# Git Bash
source django_env/Scripts/activate
```

```bash
deactivate                          # leave the venv
```

### Install dependencies

```bash
pip install -r blog/requirement.txt   # or: uv pip install -r blog/requirement.txt
pip install django pillow             # if starting fresh
pip freeze > blog/requirement.txt     # save installed packages
```

If `django_env` was created with `uv`, it has no `pip`. Install with uv instead, from the repo root:

```bash
uv pip install --python django_env/Scripts/python.exe -r blog/requirement.txt
uv pip install --python django_env/Scripts/python.exe <package>     # add a package
uv pip freeze --python django_env/Scripts/python.exe > blog/requirement.txt
```

### Troubleshooting

| Error | Cause / fix |
|-------|-------------|
| `Couldn't import Django...` | Django is not installed in the active Python. Activate `django_env` and run `pip install django`, or `deactivate` to use the global Python. |
| `can't open file '...manage.py'` | Wrong folder. `cd blog` (and make sure you are not in `blog/blog`). |
| `fields.E210 Cannot use ImageField because Pillow is not installed` | Install Pillow: `pip install pillow` (it is in `requirement.txt`). |
| `no such table: posts_post` | Migrations not applied. Run `python manage.py migrate`. |
| `NoReverseMatch: Reverse for 'home' not found` | The home route in `posts/urls.py` must be named: `path('', views.HomeView.as_view(), name='home')`. |
| `/<id>/` returns 404 | That post id does not exist. Check the ids in `/admin/`. |
| `No module named pip` in `django_env` | The venv was made by `uv`. Use `uv pip install --python ...` (see above). |
| Post images show as broken | Uploaded files are served from `/media/` (`MEDIA_ROOT = blog/media`). The default image `post/1.png` must exist in `media/post/`. |

---

## 2. Django commands

Run all of these from `blog/` with the venv active.

### Project and app

```bash
django-admin startproject <name>        # new project
django-admin startproject <name> .      # new project in current folder
python manage.py startapp <app>         # new app (e.g. posts); add it to INSTALLED_APPS in settings.py
```

### Database

```bash
python manage.py makemigrations         # create migrations from model changes
python manage.py makemigrations <app>   # for one app
python manage.py migrate                # apply migrations
python manage.py showmigrations         # list migrations and status
python manage.py sqlmigrate <app> 0001  # show SQL for a migration
python manage.py migrate <app> zero     # roll an app back fully
python manage.py dbshell                # open the DB shell
```

### Run and inspect

```bash
python manage.py runserver              # http://127.0.0.1:8000/
python manage.py runserver 8080         # custom port
python manage.py shell                  # interactive shell with Django loaded
python manage.py check                  # check the project for problems
python manage.py test                   # run tests
python manage.py collectstatic          # gather static files (deployment)
```

### Users and admin

```bash
python manage.py createsuperuser        # create admin user (admin at /admin/)
python manage.py changepassword <user>
```

### Dummy data

Posts and tags are added in the admin at `/admin/` (create a superuser first). Post ids are not reset when posts are deleted, so open a post by an id that exists (see the admin list), e.g. `/21/`.

To add temporary test posts, tag their titles with a `[Dummy]` prefix so they are easy to remove:

```bash
python manage.py shell -c "from posts.models import Post, Tag; Post.objects.filter(post_title__startswith='[Dummy]').delete(); Tag.objects.filter(post__isnull=True).delete()"
```

Uploaded post images are stored in `blog/media/post/`; a post without an image uses the default `post/1.png`.

### Typical workflow after editing models

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

---

## 3. Git and GitHub commands

Remote: `https://github.com/jayshankarprasad/django-practise.git`

### Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git init                                # start a repo (already done here)
git clone <url>                         # copy a remote repo
git remote add origin <url>             # link a remote
git remote -v                           # show remotes
```

### Daily workflow

```bash
git status                              # what changed
git add <file>                          # stage a file
git add .                               # stage everything
git commit -m "message"                 # commit
git push origin main                    # push to GitHub
git pull origin main                    # fetch + merge from GitHub
git fetch                               # fetch without merging
```

### Inspect

```bash
git log --oneline                       # short history
git diff                                # unstaged changes
git diff --staged                       # staged changes
git show <commit>                       # one commit's changes
```

### Branches

```bash
git branch                              # list branches
git branch <name>                       # create
git checkout <name>                     # switch (or: git switch <name>)
git checkout -b <name>                  # create and switch
git merge <name>                        # merge into current branch
git branch -d <name>                    # delete merged branch
git push -u origin <name>               # push a new branch
```

### Undo

```bash
git restore <file>                      # discard unstaged changes to a file
git restore --staged <file>             # unstage
git commit --amend                      # edit the last commit message
git revert <commit>                     # new commit that undoes a commit
git stash / git stash pop               # shelve and restore changes
```

### Pull requests (GitHub CLI)

```bash
gh auth login
gh pr create --fill
gh pr list
gh pr merge
```

### Suggested `.gitignore`

```
django_env/
__pycache__/
*.pyc
db.sqlite3
media/
.env
```

---

## 4. Quick start (copy/paste)

```powershell
git clone https://github.com/jayshankarprasad/django-practise.git
cd django-practise
python -m venv django_env
.\django_env\Scripts\Activate.ps1
pip install -r blog\requirement.txt
cd blog
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
