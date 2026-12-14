# Create and Activate Virtual Environment

```
python -m venv venv

.venv/Scripts/activate
```

# Install dependecies

```
pip install -r requirements.txt
```

# Set the token signing key

Login tokens are signed with `SECRET_KEY`. Set it before starting the app, for example `export SECRET_KEY=$(python -c "import secrets; print(secrets.token_hex(32))")`. Without it, a random key is used and everyone has to sign in again after a restart.

# Run the app

You can run the app using either `unicorn` or `fastapi`. The `fastapi` option genenrates api documentation as well.

```
uvicorn books:app --reload
```

```
fastapi run books.py --reload
fastapi dev books.py --reload
```
