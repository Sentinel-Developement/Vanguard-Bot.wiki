# Setup Guide

Navigate back to [Home](Home)

This guide will walk you through installing and running **Vanguard-Bot**.

---

## Prerequisites

- **Node.js** (v20 recommended)  
- **npm** (comes with Node.js)  
- A **Discord bot token**  
- Optional: **Git** to clone the repository  

---

## Clone the Repository

```bash
git clone https://github.com/assassin78476/Vanguard-Bot.git
cd Vanguard-Bot


Install Dependencies
npm install

Run the Bot
node index.js


The bot should now be online in your server.


Deploy 24/7 (Optional)

Using PM2:

npm install -g pm2
pm2 start index.js --name "Vanguard-Bot"
pm2 save
pm2 startup


Alternative hosting: Railway, Render, Replit, etc.
