# HalalMart Connect (one-file app)

server.js = website + AI backend. No installs needed.

## Try it on your computer
    GEMINI_API_KEY=your-key node server.js
Open http://localhost:3000  (Windows PowerShell: $env:GEMINI_API_KEY="your-key"; node server.js)

## Put it live (Render, about 10 minutes)
1. Get a key at https://aistudio.google.com/apikey and set a spending cap.
2. Upload these files to a new GitHub repository.
3. render.com > New > Web Service > connect the repository.
   Runtime: Node. Build command: leave empty. Start command: node server.js
4. Environment > add GEMINI_API_KEY = your key. Deploy.
5. Settings > Custom Domains to use your own address.
Railway, Fly.io and any Node host work the same way.

## Notes
- 20 AI checks per visitor per hour (kept in memory).
- Edit the website: it is the big comment at the bottom of server.js.
- Business and product submissions are still not saved between visits.
  Saving them needs a database, the next step.
