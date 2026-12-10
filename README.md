# Website FAQ Support with n8n and DeepSeek

Build a support workflow that answers common English questions from an approved FAQ in Google Sheets. The sample store covers delivery, order tracking, and returns.

## Business solution and value

Support teams spend time answering the same questions. This workflow gives visitors a quick answer and lets the support team update its policies in one Google Sheet. DeepSeek finds the closest FAQ by meaning, so visitors can ask in their own words. n8n sends back the approved answer from the matching row. If there is no clear match, the workflow suggests asking a more specific question or contacting support.

| Business value | How to measure it |
| --- | --- |
| Faster answers | Compare median time to answer for common questions before and after a pilot. |
| Fewer repetitive requests | Compare FAQ-related tickets per 1,000 visits before and after a pilot. |
| Consistent replies | Check a sample of answers against the approved entries in Google Sheets. |
| Easier updates | Time how long it takes to change an answer and confirm the next run reads the new row. |

**How it works:** Website Webhook receives the question → n8n reads Google Sheets → DeepSeek chooses a matching row → Respond to Website sends the approved answer back.

## Run the learning exercise

You need an n8n workspace, a Google account, a way to run DeepSeek, and PowerShell for the test shown below. Use the **Test URL** throughout this exercise. You can finish it with the workflow in draft and without a website.

### 1. Download the two files

1. Open [website-faq-sample.csv](website-faq-sample.csv) and click **Download raw file** on GitHub.
2. Open [website-faq-deepseek.n8n.json](website-faq-deepseek.n8n.json) and click **Download raw file**. Keep both downloads handy.

### 2. Create the FAQ in Google Sheets

1. Create a blank spreadsheet. Set the title in the top-left corner to **Website Support FAQ**.
2. Choose **File → Import → Upload**, then select the CSV you downloaded.
3. Set **Import location** to **Insert new sheet(s)** and **Separator type** to **Comma**. Click **Import data**. [Google Sheets import guide](https://support.google.com/docs/answer/12236443)
4. At the bottom, double-click the tab that contains the sample questions. Rename this tab **FAQ**.
5. Check that cell A1 is `question_en`, cell B1 is `answer_en`, and row 2 contains **How long does shipping take?** Copy the full spreadsheet URL from your browser’s address bar.

**Check before continuing:** The title at the top can be anything. The tab at the bottom must say **FAQ**.

### 3. Import the workflow into n8n

1. Open your workspace. If needed, [sign in to n8n Cloud](https://app.n8n.cloud/login) or [create an n8n Cloud account](https://app.n8n.cloud/register).
2. Create a new workflow. In the editor header, choose **⋯ → Import from File** and select the JSON you downloaded. [n8n import guide](https://docs.n8n.io/workflows/export-import/)
3. Check that the canvas shows **Website FAQ Support with DeepSeek** and several connected nodes. Keep the workflow in draft. n8n Cloud autosaves your edits. [n8n saving and publishing guide](https://docs.n8n.io/workflows/publish/)

### 4. Connect Google Sheets

1. On the canvas, double-click **Read FAQ From Google Sheets**, the node with the green spreadsheet icon.
2. In **Parameters → Credential**, select your existing Google Sheets account or choose **Create new credential → Sign in with Google**. Use the Google account that can open your FAQ spreadsheet. Save the credential if prompted. For self-hosted n8n, follow the custom OAuth2 setup. [n8n Google OAuth guide](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/)
3. Set these fields in the same panel.

   | Field | What to select or enter |
   | --- | --- |
   | **Resource** | **Sheet Within Document** |
   | **Operation** | **Get Row(s)** |
   | **Document** | Change **By ID** to **By URL**, then paste the full Google Sheets URL from Step 2. |
   | **Sheet** | Select **By Name**, then type exactly `FAQ`. |
   | **Filters** | Leave empty. |

4. Click outside the field and close the node panel. Wait a few seconds for autosave, then reopen it to confirm **Document** has your URL and **Sheet** still says `FAQ`.

### 5. Connect DeepSeek

1. Return to the canvas. Double-click **DeepSeek Chat Model**, the small blue node just below **Find Matching FAQ**.
2. If **Credential** shows **Gateway credits** with a balance, open the **Model** dropdown. Select a DeepSeek Flash model from that list. The n8n Cloud test used `deepseek-v4-flash-0731`. Pick from the available list if the imported model has a red outline. [n8n Gateway credits guide](https://docs.n8n.io/build/understand-workflows/use-gateway-credits.md)
3. If Gateway credits are unavailable, use **Credential → Use my own credential → Create new credential**. Create a key in the DeepSeek API platform, paste it into **API Key** in n8n, and click **Save**. Select `deepseek-flash` if it appears for that credential. [DeepSeek API keys](https://platform.deepseek.com/api_keys) · [n8n DeepSeek credential guide](https://docs.n8n.io/integrations/builtin/credentials/deepseek/)
4. Keep **Response Format** set to **JSON**. The yellow JSON notice is informational. **Find Matching FAQ** already asks the model for JSON.

**Check before continuing:** A credential is selected and the model field has no red outline. Close the panel and let the workflow autosave.

### 6. Run the full test in PowerShell

1. On the canvas, double-click **Website Webhook**, the pink node with a lightning bolt at the far left, just before **Prepare Question**.
2. In **Parameters → Webhook URLs**, choose **Test URL** and copy the entire URL. It contains `/webhook-test/`. If you see **Response Body** instead, go back to the canvas. That panel belongs to **Respond to Website**, the last node on the right.
3. In **Windows PowerShell**, paste this line with the placeholder replaced by your copied URL, then press **Enter**.

   ```powershell
   $url = 'PASTE_YOUR_N8N_TEST_URL_HERE'
   ```

4. Go back to n8n. Close the node panel and click the white **Execute** button at the **bottom of the canvas**. Wait until n8n says it is waiting for the trigger.
5. Switch back to the **same PowerShell window** and run this command while n8n is waiting.

   ```powershell
   Invoke-RestMethod -Method Post -Uri $url -ContentType 'application/json' -Body '{"question":"How long does shipping take?"}'
   ```

6. Check the result in PowerShell and the run on the n8n canvas.

   | Where to look | What a passing test shows |
   | --- | --- |
   | PowerShell `answer` | Orders typically arrive in 3 to 5 business days. |
   | PowerShell `matched` | `True` |
   | PowerShell `language` | `en` |
   | n8n canvas | The run reaches **Respond to Website** and shows **Workflow executed successfully**. |

**The exercise is complete when the shipping answer appears in PowerShell.** The test listener handles one request per run. Click **Execute** on the canvas again before every retry or new question. The button inside the Webhook panel can listen for a request without running the full workflow. [n8n webhook testing guide](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/workflow-development/)

### 7. Try a second question

1. Click **Execute** again.
2. Rerun the PowerShell command with a new question inside the JSON. Try **What is the capital of France?** The workflow should reply that it couldn’t find a matching FAQ and show `matched: False`.
3. Make the sample your own by replacing the rows in **FAQ** with approved questions and answers. Keep the `question_en` and `answer_en` headers. Run a test using one of your new questions.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| **404** or **webhook is not registered** | Copy the **Test URL** again. Close the node panel, click **Execute** on the canvas, and resend the request while n8n is waiting. |
| **200** with a blank reply | Run the test from the canvas **Execute** button. Check that the green execution path reaches **Respond to Website**. |
| Google Sheets can’t find the tab | Open the spreadsheet with the same Google account used in the credential. In n8n, check **Document → By URL** and **Sheet → By Name → FAQ**. |
| The DeepSeek model has a red outline | Select a Flash model from the **Model** dropdown after selecting the credential. |
| **503** or **support_unavailable** | Open the failed execution in n8n. If **Read FAQ From Google Sheets** failed, check the credential and the two headers. If **Find Matching FAQ** failed, check the model and Gateway credit or API balance. |
| **400** or **invalid_question** | Send a nonempty JSON `question` of up to 800 characters. |

The English shipping example was previously verified end to end on n8n Cloud using Google Sheets, Gateway credits, and PowerShell 5.1. This English-only export is a fresh draft. If you imported an earlier export, you can reuse the same sheet and select your saved Google Sheets and DeepSeek credentials in a new import.

## Website integration (optional)

Finish the learning exercise first. Use these steps only when you decide to connect a real site.

1. Replace the sample rows with your approved FAQ entries.
2. On **Website Webhook → Parameters → Authentication**, choose **Header Auth** and create a dedicated credential. In your website backend, store the matching header value as a secret. [n8n webhook credentials](https://docs.n8n.io/integrations/builtin/credentials/webhook/)
3. Configure a rate-limited backend route, for example `/api/faq`, to forward a POST request to n8n with the authentication header and a JSON body such as `{"question":"How long does shipping take?"}`. Have the form on your website call this backend route. Keep the header secret on the backend.
4. **Publish** the workflow and copy **Website Webhook → Production URL** into your backend configuration. This URL contains `/webhook/` in place of `/webhook-test/`. [n8n webhook guide](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/)
5. Submit an approved FAQ question from your actual page. Display the returned `answer` as plain text. The website check passes when the answer appears on the page and the corresponding run in n8n reaches **Respond to Website**.
