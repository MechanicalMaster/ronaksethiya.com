# AI Chat Widget - Deployment Guide

## Issues Fixed

### 1. Rate Limit Error - Root Cause
The Cloudflare Worker was using an **invalid OpenAI model name**: `"gpt-4.1-mini"` which doesn't exist in OpenAI's API.

### 2. Changes Made
- **Fixed model name** from `"gpt-4.1-mini"` to `"gpt-4o-mini"` (valid OpenAI model)
- **Added CORS handling** for preflight OPTIONS requests
- **Improved error messages** for better user experience
- **Added retry-after header** for rate limit responses
- **Increased token limits** for better responses (150-300 tokens based on query length)
- **Added temperature parameter** (0.7) for more natural conversations
- **Added chat widget UI** to index.html with dark mode support

## Deployment Steps

### 1. Deploy Cloudflare Worker

1. **Install Wrangler CLI** (if not already installed):
   ```bash
   npm install -g wrangler
   ```

2. **Login to Cloudflare**:
   ```bash
   wrangler login
   ```

3. **Create a new worker** (if first time):
   ```bash
   wrangler init ronak-ai-chat
   ```

4. **Copy the worker code**:
   - Copy the contents of `worker.js` to your worker file

5. **Set up environment variable**:
   ```bash
   # Add your OpenAI API key as a secret
   wrangler secret put OPENAI_API_KEY
   ```
   Then paste your OpenAI API key when prompted.

6. **Deploy the worker**:
   ```bash
   wrangler deploy
   ```

7. **Note the worker URL** (e.g., `https://your-worker.your-subdomain.workers.dev`)

### 2. Update Frontend Configuration

1. **Open `index.html`**
2. **Find line 333** where it says:
   ```javascript
   const CHAT_API_URL = 'YOUR_CLOUDFLARE_WORKER_URL';
   ```
3. **Replace with your actual worker URL**:
   ```javascript
   const CHAT_API_URL = 'https://your-worker.your-subdomain.workers.dev';
   ```

### 3. Update CORS Settings in Worker

If your website domain is different from `https://ronaksethiya.com`, update the CORS origin in `worker.js`:

Find all instances of:
```javascript
"Access-Control-Allow-Origin": "https://ronaksethiya.com"
```

Replace with your actual domain:
```javascript
"Access-Control-Allow-Origin": "https://yourdomain.com"
```

Or allow all origins (less secure):
```javascript
"Access-Control-Allow-Origin": "*"
```

### 4. Deploy Your Website

Upload the updated `index.html` to your web hosting or GitHub Pages.

## Troubleshooting

### Still Getting Rate Limit Errors?

1. **Check OpenAI API Key**:
   - Ensure your API key is valid
   - Check your OpenAI account has sufficient credits
   - Verify you haven't exceeded your rate limits on OpenAI's side

2. **Check OpenAI Dashboard**:
   - Visit https://platform.openai.com/usage
   - Monitor your API usage and rate limits

3. **Add Rate Limiting to Worker** (Optional):
   If you want to add rate limiting per user, you can use Cloudflare KV or Durable Objects.

### CORS Errors?

1. Make sure the worker URL in `index.html` matches your deployed worker
2. Verify the CORS origin in `worker.js` matches your website domain
3. Clear browser cache and try again

### Chat Widget Not Appearing?

1. Check browser console for JavaScript errors
2. Ensure the worker URL is correctly set in `index.html`
3. Try hard refresh (Ctrl+Shift+R or Cmd+Shift+R)

## Testing

1. Open your website
2. Click the chat button (💬) in the bottom-right corner
3. Type a message and press Enter or click Send
4. You should receive a response from AI Ronak

## Valid OpenAI Models

The worker now uses `gpt-4o-mini`, but you can change it to:
- `gpt-4o-mini` (recommended - fast and cheap)
- `gpt-3.5-turbo` (cheaper, less capable)
- `gpt-4o` (more expensive, more capable)
- `gpt-4-turbo` (more expensive)

To change the model, edit line 151 in `worker.js`:
```javascript
model: "gpt-4o-mini",  // Change this line
```

## Cost Estimates (gpt-4o-mini)

- Input: $0.150 per 1M tokens
- Output: $0.600 per 1M tokens
- Average conversation: ~$0.001 per message

## Support

If you encounter any issues:
1. Check Cloudflare Worker logs: `wrangler tail`
2. Check browser console for errors
3. Verify OpenAI API key is working
