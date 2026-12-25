# StudentHub — Full Django project (Tasks 12–15)

This is a complete StudentHub student portal, not just a code patch or screenshots. It includes:
- Signup with username, email, password, confirm password + password mismatch validation
- Login, invalid-credentials error, logout, Home redirect after login
- Login-protected Add Course form saving to database
- My Courses Bootstrap table, empty state, search and View Details page
- Django admin registration for Course
- Responsive Bootstrap layout with dark navy navbar and blue buttons
- Render deployment files: requirements.txt, build.sh, Procfile, WhiteNoise static handling

## Deploy using your phone
You need a GitHub account and a Render account. You can do the setup in your phone browser.

1. Extract this ZIP if your phone offers an archive extractor.
2. Upload the project files to a new GitHub repository. On GitHub mobile, create a repository, then use **Add file → Upload files**. If uploading a ZIP itself, you will need to extract it first; Render expects the project files, not a ZIP archive.
3. Open https://render.com and sign in with GitHub.
4. Choose **New + → Web Service**, connect the repository.
5. Set:
   - Runtime: Python
   - Build Command: `bash build.sh`
   - Start Command: `gunicorn myproject.wsgi:application`
6. Add environment variable:
   - `SECRET_KEY` = a long random secret value
   - `DEBUG` = `False`
7. Deploy. Render will give you a public `https://your-app-name.onrender.com` address. Open that address on your phone.
8. To use Django admin, create an admin user from Render Shell with: `python manage.py createsuperuser`

## Important
- I cannot create or publish a live URL without access/authorization to your hosting account. This ZIP is deploy-ready; the public URL is created by your Render account after deployment.
- Render free web services may sleep when inactive, and the first visit can take a little time to wake up.
- For a persistent production database, connect a PostgreSQL database on Render and set its `DATABASE_URL` environment variable. SQLite is included as a simple fallback, but some hosting environments may reset local files.
- Do not share your password or secret key in chat.
