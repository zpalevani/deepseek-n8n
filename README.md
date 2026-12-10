# Website FAQ Support with n8n and DeepSeek

Give website visitors instant answers to common questions in English and Persian. For example, a shopper can ask when an order will arrive in their own words and get the store’s approved shipping estimate.

## Business solution and value

Support teams spend time answering recurring questions about delivery, tracking, and returns. This workflow lets customers get those answers on the website while the support team maintains the FAQ in Google Sheets. DeepSeek identifies the closest relevant FAQ and n8n returns the approved answer from the sheet. If there is no clear match, the workflow suggests rephrasing or contacting support.

| Business value | How to measure it |
| --- | --- |
| Faster answers for visitors | Compare median time to answer for common website questions. |
| Fewer repetitive requests for the team | Compare FAQ-related tickets per 1,000 visits before and after the pilot. |
| Consistent answers across languages | Review a sample of matched replies against the approved English and Persian FAQ entries. |
| Easier policy updates | Measure how long it takes to update a website answer. Sheet edits are picked up the next time the workflow reads it. |

Start with the questions your team answers most often. Review missed and incorrect matches during the pilot to see which questions or answers need editing.

## How it works

1. The website sends a question to an n8n **Webhook**.
2. n8n validates the question and reads the **FAQ** tab in Google Sheets.
3. DeepSeek receives the question and FAQ topics and selects a matching row. n8n retrieves the approved answer for the requested language.
4. The webhook returns a JSON response that the website can display. The workflow handles invalid input, no matching FAQ, and unavailable services.

## What you need

- Access to an n8n Cloud or self-hosted workspace.
- A Google account that can access the FAQ spreadsheet.
- n8n **Gateway credits** with an available DeepSeek model, or a DeepSeek API key with API access.
- Access to your website’s code when you’re ready to add the chat form.

## Set up and test the workflow

### 1. Prepare the Google Sheet

1. Download [website-faq-sample.csv](website-faq-sample.csv) using GitHub’s **Download raw file** control.
2. In Google Sheets, create a blank spreadsheet. Click the title at the top left and name it **Website Support FAQ**. You can use any spreadsheet title.
3. Go to **File → Import → Upload**, choose the CSV, and select **Insert new sheet(s)** as the import location. Select **Comma** as the separator and click **Import data**. [Google Sheets import guide](https://support.google.com/docs/answer/12236443)
4. Double-click the imported tab at the bottom and rename it **`FAQ`**. This tab name must match the n8n **Sheet** field exactly. Check that row 1 contains these four headers and that the sample questions start in row 2.

   | Column | What to enter |
   | --- | --- |
   | `question_en` | A representative English customer question |
   | `answer_en` | The approved English reply |
   | `question_fa` | A representative Persian customer question |
   | `answer_fa` | The approved Persian reply |

5. Keep the sample rows for the first test. Before launch, replace them with your approved FAQs. Each row needs an answer in the requested language to be eligible for matching.

### 2. Import into n8n

1. Download [website-faq-deepseek.n8n.json](website-faq-deepseek.n8n.json) using **Download raw file**.
2. Open your workspace and create a new workflow. If you use n8n Cloud, [sign in to n8n Cloud](https://app.n8n.cloud/login) or [create an n8n Cloud account](https://app.n8n.cloud/register).
3. In the editor, choose **⋯ → Import from File**, then select the JSON. On n8n Cloud, the workflow saves automatically as a draft. [n8n import guide](https://docs.n8n.io/workflows/export-import/)

### 3. Connect Google Sheets and DeepSeek

#### A. Connect Google Sheets

1. On the n8n canvas, double-click **Read FAQ From Google Sheets**. Open **Parameters**.
2. At the top, open the **Credential** dropdown. If it shows your **Google Sheets account**, select it. To connect a new account in n8n Cloud, choose **Create new credential → Sign in with Google**. Sign in with the Google account that can open the FAQ spreadsheet and save the credential if prompted. Self-hosted n8n uses custom Google OAuth2. [n8n Google OAuth guide](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/)
3. Set the fields below.

   | Field | What to select |
   | --- | --- |
   | **Resource** | **Sheet Within Document** |
   | **Operation** | **Get Row(s)** |
   | **Document** | Change the selector to **By URL**. Open your **Website Support FAQ** spreadsheet in Google Sheets and paste its full browser URL into the field. |
   | **Sheet** | Choose **By Name** and enter exactly `FAQ`. This is the tab name at the bottom of the spreadsheet. |
   | **Filters** | Leave empty so the workflow reads all FAQ rows. |

4. Click outside the last field, close the node panel, and wait a few seconds for n8n Cloud to autosave the draft. Reopen the node to check that **Document** shows the spreadsheet URL and **Sheet** still says `FAQ`. [n8n saving and publishing guide](https://docs.n8n.io/workflows/publish/)
5. Continue to DeepSeek. **No input data** and **No output data** are expected before the first webhook test.

#### B. Connect DeepSeek

On the canvas, double-click **DeepSeek Chat Model**, the small node below **Find Matching FAQ**. Start with the **Credential** field at the top of **Parameters**.

**If Credential shows a Gateway credits balance**

1. Open the **Model** dropdown below **Credential**. The imported model ID `deepseek-flash` can show a red outline with this credential.
2. Choose a DeepSeek Flash model directly from the dropdown. The live test in this guide used **`deepseek-v4-flash-0731`**. Check that the red outline clears. Model availability can vary by workspace. [n8n Gateway credits guide](https://docs.n8n.io/build/understand-workflows/use-gateway-credits.md)
3. If the dropdown offers no suitable model, follow the API key setup below.

**If you’re using your own DeepSeek API key**

1. In the **Credential** dropdown, choose **Use my own credential**. Select an existing DeepSeek credential or choose **Create new credential**.
2. If you need a key, open the DeepSeek API platform, choose **Create new secret key**, name it `n8n Website FAQ`, and copy it when it appears. [DeepSeek API keys](https://platform.deepseek.com/api_keys)
3. In n8n, paste the key into the credential’s **API Key** field and click **Save**. Open **Model** and select `deepseek-flash`. [n8n DeepSeek credential guide](https://docs.n8n.io/integrations/builtin/credentials/deepseek/)
4. If you see **402 Insufficient Balance** during the test, check the balance on your DeepSeek API account. [DeepSeek error codes](https://api-docs.deepseek.com/quick_start/error_codes/)

Keep **Response Format** set to **JSON**. The imported **Find Matching FAQ** prompt already asks for JSON, so the yellow notice needs no action. Close the node and allow the draft to autosave.

### 4. Send a test question

You can run this test on the draft before publishing or connecting a website.

1. Open **Website Webhook** and select **Test URL**. Copy the entire URL shown in n8n. It contains `/webhook-test/`.
2. Open PowerShell and set the URL variable. Replace the placeholder with the link you just copied.

   ```powershell
   $url = 'PASTE_YOUR_N8N_TEST_URL_HERE'
   ```

3. Return to the n8n canvas and click **Execute** or **Execute workflow**. Wait for n8n to show that it’s waiting for the trigger. Use the canvas button for a full workflow run. [n8n webhook testing guide](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/workflow-development/)
4. Switch back to the same PowerShell window and run this command promptly.

   ```powershell
   Invoke-RestMethod -Method Post -Uri $url -ContentType 'application/json' -Body '{"question":"How long does shipping take?"}'
   ```

5. Check for **Workflow executed successfully** in n8n and the following result in PowerShell.

   | PowerShell field | Expected value |
   | --- | --- |
   | `answer` | Orders typically arrive in 3 to 5 business days. |
   | `matched` | `True` |
   | `language` | `en` |

The test listener handles **one request per run**. Before each retry or new test, click **Execute** again and wait for the trigger. A `404` saying the webhook is **not registered** means you should restart the listener and send the same request again.

Once the shipping test passes, you can try these additional checks with the sample sheet. Change the JSON `question` in the same command. For Persian text, use `-ContentType 'application/json; charset=utf-8'` so PowerShell sends the question in UTF-8.

| Test question | Expected result |
| --- | --- |
| `چند روز طول می‌کشه سفارشم برسه؟` | HTTP 200, `matched: true`, `language: "fa"`, and a reply of ۳ تا ۵ روز کاری |
| `What is the capital of France?` | HTTP 200 and `matched: false` |
| An empty question | HTTP 400 and `error: "invalid_question"` |

### 5. Connect your website and publish

The PowerShell test in Step 4 verifies the workflow. Start this step when you have a page with a form or chat box to connect.

#### A. Find the Website Webhook node

1. If a node’s **Parameters** panel is open, press **Esc** or use **Back to canvas** to return to the workflow canvas.
2. Find the pink **Website Webhook** node at the **bottom left**, just below the **Setup and test** note and immediately before **Prepare Question**. Look for the small lightning bolt beside it. Double-click the node on the canvas itself.
3. Confirm you see **Webhook URLs** at the top of **Parameters**, with **Test URL** and **Production URL** tabs. If you see **Respond With** and **Response Body**, you opened **Respond to Website**, the pink node at the far right. Leave its settings as they are and go back to the canvas.

Use **Test URL** for one-off tests. The **Production URL** is the address your live integration will use after you publish. [n8n webhook guide](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/)

#### B. Set up the website connection

**Test the browser connection before adding a chat box**

The PowerShell shipping test in Step 4 verifies that n8n can answer. This browser test verifies that a page on your website can read that answer. Adding a URL to **Allowed Origins** does not send a test request.

1. In **Website Webhook → Options → Allowed Origins (CORS)**, enter your website’s origin. For a page at `https://shop.example.com/help`, enter `https://shop.example.com`.
2. In **Website Webhook**, select and copy **Test URL**. This n8n URL contains `/webhook-test/` and goes in the code below.
3. Open the website itself in a separate Chrome tab. Press **Ctrl + Shift + J** on Windows or **Command + Option + J** on Mac to open the browser **Console**. [Chrome Console guide](https://developer.chrome.com/docs/devtools/console/javascript/)
4. Prepare the code below in the website Console and replace the placeholder with the copied **Test URL**. In n8n, close the **Website Webhook** panel and click **Execute** at the bottom of the workflow canvas. When n8n is waiting for the trigger, switch to the website Console and press **Enter** to send the request.

   ```js
   fetch('PASTE_YOUR_N8N_TEST_URL_HERE', {
     method: 'POST',
     headers: { 'Content-Type': 'application/json' },
     body: JSON.stringify({ question: 'How long does shipping take?' })
   }).then(async response => console.log('HTTP', response.status, 'Body:', (await response.text()) || '(empty)'))
   ```

5. **The browser test passes** when the Console shows `200`, `matched: true`, and the sample answer **Orders typically arrive in 3 to 5 business days.** The Console displays the result for this test. The live chat form will display it on the page after integration.

Click **Execute** on the canvas before each request. If you get `404`, start a new canvas run and resend the same request. If you see `HTTP 200 Body: (empty)`, check that the latest run reaches **Respond to Website**. The node’s **Listen for test event** button can run the trigger by itself. If Chrome reports a CORS error, confirm the workflow is waiting for the request and that **Allowed Origins** matches the website’s exact origin.

**For a public website:** Have the browser call a rate-limited endpoint on your website’s backend, such as `/api/faq`. In **Website Webhook → Parameters → Authentication**, select **Header Auth** and create or select a credential. Configure your backend to send the matching header with each request to n8n. Store the header value in the backend’s secrets or environment settings. [n8n webhook credential guide](https://docs.n8n.io/integrations/builtin/credentials/webhook/)

The website should send an HTTP `POST` with a JSON `question` of up to 800 characters and an optional `language` of `en` or `fa`. When the language is omitted, the workflow uses Persian for questions containing Arabic-script characters and English otherwise. Display the returned `answer` as plain text.

For example, call this function from a form’s submit handler after you have created a backend endpoint at `/api/faq`. Pass the visitor’s question and the HTML element where the reply should appear.

```js
async function showFaqAnswer(question, outputElement) {
  try {
    const response = await fetch('/api/faq', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ question })
    })
    const result = await response.json()
    outputElement.textContent = result.answer || 'Please contact support.'
  } catch {
    outputElement.textContent = 'The chat is temporarily unavailable. Please try again.'
  }
}
```

#### C. Publish and test from your website

1. Replace the CSV’s demo answers in Google Sheets with your approved FAQ answers.
2. In n8n, close the node panel to return to the canvas. Click **Publish** in the workflow header.
3. Reopen the pink **Website Webhook** node, choose **Production URL**, and copy it into your backend configuration.
4. Submit a question from your website and check that the expected answer appears on the page. Open **Executions** at the top of the n8n editor to inspect the production run if needed.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| Test URL returns 404 or says the webhook is not registered | Click **Execute** on the canvas, wait for the trigger, and immediately rerun the PowerShell request with the **Test URL**. Start the listener each time. |
| Google Sheets can’t find the tab | Check the full **Document** URL, verify that the connected Google account can open it, and set **Sheet → By Name** to exactly `FAQ`. |
| DeepSeek model field is red | Open **Model** and select a Flash model listed for your selected credential. For the Gateway test, `deepseek-v4-flash-0731` worked. |
| Production URL returns 404 | Publish the workflow and confirm that the website is using the **Production URL**. |
| HTTP 503 | Open the workflow’s **Executions** tab. Check the Google Sheets credential, spreadsheet and tab name, whether the sheet has valid FAQs for the selected language, and DeepSeek credential, model, and API balance. |
| Browser blocks the request | If calling n8n from the browser, check that **Allowed Origins** matches the website’s exact origin. |
| A valid question gets `matched: false` | Confirm the sheet has an answer in that language. Add or clarify the representative question in the FAQ row. |

The workflow was imported into n8n 2.50.8 and tested with simulated service responses. A separate live n8n Cloud run verified the English shipping example end to end with Google Sheets, Gateway credits, and PowerShell 5.1.
