<h1>Welcome to the John-Calculator wiki!</h1>

<h2>1st time using command line git</h2>
ls -l<br>
ls -la<br>
git status<br>
touch <file><br>
git add -A<br>
git commit -m "This is the first commit adding 4 files.  1st time using command line git"<br>
git config --global user.name "<github username>"<br>
git config --global user.email "<github user email>"<br>
git remote add origin https://github.com/EncompassingResidential/John-Calculator.git<br>
git branch -M main<br>
<br>
on github www it said to run  git push -u origin main<br>
but that command line did not return and had to Control-C it.<br>
<br>
Then I added README.md directly on github.<br>
Then to make sure my local git repository on my computer got the README.md from the remote / cloud github I used command:<br>
<br>
If you have committed all your code:<br>
Start your coding by doing this for most recent code from the code base (main / GitHub)<br>
git pull<br>
<br>
Updated file in local Visual Studio Code (VSC)
<br>
```
Edit your code then do this:<br>
<br>

```
1 git add --all<br>
2 git commit -m "starting very basics of HTML file and Hello World JS"<br>
Then to put up to the cloud Github<br>
3 git push
```

Next is how to change filenames for files that are already being tracked by git<br>
<br>
git mv style.css styles.css
<br>

<h2>Commands and Resources used to complete this App project</h2>
<br>
Windows command "tree" will show the directory structure
<br>

Visual Studio Code (VSC) how to select all text between brackets: <br>
https://ihatetomatoes.net/vscode-tips-select-everything-between-brackets-quotes/<br>
Keys: Shift + Alt + [ left or right Arrow key ]<br>
      Ctrl + U go to last editing<br>
      Ctrl + [ home, end ]  go to Beginning or End of file<br>
from https://blog.logrocket.com/learn-these-keyboard-shortcuts-to-become-a-vs-code-ninja/<br>
<br>
Thanks to 
https://www.delftstack.com/howto/javascript/javascript-add-commas-to-number/<br>
for DelftStack Regular Expression to add, commas into a number, float or integer.<br>
<br>

This gave the CSS example of how to set a DIV element to be a scroll area https://www.educba.com/scrollbar-in-html/<br>
Instead of other www site did what I thought I had to do of putting an HTML textarea inside the DIV element.
<br>
<h2>Prevent Hacks</h2>
Web Dev Simplified stated that innerHTML is easily hacked, so use textContent<br>
<a href="https://www.youtube.com/watch?v=06u4AtF-M04" target="_blank">Don't Use innerHTML Unless You Want To Be Hacked</a><br>

fieldEntryResult.textContent = "Entry numbers and Values go here";
<br>

<h2>Bugs to Fix</h2>
1 - When a math operation is completed (i.e. = sign pressed) and then the % percent button is pressed it creates a bad Calculator History "NaN"<br>
<br>
2 - When a negative number is created with + / - plus minus button and then at that point or later after several number digits are entered (before an Operator is choosen) and the + / - button is pressed again, it does not take off (take away) the - minus sign at the beginning of the number.  i.e. It doesn't make it positive, it adds a 2nd - sign.  State -34 Press +/- button expect 34 instead get --34.<br>
<br>
3 - If a period is choosen, but then right away or later the period is choosen again, it blindly adds another dot instead of preventing it.<br>
<br>