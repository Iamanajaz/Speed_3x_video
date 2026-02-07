# ⏩ Speed X (Video Speed Cycler)

A lightweight browser utility that lets you toggle video playback speeds (1x, 1.5x, 2x, 2.5x, 3x) on almost any website (YouTube, Vimeo, Coursera, etc.) with a single click.

## 🧐 What is a Bookmarklet?

A **Bookmarklet** is a tiny JavaScript program stored as a browser bookmark that adds functionality to websites with a single click, AKA "smart bookmark".

### Bookmark vs. Bookmarklet
* **Bookmark:** Stores a static URL (like `google.com`). When you click it, it takes you to a new page.
* **Bookmarklet:** Stores JavaScript code instead of a URL. When you click it, it **runs a script** on the page you are currently viewing.

Think of it as a tiny browser extension that doesn't require an installation or permissions review.


## ✨ Features
* **Universal:** Works on YouTube, Netflix, Vimeo, and any site using standard HTML5 `<video>` tags.
* **Visual Feedback:** Shows a temporary popup overlay confirming the new speed.
* **Cycle Logic:** Cycles through speeds: `1x -> 1.5x -> 2x -> 2.5x -> 3x -> 1x`.
* **Safe:** Runs only when you click it; no background processes.

## 🚀 Installation

You can add this tool to any browser (Chrome, Firefox, Safari, Edge, Brave) in seconds.

### Method 1: Manual Creation (Recommended)
1.  **Copy** the code block below:

    ```javascript
    javascript:(function(){const v=document.querySelector('video');if(!v){alert('No video found');return;}const s=[1,1.5,2,2.5,3];const i=s.indexOf(v.playbackRate);v.playbackRate=s[(i+1)%s.length];const p=document.createElement('div');p.textContent='Speed: '+v.playbackRate+'x';p.style.position='fixed';p.style.top='20px';p.style.right='20px';p.style.padding='10px 16px';p.style.background='rgba(0,0,0,0.9)';p.style.color='white';p.style.fontSize='20px';p.style.borderRadius='10px';p.style.zIndex='999999';p.style.fontFamily='sans-serif';document.body.appendChild(p);setTimeout(function(){p.remove();},2000);}());
    ```

2.  Open your browser's **Bookmarks Manager** or right-click your **Bookmarks Bar**.
3.  Select **"Add Page"** or **"Add Bookmark"**.
4.  **Name:** Enter `⏩ Speed X Cycle` (or any name you prefer).
5.  **URL:** Paste the code you copied in Step 1 into the URL/Location field.
6.  **Save.**



 <img  alt="bookmarklet image"  src="bookmarklet.png">

## 🛠️ How to Use
1.  Open a video site (e.g. YouTube).
2.  Start playing a video.
3.  Click your **Speed Cycle** bookmark in the toolbar.
4.  You will see a notification in the top-right corner: **"Speed: 1.5x"**.
5.  Click again to increase speed to **2x**, **2.5x**, etc.

## 💻 The Source Code
For developers who want to see how it works or modify the speeds:

```javascript
javascript:(function(){
    // Find the first video element on the page
    const v = document.querySelector('video');
    
    // Safety check: if no video, alert user
    if(!v){ alert('No video found'); return; }
    
    // Define available speeds
    const s = [1, 1.5, 2, 2.5, 3];
    
    // Find current speed index and move to next
    const i = s.indexOf(v.playbackRate);
    v.playbackRate = s[(i+1) % s.length];
    
    // Create visual notification (toast)
    const p = document.createElement('div');
    p.textContent = 'Speed: ' + v.playbackRate + 'x';
    
    // Style the notification
    p.style.position = 'fixed';
    p.style.top = '20px';
    p.style.right = '20px';
    p.style.padding = '10px 16px';
    p.style.background = 'rgba(0,0,0,0.9)';
    p.style.color = 'white';
    p.style.fontSize = '20px';
    p.style.borderRadius = '10px';
    p.style.zIndex = '999999';
    p.style.fontFamily = 'sans-serif';
    
    // Show and auto-hide after 2 seconds
    document.body.appendChild(p);
    setTimeout(function(){ p.remove(); }, 2000);
}());

```

## 📄 License

This project is open source. Feel free to modify and share!

