# Accounts & Login

All accounts use **email and password** — there is no social/third-party sign-in.

---

## Creating an account

1. Go to **`/login`** and switch to the **Create account** tab.
2. Fill in:
   - **Full name** — at least 2 characters
   - **Email** — must be a valid address
   - **Password** — at least 8 characters (a strength meter rewards mixed case,
     digits, and symbols)
   - **Confirm password** — must match
3. Tick the **terms agreement** checkbox — required to continue.
4. Submit. On success you are taken straight to the **homepage**, already signed in.

![Create account tab on /login with password strength meter](images/03-creating-account-and-logging-in/01-create-account-tab.png)

Errors (duplicate email, mismatched passwords, etc.) are shown inline on the form.

![Create account form inline validation errors](images/03-creating-account-and-logging-in/02-create-account-errors.png)

---

## Logging in

1. Go to **`/login`** (the **Sign in** tab is the default).
2. Enter your **email** and **password**.
3. Optionally leave **Remember me** checked to stay signed in across browser sessions.
4. Submit to continue to the **homepage**.

![Sign in tab on /login](images/03-creating-account-and-logging-in/03-sign-in-tab.png)

If you are already signed in, visiting `/login` redirects you to the homepage automatically.

---

## Signing out

Use the **Sign out** button available on the **homepage** or **dashboard**.

![Sign out button on the Member Dashboard](images/03-creating-account-and-logging-in/04-sign-out-dashboard.png)

---

## Notes

- Passwords are stored hashed (never in plain text) via better-auth.
- Moderator and system flags are set internally and cannot be requested at signup.
- Forgot-password recovery is not currently available; contact support if you
  are locked out.