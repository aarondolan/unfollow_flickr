# Flickr Mass Unfollow Script

A Puppeteer-based automation script to bulk unfollow contacts on Flickr. This script helps you manage your Flickr contacts by automatically unfollowing users through the web interface.

## Features

- Automatically navigates through your Flickr contacts pages
- Unfollows contacts one by one with random delays to avoid rate limiting
- Processes up to 1200 pages of contacts
- Includes error handling and recovery
- Shows progress in real-time
- Manual login support for security

## Prerequisites

- Node.js (v14 or higher)
- npm (Node Package Manager)
- A Flickr account

## Installation

### 1. Copy the js below to a file named unfollow-flickr.js

### 2. Install Dependencies

```bash
npm init -y
npm install puppeteer
```

## Setup Instructions

### macOS / Linux

1. Open Terminal
2. Navigate to the script directory:
   ```bash
   cd /path/to/flickr-mass-unfollow
   ```
3. Install dependencies:
   ```bash
   npm install puppeteer
   ```
4. Make the script executable (optional):
   ```bash
   chmod +x unfollow-flickr.js
   ```

### Windows

1. Open Command Prompt or PowerShell
2. Navigate to the script directory:
   ```cmd
   cd C:\path\to\flickr-mass-unfollow
   ```
3. Install dependencies:
   ```cmd
   npm install puppeteer
   ```

## Configuration

Before running the script, you need to update one important line:

1. Open `unfollow-flickr.js` in a text editor
2. Find line 25:
   ```javascript
   await page.goto('https://www.flickr.com/people/USERNAME/contacts/');
   ```
3. Replace `USERNAME` with your actual Flickr username

## Usage

1. Run the script:
   ```bash
   node unfollow-flickr.js
   ```

2. A browser window will open and navigate to Flickr's login page

3. **Manually log in to your Flickr account** in the browser window

4. After logging in successfully, return to the terminal and **press Enter**

5. The script will begin unfollowing contacts automatically

6. Progress will be displayed in the terminal:
   ```
   Processing page 1...
   Found 20 contacts on this page
   Unfollowed 1 contacts
   Unfollowed 2 contacts
   ...
   ```

## How It Works

The script:
1. Opens a browser window using Puppeteer
2. Waits for you to manually log in (for security)
3. Navigates to your contacts page
4. For each contact on the page:
   - Clicks the edit button
   - Unchecks the "following" checkbox
   - Confirms the unfollow action
   - Adds a random delay between actions (2-3.5 seconds)
5. Automatically navigates to the next page
6. Continues until all pages are processed or page 1200 is reached

## Safety Features

- **Random delays**: Prevents triggering rate limits (2-3.5 seconds between actions)
- **Manual login**: No credentials stored in the script
- **Error recovery**: Continues processing even if individual unfollows fail
- **Page limit**: Stops after 1200 pages to prevent infinite loops

## Customization

You can modify these parameters in the script:

- **Delay between actions**: Adjust the `randomDelay()` calls (currently 2000-3500ms)
- **Page limit**: Change the `pageNum <= 1200` condition
- **Timeout values**: Modify the `waitForSelector` timeout values

## Troubleshooting

### Script stops with "No contacts found on this page"
- You may have reached the end of your contacts list
- Check if you're logged in properly

### "Error with contact X"
- The script will automatically skip problematic contacts and continue
- These are usually contacts that are already unfollowed

### Browser window closes immediately
- Check the console for error messages
- Ensure Puppeteer is properly installed: `npm list puppeteer`

### Script runs too slowly
- You can reduce the delay times, but be careful not to trigger rate limiting
- Minimum recommended delay is 1000ms between actions

## Disclaimer

- Use this script responsibly and in accordance with Flickr's Terms of Service
- The script automates browser actions that you could perform manually
- Be aware that bulk actions may be noticed by Flickr
- Consider the impact on your network and community before mass unfollowing

## License

MIT License - Feel free to modify and distribute as needed

## Contributing

Feel free to submit issues or pull requests if you find bugs or have improvements to suggest.

## Script Code

```javascript
// unfollow-flickr.js
const puppeteer = require('puppeteer');

function randomDelay(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

async function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function massUnfollow() {
  const browser = await puppeteer.launch({ 
    headless: false,
    defaultViewport: null
  });
  
  const page = await browser.newPage();
  
  // Login first
  await page.goto('https://www.flickr.com/signin');
  console.log('Please log in manually, then press Enter here...');
  await new Promise(resolve => process.stdin.once('data', resolve));
  
  // Go to contacts page
  await page.goto('https://www.flickr.com/people/USERNAME/contacts/');
  
  let totalUnfollowed = 0;
  let pageNum = 1;
  let hasNextPage = true;
  
  while (hasNextPage && pageNum <= 1200) {
    console.log(`Processing page ${pageNum}...`);
    
    // Wait for page to load
    await sleep(randomDelay(3000, 5000));
    
    // Wait for edit links
    try {
      await page.waitForSelector('a[onclick*="icon_windowOpenFromLink"]', { timeout: 5000 });
    } catch (e) {
      console.log('No contacts found on this page');
      break;
    }
    
    // Get all edit links
    const editLinksCount = await page.$$eval('a[onclick*="icon_windowOpenFromLink"]', 
      links => links.length);
    
    console.log(`Found ${editLinksCount} contacts on this page`);
    
    for (let i = 0; i < editLinksCount; i++) {
      try {
        // Click edit link directly in the page context
        const success = await page.evaluate((index) => {
          const links = document.querySelectorAll('a[onclick*="icon_windowOpenFromLink"]');
          if (links[index]) {
            links[index].click();
            return true;
          }
          return false;
        }, i);
        
        if (!success) continue;
        
        // Wait for dialog
        await sleep(1200);
        
        // Try to unfollow
        const unfollowed = await page.evaluate(() => {
          const checkbox = document.getElementById('contactChangerCheckContact');
          if (checkbox && checkbox.checked) {
            // Uncheck the following checkbox
            checkbox.click();
            
            // Wait a moment for button to appear
            setTimeout(() => {
              const unfollowBtn = document.getElementById('contactChangerButtonRemove');
              if (unfollowBtn) {
                unfollowBtn.click();
              }
            }, 500);
            return true;
          } else {
            // Not following or already unfollowed, close dialog
            const cancelBtn = document.getElementById('contactChangerButtonCancel');
            if (cancelBtn) cancelBtn.click();
            return false;
          }
        });
        
        if (unfollowed) {
          totalUnfollowed++;
          console.log(`Unfollowed ${totalUnfollowed} contacts`);
        }
        
        // Random delay between actions
        await sleep(randomDelay(2000, 3500));
        
      } catch (error) {
        console.error(`Error with contact ${i + 1}: ${error.message}`);
        // Try to close any dialog
        await page.evaluate(() => {
          const cancelBtn = document.getElementById('contactChangerButtonCancel');
          if (cancelBtn) cancelBtn.click();
        }).catch(() => {});
        await sleep(1000);
      }
    }
    
    // Try to go to next page
    try {
      const nextUrl = await page.$eval('a.Next.rapidnofollow[data-track="next"]', el => el.href);
      if (nextUrl) {
        console.log(`Moving to page ${pageNum + 1}...`);
        await sleep(randomDelay(2000, 4000));
        await page.goto(nextUrl, { waitUntil: 'domcontentloaded' });
        pageNum++;
      } else {
        hasNextPage = false;
      }
    } catch (e) {
      console.log('No next page found');
      hasNextPage = false;
    }
  }
  
  console.log(`Complete! Total unfollowed: ${totalUnfollowed}`);
  await browser.close();
}

massUnfollow().catch(console.error);
```

## Support

If you encounter any issues or have questions, please open an issue on GitHub.
