# Glasgow Stake Calendar 2027

An interactive calendar of Glasgow Stake youth and stake-wide dates for 2027, published with GitHub Pages.

The published `index.html` is password protected with [StatiCrypt](https://github.com/robinmoisson/staticrypt), so the calendar content in this repo is encrypted.

## Updating the calendar

The readable page lives in `src/calendar.html`. That folder is in `.gitignore`, so the unencrypted version is never pushed.

1. Edit `src/calendar.html`.
2. Re-encrypt it into `index.html` (run from this folder; you'll be asked for the password):

   ```bash
   npx staticrypt src/calendar.html -d . --short --remember 30 \
     --template templates/login.html \
     --template-title "Glasgow Stake Calendar 2027" \
     --template-instructions "Enter the password to view the Glasgow Stake calendar." \
     --template-button "Open calendar" \
     --template-error "That password isn't right. Please try again." \
     --template-remember "Remember me on this device for 30 days"
   mv calendar.html index.html
   ```

3. Commit and push `index.html`.

The password page is styled by `templates/login.html`, which uses the same colours, font and light/dark setting as the calendar.

Keep `.staticrypt.json` committed: it holds the salt, so "Remember me" keeps working after updates.
To change the password, run step 2 with the new password and share it with the leaders.
