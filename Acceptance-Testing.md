# Acceptance Tests (per User Story)
```
NOTE: Automated tests are run via Travis CI and the Jest framework. To run tests, use the `npm test` command.
```

## Account Registration
- Navigate to https://localhost:3000/
- Click the `Sign in with Google` button on the welcome page
- Once redirected to Google proceed with one of the following actions
    - If authenticated, choose an account to sign in with out of the list given
    - If not authenticated, enter your Google credentials and choose an account
- Once redirected back to the MemeMail site `/inbox`
    - If there are no errors you should be logged in an an account created for you

## Account Login
- See `Account Registration`
- If no errors, the account already registered is used and a session is created

## Receive Emails
- Navigate to `/inbox` once Signed in (see `Account Login`)
- A list of emails should appear for viewing
    - Unread emails are bold and have a lighter background
    - Read emails are darker and are not bold
    - Emails with attachments should have an icon on the right side showing a paperclip
- Click on one of the emails in the list
- You should be redirected to a page detailing and rendering the email output

## Search Emails
- Navigate to `/inbox` once Signed in (see `Account Login`)
- Type a search query in the `Search Emails` box in the navigation bar
    - Example Queries (excluding quotation marks)
        - "from: hunter"
        - "some text"
- Press Enter
- The page will refresh and the list of emails will either
    - show you a message with no mail
    - show you a subset of emails matching the entered query

## Send Emails
- Navigate to `/inbox` once Signed in (see `Account Login`)
- Click on the `New Email` button on the sidebar
- On the `/compose` page you should have been redirected to you
    - Enter an email into the `TO` field
    - Optionally enter in other fields
- Click the `Submit` button at the bottom of the page
- If no errors, you should be redirected back to the inbox page after a success confirm message

## Download Attachments
- Navigate to `/inbox` once Signed in (see `Account Login`)
- A list of emails should appear for viewing
    - Emails with attachments should have an icon on the right side showing a paperclip
- Click on an email with an attachment 
- You should be redirected to a page detailing and rendering the email output
- Click on one of the attachments to begin the download
- A file Save dialog should appear for download of the attachment

## Forward Emails and Reply to Emails
- Navigate to `/inbox` once Signed in (see `Account Login`)
- A list of emails should appear for viewing
    - Unread emails are bold and have a lighter background
    - Read emails are darker and are not bold
    - Emails with attachments should have an icon on the right side showing a paperclip
- Click on any email
- You should be redirected to a page detailing and rendering the email output
- Choose either of the following actions
    - Reply
    - Reply All
    - Forward
- Each option should redirect you to the `/compose` page and email information should be automatically filled in
- When done editing, click the `Submit` button at the bottom of the page
- If no errors, you should be redirected back to the inbox page after a success confirm message