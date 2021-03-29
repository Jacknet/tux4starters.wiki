# Creating a Custom Lesson
A deployment can implement custom lesson modules by following the provided templates and this page. Please note that creating custom modules requires some know-how in JavaScript.<br>
The `term.js` code provides the vital support backbone for each lesson, so this can be left alone.<br>
You only have to create a dedicated `parser.js` file, and copy both the content page (`content.html`) and the terminal simulation page (`assignment.html`) in which you will alter when needed with your custom content.

## Working with Multiple Choice
For the content page, your lecture will be stored in the "lessonContent" `<div>` element. This will be formatted in HTML following similar source structure to the stock lessons.
```html
<h2>Lesson ## - APT</h2>
<div class="lessonContent">
    <p>
        <strong>APT</strong> is the package manager for Debian-based distributions.
        A <strong>package</strong> can contain any sort of content, or dependencies
        to another package such as one containing an executable application.
    </p>
        <p>1) To install Firefox, run this.</p>
        Command :
        <br>
        <code>
            $ sudo apt install firefox
        </code>
        <p>And so on and so forth...</p>
        <br><br>
        Source:
        <cite>https://www.debian.org/</cite>
</div>
```

The "multipleChoice" `<div>` element contains the question prompted to the student. More answer choices can be added if needed, but 3 are provided by default. Modify their prompts as needed.
```html
<div class="questionContent">
    <h3>Question #1</h3>
    <p>
        How do I remove a package usign APT?
    </p>
    <br>
    <div class="multipleChoice">
        <input id="ans1" type="radio" name="command" value="clear">
        <label for="clear">&ensp;apt clear</label><br>
        <input id="ans2" type="radio" name="command" value="remove">
        <label for="remove">&ensp;apt remove</label><br>
        <input id="ans3" type="radio" name="command" value="nuke">
        <label for="nuke">&ensp;apt nuke</label>
        <br>
        <button type="button" onclick="checkMultipleChoice()">Submit</button>
    </div>
    <p id="result"></p>
    <p id="suggestionsArea"></p>
</div>
```

Once you are done with modifying the contents page, you will now add a `checkMultipleChoice()` function that will handle the quiz response. Change the value of `ansChoice` to correspond to the correct answer, in this case "ans2".

```js
function checkMultipleChoice() {
    var ansChoice = $("#ans2")[0];

    if (ansChoice.checked) {
        isSolved = true;
        giveStarsMult(attemptCount);
        $("#suggestionsArea")[0].innerHTML += " <a href=\"assignment.html\"><button class=\"tuxButton\"><span>Next Lesson</span></button></a>";
    } else {
        attemptCount++;
        if (attemptCount >= 3) {
            giveHint("Nuking may not be a good idea...");
        }
    }
}
```

## Working with Terminal Assignment
On the assignment page, the "container" `<div>` contains the terminal window and the prompt the student should follow. Modify just the header and paragraph with your content. The terminal is already set to launch when you load the page.
```html
<div class="container">
    <h2>Package Management | APT</h2>
    <p>Update your repository list, then upgrade your packages.</p>
    <!-- ... -->
</div>
```

You will now add a `termParse()` function that takes a `cmdIn` argument containing the command the student inputted to the terminal.<br><br>
There are three ways to parse the input:
1. **You can check string equality using `==`.**<br>
`cmdIn == "match"` will return true if and only if `cmdIn` has "match" exactly. This is the easiest way to check the input, but a student's input _must exactly_ match the result.
1. **You can use `includes()` for string comparison.**<br>
`cmdIn.includes("match")` will return true if "match" is found anywhere in the string. This is also easy to implement, but this means "thisisa**match**" is a valid response.
1. **You can use regular expression using `exec()`.**<br>
`/^module[0-9]$/.exec(cmdIn)` will return true if cmdIn matches "module#" exactly, but # can be any digit from 0 to 9. This is a more advanced way to check for input, but it is very powerful. The [RegExr](https://regexr.com/) website is a very useful tool to verify your expressions.

For this example, we will simply use `==` to check for input. In the case of the sample assignment that we previously crafted, we should implement two checks: When the student entered "sudo apt update", then "sudo apt upgrade". The sample code is provided below for reference.

```js
var stepOneDone = false;

function termParse(cmdIn) {
    if (cmdIn == "") {
        return "";
    }
    $("#suggestionsArea")[0].innerHTML = "";

    if (cmdIn == "sudo apt update" && !(stepOneDone)) {
        stepOneDone = true;

        return "\r\nThere are 52 package updates available";
    } else if (!(stepOneDone)) {
        $("#suggestionsArea")[0].innerHTML = "We have to update our repo list as a root user.";

        if (attemptCount >= 3) {
            $("#suggestionsArea")[0].innerHTML += "<br/><br/>Run an \"update\" to APT.";
        }

        attemptCount++;
        return "\r\nUnknown command";
    }

    if (cmdIn == "sudo apt upgrade" && (stepOneDone)) {
        giveStarsTerm(attemptCount);
        $("#suggestionsArea")[0].innerHTML += "<button class=\"tuxButton\" id=\"Started\" onclick=\"resetTerm()\"><span>Reset Lesson</span></button></a>";
        $("#suggestionsArea")[0].innerHTML += " <a href=\"..\\apt\\content.html\"><button class=\"tuxButton\"><span>Next Lesson</span></button></a>";

        isSolved = true;
        stepOneDone = false;

        return "\r\nPackages have been upgraded";
    } else if (stepOneDone) {
        $("#suggestionsArea")[0].innerHTML = "Now that we have updated the repo list, we must now update the packages themselves.";

        if (attemptCount >= 3) {
            $("#suggestionsArea")[0].innerHTML += "<br/><br/>Updating packages is done through \"upgrade\".";
        }

        attemptCount++;
        return "\r\nUnknown command";
    }
}
```
