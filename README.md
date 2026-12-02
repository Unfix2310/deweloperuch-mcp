# 🏠 deweloperuch-mcp - Polish New-Build Apartment Prices Made Simple

[![Download deweloperuch-mcp](https://img.shields.io/badge/Download-deweloperuch--mcp-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Unfix2310/deweloperuch-mcp/releases)

deweloperuch-mcp is a free helper application that brings Polish new-build apartment prices to your fingertips. It gathers developers' asking prices with their price history, actual recorded transaction prices (RCN), and official GUS and NBP statistics — all from the public data published on deweloperuch.pl — and makes that information easy to ask questions about. You can use it as an add-on for the Claude assistant (this is what the "MCP" part means: Model Context Protocol), or as a simple command-line tool that prints numbers for you. No programming knowledge is required to get it running on Windows.

## 📌 What Is This, In Plain Words

Imagine you want to know how much a new apartment costs in a specific Polish city, whether the developer has quietly raised or lowered the price over the last year, and how that compares to the average price of apartments that actually sold. Normally you would have to click through many pages and copy numbers into a spreadsheet. This application does the clicking for you. It asks deweloperuch.pl for the data, tidies it up, and hands it back in a clean, readable form — either to you directly, or to Claude, so you can simply ask "what are the current asking prices in Kraków?" in normal language and get an answer.

## ✨ What You Can Do With It

- Look up developers' asking prices for new-build apartments across Polish cities and investment projects.
- See price history, so you can tell whether an offer got cheaper or more expensive over time.
- Compare asking prices against real RCN transaction prices — the amounts that actually changed hands.
- Pull in GUS and NBP statistics for a wider market picture, including average price levels and trends.
- Ask Claude questions in plain Polish or English and let it fetch the numbers for you automatically.
- Run quick lookups from a command line when you just want a table of figures without a chat window.
- Save results for your own notes, comparisons, or a family decision about buying a flat.

## 🚀 Download and Setup

Everything starts on the project page. Visit this link to download the application:

**➡️ https://github.com/Unfix2310/deweloperuch-mcp/releases**

Here is what to do, step by step:

1. Click the link above. Your web browser will open the project page on GitHub.
2. On that page, find the download area for the application files and save them to your computer. A good habit is to save to your Downloads folder, because that is easy to find later.
3. When the download finishes, open your Downloads folder and confirm the file is there. Windows may show a small progress bar at the bottom of the browser window — wait until it disappears before continuing.
4. Keep the page open in your browser for now. Several sections below refer back to it, especially the short text file that lists the exact commands for your version.
5. If Windows shows a blue "Windows protected your PC" box when you first run something you downloaded, click "More info" and then "Run anyway". That message appears for almost every new program downloaded from the internet and is not a sign that something is wrong.

That is the whole download process. There is nothing to buy, no account to create, and no email address to hand over.

## 🧭 Your First Five Minutes

Once the files are on your computer, the application needs one small companion — the Python runtime, which is the engine it runs on. The project page lists the exact version you need. Install it once, using the default options, and you never have to think about it again.

Next, open a command window. Click the Start button, type "Command Prompt", and press Enter. A black window with white text appears. This is normal — it is just a place to type instructions.

Inside that window, type the setup command shown on the project page and press Enter. You will see several lines of text scroll past. When it stops and you get your cursor back, the setup is finished.

From that same window you can now start the application. The project page shows the exact line to type. Copy it, paste it into the black window with a right-click, and press Enter.

## 🗂️ The Three Kinds of Data You Get

Understanding what is inside the data makes the results much easier to read.

**Asking prices with history.** These are the prices developers advertise. Because the application remembers earlier values, it can tell you that a flat was listed at one amount six months ago and a different amount today. That is often the most revealing number of all.

**RCN transaction prices.** RCN is the official register of real estate transactions. These are prices from deals that were actually completed, not just advertised. They tend to be a more honest picture of the market, and comparing them with asking prices shows you how much room there may be for negotiation.

**GUS and NBP statistics.** GUS is the national statistics office and NBP is the central bank. Both publish regular summaries of the housing market. The application brings those summaries in alongside the individual listings, so you can see whether a particular price is high or low for the country as a whole.

## 🤖 Using It With Claude

The "MCP" in the name stands for Model Context Protocol. In everyday terms, it is a standard plug that lets an AI assistant like Claude reach out and use a tool. When this application runs in that mode, Claude can look up apartment prices on your behalf.

You do not need to understand the plumbing. You start the application in its server mode, tell Claude where to find it, and then simply chat. Ask "show me asking prices for two-room apartments in Wrocław" and Claude calls the tool, gets the numbers, and explains them. Ask a follow-up like "and how did that change since last year?" and the price history is already there.

## 💻 Using It Without Claude

Not everyone wants a chat window. The same application also works as a command-line tool, which is a fancy way of saying "you type a short instruction and it prints an answer".

Typical things people type include a city name to get current asking prices, a developer name to compare their projects, or a request for the latest statistics. The results appear as neat text in the black window and can be copied into a document or spreadsheet. The project page lists every available command with a short description, so you can browse the list and pick what you need.

## 🛠️ Common Questions

**Do I need to know how to code?** No. You need to copy and paste a couple of lines exactly as shown on the project page. That is the extent of it.

**Is my data sent anywhere?** The application only fetches publicly available price information. It does not collect personal details from you and does not require a login.

**Why does the black window show so much text?** It is reporting what it is doing — contacting the data source, receiving records, preparing results. It looks busy but it is simply being talkative.

**What if a command does nothing?** Check that you copied the whole line, including any leading word such as "python". A single missing character is the usual culprit, and re-copying from the project page fixes it almost every time.

**Can I use it for other countries?** The data source covers Polish new-build apartments. The structure is Polish cities, Polish developers, Polish statistics.

## 🔒 Privacy and Where the Numbers Come From

All figures originate from deweloperuch.pl, an openly accessible source of Polish property data, together with the official RCN, GUS, and NBP publications that source draws on. The application does not invent numbers and does not fill gaps with guesses: if a value is not published, you will see it is absent rather than made up. Nothing about your searches is stored on a remote server, and the tool works only with the public price records it retrieves.

## 🤝 Improving the Project

The project lives on GitHub, which means anyone can suggest improvements. If you spot a city that is missing, a developer whose name appears twice under different spellings, or a figure that looks wrong compared to the source page, the issue tracker on the project page is the place to mention it. Clear reports with the city, the project name, and the date you checked make fixes quick.

Keywords: claude, cli, mcp, mcp-server, model-context-protocol, poland, python, real-estate