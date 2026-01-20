<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Git Troubleshooting – Local & Remote</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0f172a;
      color: #e5e7eb;
      padding: 20px;
      line-height: 1.6;
    }
    h1, h2 {
      color: #38bdf8;
    }
    .section {
      background: #020617;
      padding: 15px;
      margin-bottom: 16px;
      border-radius: 8px;
    }
    ul {
      margin-left: 20px;
    }
    code {
      background: #020617;
      color: #22c55e;
      padding: 4px 6px;
      border-radius: 4px;
      display: inline-block;
      margin-top: 4px;
    }
  </style>
</head>

<body>

<h1>Git Troubleshooting Notes</h1>
<p>Local ↔ Remote sync guidelines for DevOps team</p>

<div class="section">
  <h2>Remote → Local</h2>
  <ul>
    <li>Pull latest changes before starting work<br>
      <code>git pull</code>
    </li>
    <li>Not seeing teammate changes<br>
      <code>git fetch --all</code><br>
      <code>git pull origin main</code>
    </li>
    <li>Check current branch<br>
      <code>git branch</code>
    </li>
  </ul>
</div>

<div class="section">
  <h2>Local → Remote</h2>
  <ul>
    <li>Check modified files<br>
      <code>git status</code>
    </li>
    <li>Stage and commit changes<br>
      <code>git add .</code><br>
      <code>git commit -m "clear message"</code>
    </li>
    <li>Push changes to branch<br>
      <code>git push origin branch-name</code>
    </li>
  </ul>
</div>

<div class="section">
  <h2>Conflict & Safety</h2>
  <ul>
    <li>Save local changes safely<br>
      <code>git stash</code>
    </li>
    <li>Re-apply stashed changes<br>
      <code>git stash pop</code>
    </li>
    <li>Force sync (use carefully)<br>
      <code>git reset --hard origin/main</code>
    </li>
  </ul>
</div>

<div class="section">
  <h2>Team Rules</h2>
  <ul>
    <li>Never push directly to main</li>
    <li>Always create feature branches</li>
    <li>Pull → Work → Commit → Push → PR</li>
    <li>Do not overwrite teammate work</li>
  </ul>
</div>

</body>
</html>
