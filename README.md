# Dashboard Backend Server

Small Spring Boot backend for payment dashboard and OTP via Twilio.

**Quick start**

Prerequisites: Java 11+, Maven, and a configured MySQL (or update datasource URL).

1. Set required environment variables (recommended):

```bash
export DB_PASSWORD=your_db_password
export MAIL_PASSWORD=your_mail_password
export TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxx
export TWILIO_AUTH_TOKEN=your_twilio_auth_token
export TWILIO_PHONE_NUMBER=+1234567890
```

On Windows PowerShell use `setx` or `set` for the current session.

Alternatively create `application-local.properties` with the same properties and keep it out of git.

**Build & run**

```bash
mvn clean package
java -jar target/*.jar
```

**Security checks performed**

- Removed hard-coded secrets from `src/main/resources/application.properties`.
- Replaced sensitive values with environment variable placeholders.
- Added `.gitignore` to exclude `target/`, `application-local.properties`, and `.env`.

If you've already committed sensitive values and pushed them to a remote, remove them from history using one of these tools:

- `git rm --cached -r target && git commit -m "remove build output" && git push`
- Use `git filter-repo` or the BFG Repo-Cleaner to purge secrets from history:

```bash
# Example (requires git-filter-repo installed):
git filter-repo --path target/ --invert-paths
```

After cleaning history, rotate the exposed credentials (Twilio keys, DB passwords, mail passwords).

**Next recommended steps before pushing**

- Verify no other secrets are present: `git grep -n "AC[0-9a-f]\{24\}\|authToken\|password"`
- Add CI checks or a pre-commit hook to scan for secrets (e.g., `git-secrets`, `detect-secrets`).

If you want, I can also:
- Run a full code-style check or tests.
- Create a sample `application-local.properties` template file (ignored).
