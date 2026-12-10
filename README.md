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
- A DeepSeek API key and an account enabled for API calls.
- Access to your website’s code when you’re ready to add the chat form.

## Set up and test the workflow

### 1. Prepare the Google Sheet

1. Download [website-faq-sample.csv](website-faq-sample.csv) using GitHub’s **Download raw file** control.
2. Create a blank Google spreadsheet. Go to **File → Import → Upload** and select the CSV.
3. Rename the imported tab **FAQ**. Keep the first row as the header with these column names.

   | Column | What to enter |
   | --- | --- |
   | `question_en` | A representative English customer question |
   | `answer_en` | The approved English reply |
   | `question_fa` | A representative Persian customer question |
   | `answer_fa` | The approved Persian reply |

4. Keep the sample rows for the first test. Before launch, replace them with your business’s actual FAQs and approved answers. A row needs an answer in the requested language to be eligible for matching.

### 2. Import into n8n

1. Download [website-faq-deepseek.n8n.json](website-faq-deepseek.n8n.json) using **Download raw file**.
2. Open your workspace and create a new workflow. If you use n8n Cloud, [sign in to n8n Cloud](https://app.n8n.cloud/login) or [create an n8n Cloud account](https://app.n8n.cloud/register).
3. In the editor, choose **⋯ → Import from File**, then select the JSON. On n8n Cloud, the workflow saves automatically as a draft. [n8n import guide](https://docs.n8n.io/workflows/export-import/)

### 3. Connect Google Sheets and DeepSeek

#### A. Connect Google Sheets

1. On the n8n workflow canvas, double-click **Read FAQ From Google Sheets**.
2. Under **Credential to connect with**, select an existing Google Sheets credential or choose **Create new credential**. On n8n Cloud, click **Sign in with Google** and choose the Google account that can open your FAQ spreadsheet. Complete the Google prompt and save the credential if prompted. Self-hosted instances use custom OAuth2. [n8n Google OAuth guide](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/)
3. Set the node fields as shown below.

   | Field | What to select |
   | --- | --- |
   | **Resource** | **Sheet Within Document** |
   | **Operation** | **Get Row(s)** |
   | **Document** | Change **By ID** to **By URL**, then paste the full Google Sheets URL from your browser. You can also use **From list** and select your spreadsheet. |
   | **Sheet** | Keep **By Name** and enter `FAQ`. This is the tab name at the bottom of the spreadsheet. |

4. Return to the canvas. The Google Sheets node should show the credential you connected and the spreadsheet you entered when you reopen it.

#### B. Connect DeepSeek

On the n8n canvas, double-click **DeepSeek Chat Model**, the small node under **Find Matching FAQ**. Start with the **Credential** field at the top of **Parameters**.

**Use n8n Gateway credits if they’re already selected**

1. When **Credential** shows **Gateway credits** and a balance, open the **Model** dropdown underneath it. The imported `deepseek-flash` value may have a red outline.
2. If your dropdown offers **DeepSeek Flash**, select it directly from the list. Once the red warning clears, close the node and continue to the webhook test. This uses your n8n balance and requires no separate DeepSeek key. [n8n Gateway credits guide](https://docs.n8n.io/build/understand-workflows/use-gateway-credits.md)
3. If the dropdown has no DeepSeek Flash option and you want to run the configured model, use the API key steps below.

**Use your own DeepSeek API key**

1. In the **Credential** dropdown, select **Use my own credential**. Select an existing DeepSeek credential or choose **Create new credential**.
2. If you need a key, open the DeepSeek API platform, choose **Create new secret key**, name it `n8n Website FAQ`, and copy it when it appears. [DeepSeek API keys](https://platform.deepseek.com/api_keys)
3. In n8n, paste the key into the credential’s **API Key** field and click **Save**. Open **Model** and select `deepseek-flash`. [n8n DeepSeek credential guide](https://docs.n8n.io/integrations/builtin/credentials/deepseek/)
4. If DeepSeek reports **402 Insufficient Balance** during the test, check your DeepSeek API balance. [DeepSeek error codes](https://api-docs.deepseek.com/quick_start/error_codes/)

Keep **Response Format** set to **JSON**. The **Find Matching FAQ** prompt already requests JSON, as the yellow notice requires. On n8n Cloud, close the node and wait a few seconds for the workflow draft to autosave. Continue to Step 4 before publishing. [n8n saving and publishing guide](https://docs.n8n.io/workflows/publish/)

### 4. Send a test question

1. Open **Website Webhook** and copy the **Test URL**.
2. Click **Listen for test event**.
3. Replace the placeholder in the PowerShell example below and run it. Click **Listen for test event** again before sending another request.

```powershell
$webhook = 'PASTE_YOUR_N8N_TEST_URL_HERE'
$body = @{ question = 'How long does shipping take?'; language = 'en' } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri $webhook -ContentType 'application/json' -Body $body
```

Run these checks with the sample sheet.

| Test question | Expected result |
| --- | --- |
| `How long does shipping take?` | HTTP 200, `matched: true`, and a reply of 3 to 5 business days |
| `چند روز طول می‌کشه سفارشم برسه؟` | HTTP 200, `language: "fa"`, and a reply of ۳ تا ۵ روز کاری. Set `language` to `fa` or omit it. |
| `What is the capital of France?` | HTTP 200 and `matched: false` |
| An empty question | HTTP 400 and `error: "invalid_question"` |

### 5. Connect your website and publish

1. For a browser-based test, open **Website Webhook → Options → Allowed Origins (CORS)** and replace `https://example.com` with your site’s origin, for example `https://shop.example.com`. An origin includes the protocol and host.
2. When the demo works with your approved FAQ, **publish** the workflow and copy the **Production URL** from **Website Webhook**. [n8n webhook guide](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/)
3. Send an HTTP `POST` with a JSON body containing a `question` of up to 800 characters and an optional `language` of `en` or `fa`. When the language is omitted, the workflow uses Persian for questions containing Arabic-script characters and English otherwise.
4. Display the returned `answer` as plain text. If your site already has a chat form, call this function from its submit handler and pass the response area as `outputElement`.

```js
async function showFaqAnswer(question, outputElement) {
  try {
    const response = await fetch('PASTE_YOUR_N8N_PRODUCTION_URL_HERE', {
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

For a public deployment, route the form through a rate-limited website backend and enable **Header Auth** on the n8n webhook. Keep the header credential server-side and have the browser call your backend URL. CORS controls browser access and the webhook uses a paid API.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| Test URL returns 404 | Click **Listen for test event** again and send the request to the **Test URL** shown in n8n. |
| Production URL returns 404 | Publish the workflow and confirm that the website is using the **Production URL**. |
| HTTP 503 | Open the workflow’s **Executions** tab. Check the Google Sheets credential, spreadsheet and tab name, whether the sheet has valid FAQs for the selected language, and DeepSeek credential, model, and API balance. |
| Browser blocks the request | If calling n8n from the browser, check that **Allowed Origins** matches the website’s exact origin. |
| A valid question gets `matched: false` | Confirm the sheet has an answer in that language. Add or clarify the representative question in the FAQ row. |

The workflow was imported into n8n 2.50.8 and tested with simulated Google Sheets and DeepSeek responses. Step 4 tests the live connections in your own workspace.


