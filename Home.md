## Requirements

### User Stories

As a webpage owner, I want to be able to edit my web page's contents using a simple markup language so that I can save time.

As a webpage owner, I want my web page's content to be displayed in HTML so it looks nice and is cross-platform.

As a webpage owner, I don't want reads to be authenticated as they are not confidential at all.

As a webpage owner, I only want [superusers on my PyAcct co-service](https://github.com/mwhicks-dev/pyacct) to be able to make updates, edits, or deletes.

As a webpage owner, I want my Markdown selections to have simple, identifiable usernames, ideally ones that I specify, in order to make navigation easier.

As a webpage user, I don't really want to be aware that this is going on in the background at all.

### Use Cases

Use Case 1: A new MD text is submitted

1. A superuser submits a valid tag and an input area of valid non-empty MD text (multiline OK) authenticated with their PyAcct token.
1. Server verifies the PyAcct token (is a superuser), tag, and text. 
1. A simple mapping from tag to text is created. 
1. MD text is converted to HTML and stored.
1. 200/OK and the tag is returned.

Error flow 1.1: User is not superuser

1. An unauthenticated user submits a valid tag and an input area of valid non-empty text (multiline OK) authenticated with their PyAcct token.
1. Server fails to validate token.
1. 401/Unauthorized returns.

Error flow 1.2: Tag is not unique

1. A superuser submits a valid tag and an input area of valid non-empty text (multiline OK) authenticated with their PyAcct token.
1. Server verifies token, but fails to validate tag due to collision.
1. 409/Conflict returned.

Error flow 1.3: Text is empty or null

1. A superuser submits a valid tag and an input area of empty or null text authenticated with their PyAcct token.
1. Server validates token and tag.
1. Server fails to validate text.
1. 400/Bad Request returned (due to text area).

Use Case 2: Read of MD text.

1. A user (no need for a token) submits a valid tag in exchange for stored MD text.
1. Server validates tag.
1. HTML text is converted to MD in-memory.
1. 200/OK returned with MD text.

Error flow 2.1: Invalid tag

1. A user submits an invalid tag.
1. Server fails to validate tag.
1. 404/Not Found returned.

Use Case 3: Read of HTML text.

1. A user (no need for a token) submits a valid tag in exchange for stored HTML text.
1. Server validates tag.
1. 200/OK returned with unedited HTML text.

Error flow 3.1: Invalid tag

1. A user submits an invalid tag.
1. Server fails to validate tag.
1. 404/Not Found returned.

Use Case 4: Update of stored text.

1. A superuser submits a valid (registered) tag and an input area of valid non-empty MD text (multiline OK) authenticated by their PyAcct token.
1. Server validates token, tag, and text in-order.
1. MD text is converted to HTML and stored.
1. 200/OK and the tag is returned.

Error flow 4.1: Account unauthenticated

1. An unauthenticated/non-privileged user submits a valid (registered) tag and an input area of valid non-empty MD text (multiline OK).
1. Server fails to validate token.
1. 401/Unauthorized returned.

Error flow 4.2: Invalid tag

1. A superuser submits a invalid (unregistered) tag and an input area of valid non-empty MD text (multiline OK) authenticated by their PyAcct token.
1. Server validates account successfully.
1. Server fails to validate tag.
1. 404/Not Found returned.

Error flow 4.3: Text is empty or null

1. A superuser submits a valid (registered) tag and an input area of empty or null text authenticated with their PyAcct token.
1. Server validates token and tag.
1. Server fails to validate text.
1. 400/Bad Request returned (due to text area).

Use Case 5: Delete text

1. A superuser submits a valid (registered) tag authenticated by their PyAcct token.
1. Server validates token and tag.
1. Server deletes tag-value pairing.
1. 200/OK returned.

Error flow 5.1: Account unauthenticated

1. An unauthenticated/non-privileged user submits a valid (registered) tag.
1. Server fails to validate token.
1. 401/Unauthorized returned.

Error flow 4.2: Invalid tag

1. A superuser submits a invalid (unregistered) tag authenticated by their PyAcct token.
1. Server validates account successfully.
1. Server fails to validate tag.
1. 404/Not Found returned.

## Design

### UML

![latest dev uml](https://github.com/mwhicks-dev/webedit/blob/dev/docs/uml.png?raw=true)

### REST

|Method|Path|Authorization|Input|Output|
|---|---|---|---|---|
|POST|/webmd/{tag}|PyAcct token|TextDto|None|
|GET|/webmd/{tag}/md|None|None|TextDto|
|GET|/webmd/{tag}/html|None|None|TextDto|
|PUT|/webmd/{tag}|PyAcct token|TextDto|None|
|DELETE|/webmd/{tag}|PyAcct token|None|None|