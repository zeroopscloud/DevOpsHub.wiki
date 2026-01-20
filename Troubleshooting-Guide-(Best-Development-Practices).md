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

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>DevOpsHub – Complete Git Guide</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {
  font-family: Arial, sans-serif;
  background: #0f172a;
  color: #e5e7eb;
  padding: 20px;
  line-height: 1.7;
}
h1, h2, h3 {
  color: #38bdf8;
}
.section {
  background: #020617;
  padding: 20px;
  margin-bottom: 22px;
  border-radius: 12px;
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
  margin: 4px 0;
}
.flow {
  background: #020617;
  border-left: 4px solid #38bdf8;
  padding: 14px;
  margin: 10px 0;
}
.warn {
  color: #f87171;
  font-weight: bold;
}
.good {
  color: #22c55e;
  font-weight: bold;
}
</style>
</head>

<body>

<h1>DevOpsHub – Complete Git Learning Guide</h1>
<p>One single page to learn Git from beginner to advanced, including workflows, commands, mistakes, and DevOpsHub standards.</p>

<!-- VISUAL WORKFLOW -->
<div class="section">
<h2>1️⃣ Git Visual Workflow (How Team Works)</h2>

<div class="flow">
Local System → Staging → Commit → Push → Remote Repo → Pull Request → Merge
</div>

<ul>
<li>Developer pulls latest code before work</li>
<li>Creates feature branch</li>
<li>Makes changes locally</li>
<li>Commits changes</li>
<li>Pushes to remote branch</li>
<li>Creates Pull Request</li>
<li>Maintainer reviews and merges</li>
</ul>

<h3>Daily Safe Flow</h3>
<code>git pull</code><br>
<code>git checkout -b feature/task-name</code><br>
<code>git add .</code><br>
<code>git commit -m "clear message"</code><br>
<code>git push origin feature/task-name</code>
</div>

<!-- INTERACTIVE COMMANDS -->
<div class="section">
<h2>2️⃣ Git Commands – Beginner to Advanced</h2>

<h3>Basic Commands</h3>
<ul>
<li>Initialize repository<br><code>git init</code></li>
<li>Clone repository<br><code>git clone &lt;repo-url&gt;</code></li>
<li>Check status<br><code>git status</code></li>
<li>Add files<br><code>git add .</code></li>
<li>Commit changes<br><code>git commit -m "message"</code></li>
</ul>

<h3>Branching & Collaboration</h3>
<ul>
<li>List branches<br><code>git branch</code></li>
<li>Create branch<br><code>git checkout -b feature/name</code></li>
<li>Switch branch<br><code>git checkout branch-name</code></li>
<li>Merge branch<br><code>git merge branch-name</code></li>
<li>Delete branch<br><code>git branch -d branch-name</code></li>
</ul>

<h3>Remote Operations</h3>
<ul>
<li>View remotes<br><code>git remote -v</code></li>
<li>Fetch updates<br><code>git fetch --all</code></li>
<li>Pull changes<br><code>git pull</code></li>
<li>Push changes<br><code>git push origin branch-name</code></li>
</ul>

<h3>Recovery & Fixing Mistakes</h3>
<ul>
<li>Unstage file<br><code>git reset file-name</code></li>
<li>Discard file change<br><code>git checkout -- file-name</code></li>
<li>Save work temporarily<br><code>git stash</code></li>
<li>Restore stashed work<br><code>git stash pop</code></li>
<li>Force sync (danger)<br><code>git reset --hard origin/main</code></li>
</ul>

<h3>Advanced Commands</h3>
<ul>
<li>Compact log<br><code>git log --oneline</code></li>
<li>Cherry-pick commit<br><code>git cherry-pick commit-id</code></li>
<li>Rebase branch<br><code>git rebase main</code></li>
<li>Abort rebase<br><code>git rebase --abort</code></li>
<li>Clean untracked files<br><code>git clean -fd</code></li>
</ul>
</div>

<!-- MISTAKES -->
<div class="section">
<h2>3️⃣ Common Git Mistakes Beginners Make</h2>

<ul>
<li class="warn">Pushing directly to main branch</li>
<li class="warn">Not pulling before starting work</li>
<li class="warn">Working on wrong branch</li>
<li class="warn">Force pushing without permission</li>
<li class="warn">Large commits without explanation</li>
<li class="warn">Not checking git status</li>
</ul>

<h3>Correct Behavior</h3>
<ul>
<li class="good">Always pull first</li>
<li class="good">Use feature branches</li>
<li class="good">Small commits</li>
<li class="good">Clear commit messages</li>
<li class="good">Raise PR for every change</li>
</ul>
</div>

<!-- STANDARDS -->
<div class="section">
<h2>4️⃣ DevOpsHub Git Standards (MANDATORY)</h2>

<h3>Branch Rules</h3>
<ul>
<li>main → protected (maintainers only)</li>
<li>dev → integration branch</li>
<li>feature/* → development work</li>
</ul>

<h3>Commit Rules</h3>
<ul>
<li>Message format: Type: Short description</li>
<li>Example: Fix: Kubernetes UI alignment</li>
</ul>

<h3>Pull Request Rules</h3>
<ul>
<li>One feature per PR</li>
<li>No direct push to main</li>
<li>Code review required</li>
<li>No force push</li>
</ul>

<h3>Team Rules (DevOps-1 / DevOps-2)</h3>
<ul>
<li>Pull before work</li>
<li>One person pushes at a time</li>
<li>Inform team before major changes</li>
<li>Stop and ask if unsure</li>
</ul>
</div>

<div class="section">
<h2>📌 Final Note</h2>
<p>
This page is the single source of truth for Git usage in DevOpsHub.  
Anyone contributing must follow these rules and workflows.
</p>
<p><strong>Happy Learning & Clean Git History 🚀</strong></p>
</div>

</body>
</html>

