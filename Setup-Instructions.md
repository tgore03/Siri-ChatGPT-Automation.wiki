This document explains how you can integrate ChatGPT capabilities into Siri. 

## Requirements:
1. OpenAI Account and ChatGPT preview enrollment.
2. iPhone
3. (Optionally) Credit Card

## Step 1: Setup OpenAI Account & its Billing
1. Goto [ChatGPT](https://openai.com/blog/chatgpt) and sign-up for new account or login to existing OpenAI account. 
2. Goto API -> Manage Account -> Billing

![Screenshot 2023-05-16 133817](https://github.com/tgore03/Siri-ChatGPT-Automation/assets/11209652/3b5ea9ec-0f2d-4965-8394-5c65c61274bd)

3. Setup billing for OpenAI API usage. The charges depend on your usage. 
    - For my model (davinci model with 500 response token limit) defined below, the avg cost per question would be ~$0.12. 
    - Checkout [OpenAI pricing](https://openai.com/pricing) to identify less powerful models or token range to reduce cost per question. 
4. Goto Billing -> Usage Limits to set hard and soft limits. The hard limits will help you control the max cost per month. 

**Note:** You can skip billing setup but can face issues getting the response. 


## Step 2: Setup OpenAI API
1. Goto API Keys
2. Create new secret key.
3. Copy and save the API key. We'll need this later to authorize Siri's API calls to ChatGPT.

## Step 3: Configure Siri
1. From your iPhone, click[this Shortcut link](https://www.icloud.com/shortcuts/004925862d064d0a91a07a94e460f9c3) and add the shortcut. 
2. Rename the shortcut as "Ask GPT". This name becomes the keyword to trigger the shortcut.
3. Edit the Shortcut and then go to Get content of -> Method -> Header. Replace "YourApiKey" with the API key you copied in step 2.3. The Authorization keyword is required before the APIKey.
4. Optionally update the model name & token size to reduce cost per question. 
4. Save the shortcut

    ![IMG_5725](https://github.com/tgore03/Siri-ChatGPT-Automation/assets/11209652/1e015bd3-420d-4d5f-b942-5fbcc84064ec)
    ![IMG_5726](https://github.com/tgore03/Siri-ChatGPT-Automation/assets/11209652/01c50e70-e0c8-46de-b016-637ab63b975a)
    ![IMG_5727](https://github.com/tgore03/Siri-ChatGPT-Automation/assets/11209652/5d4220a7-5edf-4877-ae4a-69c0df1451d0)

You can now say Siri followed by Ask GPT to trigger the shortcut. Any question you ask now will be forwarded to OpenAI ChatGPT and responses from ChatGPT can spoken back to the user by Siri. 