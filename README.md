# BLIS client questionnaire

A single self-contained page (`index.html`) that clients fill in before the first meeting. No build step, no external libraries.

## Connect Formspree

1. Create a form at formspree.io and copy its endpoint, for example `https://formspree.io/f/abcdwxyz`.
2. Open `index.html`, find the `CONFIG` object at the top of the script, and paste the endpoint into `formspreeEndpoint`.
3. Optional: fill `contactLine` to show a contact line under the brief.
4. Commit the change. GitHub Pages republishes within a minute or two.

Each submission arrives with the client's name, email, phone, the full brief as plain text (`brief`) and every answer as JSON (`answers_json`). Reference photos are not sent: Formspree's free plan does not take files. Links and notes about each reference are sent, and the photos stay in the client's PDF copy.

While `formspreeEndpoint` is empty, Submit only logs the answers to the browser console and asks the client to use Copy or Download PDF instead.

## How it behaves

- One question per screen, about 10 minutes in total.
- Answers save in the browser (localStorage), so a client can close the page and continue later on the same device.
- The last screen turns the answers into a one-page brief with Copy, Download PDF (A4 print) and Send buttons.
- If you change the questions, change `storageKey` in `CONFIG` so old saved answers do not clash.
